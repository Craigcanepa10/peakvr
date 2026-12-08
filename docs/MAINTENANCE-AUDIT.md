# PeakVR maintenance audit

Baseline: `Dev` at `74620772c0ba5b26eac59cb4a8696fc96c5aa7cc`. This branch is for documentation and triage, not behavior changes. Original line references refer to the baseline.

## Reading the audit

- **EXTERNAL**: a Unity, PEAK, Harmony, BepInEx, Photon, Valve, native or other dependency boundary. This is not inherently bad.
- **WORKAROUND**: an intentional adaptation to the non-VR game or a runtime defect, supported by the code or an existing comment.
- **REVIEW**: suspected fragility, not necessarily a bug; confirm with tests and runtime versions before removing.
- **BUG CANDIDATE**: concrete source-level problem, not reproduced here.
- **INVENTORY**: mechanically extracted imports, patch targets, declarations and review markers. It is a navigation aid, not a complete semantic or runtime audit.

## Architecture and execution

1. BepInEx invokes `Preloader/Preload.cs` before normal plugin startup; it installs Unity subsystem manifests and native binaries into PEAK's data directory.
2. `Plugin.Awake` initializes Unity Input System/XR composites, config, UI, networking, and assets; loads managed dependencies; installs Harmony patches; starts XR or flat/simulated mode.
3. `VRSession` orchestrates backend startup, render settings, rig creation and reverse restoration when switching modes. `OpenXR`, `OpenVRBackend`, `OpenVRInput`, `Native` cross native/runtime boundaries.
4. Camera/head/arm rig and hand controllers translate physical poses and inputs into game character state. Harmony intercepts vanilla interaction, inventory, climbing, item use and animation.
5. Photon custom events carry VR pose/held-item state. Remote components reconstruct IK/poses. Canvas/keyboard/laser components adapt vanilla UI for VR.
6. Rendering patches work around XR incompatibilities in URP, camera masks, depth and culling; diagnostic classes expose runtime experiments.

## Highest-priority findings (source verified, not runtime tested)

| Priority | File / baseline location | Finding | Suggested action |
|---|---|---|---|
| P0 | Native.cs, BringGameWindowToFront (~128–153) | **BUG CANDIDATE:** filters for window title "Lethal Company", not PEAK; indexes gameWindows[0] without an empty check. The AttachThreadInput sequence is explicitly a hack for foreground restrictions. | Use process-owned window lookup with a safe no-match path; detach in finally; verify call sites and Windows focus behavior. |
| P0 | Native.cs, IsElevated (~155–183) | **BUG CANDIDATE:** allocates four bytes for TOKEN_ELEVATION but calls Marshal.ReadIntPtr, which reads pointer width (eight bytes on x64). | Read a 32-bit integer; test elevation and native resource lifetime. |
| P0 | VRNetworking.cs, OnEvent (~246–302) | **REVIEW:** casts CustomData to object[] and reads mandatory indexes without validating array type, minimum length or element types. Other event branches also cast unchecked. Ground event can alter remote item state. | Define explicit protocol schema and validation, check sender/ownership, test malformed/old packets and event-code conflicts. |
| P1 | VRSession.cs, Start/Stop (~35–104) | **BUG CANDIDATE:** sets VrEnabled before all setup/teardown completes. Catch logs failure without transactional rollback; partial state may remain. | Add state-machine transitions and reversible operations; test injected failures and repeated toggles. |
| P1 | Plugin.cs, TryBindAnyKey (~123–157) | **BUG CANDIDATE:** sets anyKeyBound before successful binding; disables action asset and reenables only on success. | Set flag after success and use finally to restore previous enabled state. |
| P1 | Plugin.cs, Awake / PreloadRuntimeDependencies | **REVIEW:** creates persistent components and changes global culture/runInBackground before dependency preload failure can abort. Individual assembly load failures are logged then ignored. | Check mandatory dependencies first; make startup rollback and dependency classification explicit. |
| P1 | VRHandClimb.cs (~2,244 lines) | **WORKAROUND/REVIEW:** independent hand-grip state replaces vanilla climbing behavior; accesses private CharacterVineClimbing.attachVel through Harmony FieldRef; fixed 16-entry overlap/raycast buffers and static mutable state. | Extract grip state machine, vanilla adapter, climbing physics, sound and patch classes; test overflow, release, scene transitions and multiplayer. |
| P1 | VRHandItems.cs (~2,341 lines) | **WORKAROUND/REVIEW:** dual-hand item lifecycle and Photon ownership requests; timeout falls back to vanilla pickup (~1075–1080); reflects CharacterItems.lockedFromSwitching (~2287). | Separate ownership, inventory, hand state, throwing and Harmony adapters; test delayed ownership and rollback. |
| P1 | VRBackpackHands.cs (~1,123 lines) | **REVIEW:** mixes target detection, stash/wear/fuel operations and collision ignore/restore, using shared static collections. | Extract targeting and inventory transitions; ensure collision restoration on every exit. |
| P1 | VRRender.cs, DisableXRVisibilityMesh (~200–241) | **WORKAROUND:** reflects XRSRPSettings and falls back to private XRSystem.SetUseVisibilityMesh; disables visibility/occlusion meshes. HBAO is disabled for reported Unity/URP XR issues. | Centralize version-tested render compatibility; record original values and test flat-mode restoration and per-eye artifacts. |
| P1 | Preloader/Preload.cs, SetupRuntimeAssets / CopyResourceFile | **WORKAROUND:** writes manifests and replaces differing runtime DLLs inside installed game, not just mod directory. OpenXR manifest only created if absent, OpenVR manifest overwritten when different. | Document installation ownership, hash/version, recovery and uninstall; validate destination directory and permissions. |
| P2 | OpenXR.cs | **EXTERNAL/REVIEW:** native diagnostic/runtime-name exports, Windows registry, JSON runtime manifests, Unity XR loader and runtime selection; assembly reflection and swallowed enumeration exceptions. | Split discovery from lifecycle; use platform-specific adapter, diagnostics and deterministic fallback tests. |
| P2 | OpenVRInput.cs | **EXTERNAL:** custom Unity Input System state/layout backed by Valve OpenVR polling, device identification, button hysteresis and unsafe ExecuteCommand. | Isolate interop/device mappings; test controller types and disconnect/reconnect. |
| P2 | HandInteractPatch.cs (~10–11) | **WORKAROUND:** accesses private Interaction.distance and area via Harmony reflection to find hand targets. | Put access behind version-tested game adapter; report missing fields clearly. |
| P2 | VRSettingsPage.cs (~996 lines) | **REVIEW:** settings schema, layout, UI building, styles and updates in one file; literal layout values including fallback Y. | Separate view model, UI factory and settings definitions; verify flat and VR menu layout. |
| P2 | VRSmokeShader.cs | **REVIEW:** experimental shader/material variants, global particle scans and tuning methods. | Isolate diagnostic experimentation, document supported shaders and material restoration. |

