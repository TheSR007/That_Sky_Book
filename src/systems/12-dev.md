# System 12: Dev Tools, Telemetry & Automated Tests

`sky_dev` (**19 headers** in `include/dev/` and **18 implementation files** in `src/dev/`, **37 files** total; **18** verified suites in `test_dev`) implements *Sky*'s developer HUDs, live tweak-variable registry, Lua debug helpers, profiler overlays, watchdog/support telemetry, and automated regression playback. Every runtime tweak variable in the subsystem is housed centrally in `Codebase/include/dev/dev_tweaks.h`.

> **Mental Model:** `sky_dev` does not bolt an external GUI library over the engine as an afterthought — instead, its overlays (`DebugHud`, `ProfileHud`, `TguiDev`, `UiWebRemoteMenu`) render through *Sky*'s own `ThatGameUI` (`tgui`), `TextRenderer`/`FillRenderer` (`sky_ui`), `DebugText`, and `DebugLines` pipelines so developer tools run identically on console, mobile, and desktop (`sky_imgui` is linked optionally for standalone desktop windows). All classes reside in global namespace `::` (plus `tgui` for `TguiDev` / `UiWebRemoteMenu` helpers and `tweaks::*` for tunables).

## 1. Architecture: How In-Game Dev Menus & Overlays Work

```text
+-----------------------------------------------------------------------+
|  DebugModule (3,733,984 B) & DebugTweak (870,448 B)                   |
|  - Discovers all MetaVariable k* tweaks & Dev functions               |
|  - Registers Lua helpers, level URL parser, 128 warp positions        |
+-----------------------------------------------------------------------+
          |                                      |
          v updates & queries                    v styles & widgets
+----------------------------------+   +--------------------------------+
|  DebugHud (1,194,832 B)          |   |  TguiDev & UiWebRemoteMenu     |
|  - 30-frame FPS / MSPF graph     |   |  - FNV-1a immediate ID scopes  |
|  - Watched tweaks, kiosk mode,   |   |  - QR pairing & unlink confirm |
|    level-select & world labels   |   |    via ThatGameUI + tguiPrefabs|
+----------------------------------+   +--------------------------------+
          |                                      |
          +------------------+-------------------+
                             | renders through TGUI / HUD buffers
                             v
+-----------------------------------------------------------------------+
|  TextRenderer + FillRenderer (sky_ui) + DebugLines + DebugText (1360B)|
|  (Optional Dear ImGui v1.89.9 core linked via sky_imgui for live GUI) |
+-----------------------------------------------------------------------+
```

Notice an important architectural detail: `DebugHud`, `ProfileHud`, and `TguiDev` render their menus and bars through TGC's own **`ThatGameUI` (`tgui`)**, **`TextRenderer`**, and **`FillRenderer`** (`sky_ui`), rather than relying solely on Dear ImGui. Core Dear ImGui v1.89.9 (`sky_imgui`) is also linked for developer windows once the Win32 + Vulkan backends are wired in `Sky.exe`.

## 2. Tweak Registry, Debug HUD & Immediate Dev UI

- **`DebugTweak` (`debug_tweak.h`, 870,448 bytes / `176`-byte `TweakVar` slots)**: Indexes every `MetaVariable` (`k*` tweak) and runtime tweak function (`AddRuntimeTweakFun`, tagged by `TweakVarType`), tracks `IsDirty()` edits vs defaults, formats Lua/JSON metadata (`GetMetaData`), and supports `SaveAllMetavars` / `ResetToDefault` / `RestoreCustomValueAfterReset`.
- **`DebugHud` (`debug_hud.h`, 1,194,832 bytes, `alignof == 16`)**: Inherits `Module`, embeds `TextRenderer` (`1,504` B), `FillRenderer` (`1,360` B), `DebugCategoryFavorites` (`debug_category_favorites.h`, `4,616` B `[Dev Build]`), `128` `DebugHudInfoLine` (`272` B) slots, and `DebugHudTextEntry` queues (`DebugHudTextState`); maintains a 30-frame rolling FPS/MSPF history, level-select tweak injection (`AddLevelSelectTweak`), watched tweaks (`DebugHudWatchEntry`, `WatchTweaks`, `TweakToggle`, `TweakSetValue`), `GetTweaksJson()`, and 3D world-space debug text (`AddTextWorld`, `AddTextWorldSizeByDist`).
- **`DebugModule` (`debug_functions.h`, 3,733,984 bytes, `alignof == 16`)**: Houses up to `128` `112`-byte `DebugWarpPosition` slots, `ParsedLevelURL` (`level://<name>?loc=...&pos=...&campos=...`) serialization, `ReloadInPlace` (`ReloadState`, `CutsceneCaptureState`), `Data/Scripts/DebugFunctions.lua` hooks, and debug collision/geometry toggles (`kShowCollisionAABB`/`Bvh`/`Mesh`/`Tree`).
- **`TguiDev` (`tgui_dev.h`) & `UiWebRemoteMenu` (`ui_web_remote_menu.h`, 72B `[Dev Build]`)**: Provides FNV-1a scope-hashed immediate-mode dev panels (`tgui::BeginDevPanel`/`EndDevPanel`, `DevWindowState`, `TguiDevPanelProps`, `DevButton`, `DevToggle`, `DevSliderFloat`, `DevSliderInt`) with `TguiDevScopeStack` depth safety, plus the `WebRemote` QR-code pairing and unlink confirmation UI (`UiWebRemoteMenuState`, `m_qrExpanded @ +0x40`).
- **`DebugController` (`debug_controller.h`, 640B) & `DebugCamera` (576B)**: `ControllerProcess` free-fly camera (`TeleportAvatarToCamera`, `DebugCameraStateSnapshot` `96` B) supporting gamepad/keyboard/twin-stick touch virtual controls (`FixedPosCameraControls` `320` B) independent of the player avatar.
- **`DebugLines` (`debug_lines.h`, `6,848` B) & `DebugText` (`debug_text.h`, 1,360B)**: 3D wireframe shapes across `DebugLineGroup`s (`1,360` B, `20` B `DebugLineVertex`, `DebugLineFlags` for world/HUD/no-depth modes) and per-frame buffered `16` B `DebugTextVertex` overlays backed by a shared `1,648` B `128x128` 7x9 ASCII font atlas (`DebugTextShared` with `12` B `DebugTextGlyph`s).

## 3. Profiling, Telemetry, Watchdogs & Automated Tests

- **`ProfileHud` (`profile_hud.h`, `[Dev Build]`)**: Tracks `256` CPU and `256` GPU timing bars (`96`-byte `ProfileHudBarProfile` with `0.03f` exponential smoothing, `5.0s` peak hold, and `300`-frame hitch latch), `1,280` `ProfileHudThreadBar` worker timeline slots, `32` `ProfileHudMemoryBar`s (`88`B), `ProfileHudSoundChannel` (`72`B) FMOD load metrics, and 5 cycleable overlay modes (`ProfileHudMode`).
- **`AutomatedTests` (`automated_tests.h`, `[Dev Build]`, `AutomatedTestBarn` / `AutomatedTestBarnLayout::kBarnSize == 6,320`)**: Executes timed (`Seconds`), frame-counted (`Frames`), and predicate-driven (`Predicate`, `AutomatedTestTimerMode`) regression test queues across up to `32` `176`-byte `AutomatedTestSlot` entries, records `5` `56`-byte `AutomatedPerfStat` main-thread `AutomatedTestPerfCategory` buckets (`BuildPerfReport`, `TenSecondProfile`), and binds `34` `AutomatedTestCommand` Lua helpers alongside 17 `tweaks::AutomatedTests` vars.
- **`MetricsBarn`, `Statsd` & `SupportSystem` (`metrics.h`, `statsd.h`, `support_system.h`)**: `MetricsBarn` (`1,864` B `Module` embedding `12` B `MetricEvents` and three `608` B `MetricsSampleBucket`s) records level metrics; `Statsd` / `StatsdClient` (`448` B non-blocking UDP DogStatsD client to `127.0.0.1:8125`) dispatches `212` B `StatsdMetric` and `192` B `StatsdEvent` datagrams via `GlobalMessageBuffer`; and `SupportSystem` (`32` B `Module` driving `SupportData`, `SupportMetaEntry`, `SupportUiState`) coordinates customer support tickets and FAQ links.
- **`InfiniteLoopDetector` (`infinite_loop_detector.h`) & `DevHeap` (`dev_heap.h`, `[Dev Build]`)**: Background `"LoopDetector"` thread monitoring atomic main-thread heartbeats and logging progressive stall warnings (`6s`, `12s`, `18s`, `24s`), paired with a dedicated developer-only `Heap` arena.
- **`CodeStyle` (`code_style.h`, 296B `StyleModule` + 16B `StyleFoo`) & `ToolComment` (`tool_comment.h`, 144B `ToolComment` / 4,624B `ToolCommentBarn` up to 32 pins)**: Level designer in-world annotation pins and code-style module reference template.