## External boundaries

- UnityEngine / Unity XR Management / OpenXR / Interaction Toolkit / Input System / URP: engine, devices, rendering, UI, physics and IK.
- PEAK game assemblies (Assembly-CSharp and others): Character, Item, Backpack, MainCamera, Interaction, Zorro.Core/Settings/UI and other game internals. Build publicizes Assembly-CSharp, creating a version-sensitive coupling.
- BepInEx / Harmony: plugin loading, configuration, logging and method interception. Prefixes may suppress vanilla behavior; postfixes adjust it. Patching is normal for a mod; private member access and unconditional overrides warrant targeted review.
- Photon PUN / Photon Realtime / ExitGames.Client.Photon: ownership, RPCs and custom multiplayer events. Distinguish trusted local code from remote messages.
- PEAKLib UI/Core: settings and UI integration, declared soft dependencies in plugin metadata.
- Valve.VR / Unity.XR.OpenVR: native SteamVR/OpenVR bridge, vendored adapter and bindings under ThirdParty/OpenVR.
- Newtonsoft.Json: JSON parsing; Steamworks: platform runtime; Mono.Cecil: preloader API. Native Windows user32/kernel32/advapi32 and UnityOpenXR/XRSDKOpenVR are platform/runtime-specific.
- Build dependencies: NuGet feeds, BepInEx assembly publicizer/analyzers/AutoPlugin and Thunderstore CLI. Directory.Build.targets has wildcard package versions and a workaround deleting/restoring .gitkeep during packaging; consider pinning and making staging independent of tracked files.
- RuntimeDeps, Preloader/RuntimeDeps and Bundles only contain placeholders in this checkout. Binary internals/assets and proprietary game assembly implementations are not available to audit.

## Is it vibe coded?

Assessment: **possible AI assistance, not enough evidence to establish vibe coding**. The source shows rapid feature accumulation, very large multi-responsibility files, debug toggles in production entry points, scattered compatibility workarounds and legacy LCVR/Lethal Company names. These are maintainability signals, not authorship proof. The last 20 baseline commits are attributed to Andrey with incremental feature/fix messages, including multiplayer synchronization, climbing and inventory edge cases. Detailed VR math, native interop, restoration paths and ownership handling also suggest domain-specific iteration. The code resembles a rapidly evolving mod with technical debt; AI use cannot reliably be inferred from style or commit names alone.

## Verification and limitations

Static source review only. No compilation, game launch, headset, native library, or multiplayer tests performed. This does not prove a crash or exploit. The per-file inventory is mechanical and must not be confused with line-by-line manual review. Do not delete workarounds before confirming their underlying game/runtime issue. Keep third-party sources unchanged and review upstream provenance separately.
