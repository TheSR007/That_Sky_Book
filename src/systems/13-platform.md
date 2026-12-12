# System 13: Platform, App Lifecycle & Scripting

`sky_platform` (**13 headers** in `include/platform/` and **13 implementation files** in `src/platform/`, **26 files** total; **13** verified suites in `test_platform`) orchestrates engine startup, the master `Game` loop (`6,384` bytes), dynamic `ModuleBarn` dispatch, hardware resolution/FPS scaling, multiplayer split/merge affinity, crash handling, and Lua/VM math bridges. Runtime tweak variables live centrally in `Codebase/include/platform/platform_tweaks.h`.

> **Mental Model:** `sky_platform` is the engine's **switchboard and OS chassis**. Notice how `Game` inherits `ProgramInterface` and uses `GameSubsystemHooks` (`game.h`) alongside `ModuleBarn` (`4,200` B reflection auto-wirer) so low-level boot code can allocate heaps, discover every subsystem module automatically, resolve inter-module field pointers by name, and drive frame ticks without creating circular link dependencies back up into rendering, audio, or UI. All classes live in global namespace `::` (plus `OS` in `exception_handler.h` and `tweaks::*` in `platform_tweaks.h`).

## 1. Master Game Orchestration, `ModuleBarn` & Bootloader

```text
+-----------------------------------------------------------------------+
|  Host / Bootloader & Bridge (state/bridge.h + platform/bootloader.h)  |
|  - Parses CLI (level:<name>), version, & AppInfo.tgc parameters       |
|  - Thread-safe SystemLog formatting (DTGPM / pGM / F / f / P / p)     |
|  - Bridge::OnStart -> Bootloader::StartProgram -> GameEntry           |
+-----------------------------------------------------------------------+
                                  |
                                  v
+-----------------------------------------------------------------------+
|  Game (6,384 bytes, alignof == 16)                                    |
|  - Owns 9 heaps + DeviceInfo (2836B) + Quality (144B) + LuaAlloc      |
|  - Drives GameModeState: Boot -> LoadingResources -> Ready            |
+-----------------------------------------------------------------------+
                                  |
                                  v
+-----------------------------------------------------------------------+
|  ModuleBarn (4,200 bytes)                                             |
|  - Links MetaClass fields/functions + suggests typos (Levenshtein<=3) |
|  - Executes Forward/Backward ticks & drains queued calls (<= 4 ms/f)  |
+-----------------------------------------------------------------------+
```

- **`Game` (`game.h`, 6,384 bytes / `0x18F0`, `alignof == 16`)**: Inherits `ProgramInterface` and coordinates the full runtime lifecycle (`GameEntry` -> `Alloc` -> `Initialize` -> `Update` / `UpdateSync` -> `Render` -> `LevelLoad` / `LevelUnload` -> `Terminate` -> `Dealloc`), calling upward via `GameSubsystemHooks` without hard link cycles.
  - `Alloc()` initializes the 9 bounded engine heaps (`GameHeapConfig`: `System` 60 MiB, `Module` 65 MiB, `Enet` 6 MiB, `Renderer` 13 MiB, `Level` 50 MiB, `Resource` 110 MiB, `Streaming` 6 MiB, `Sound` 460 MiB, plus `Scratch`) and creates `ModuleBarn`, `Config` (12B), `JobBarn`, `GameResourceArgs` (128B), `DeviceInfo`, `Quality`, `ResourceManager`, `ResourceBundleBarn`, and three `Vfs` roots (`appVfs`, `storageVfs`, `streamingVfs`).
  - `UpdateSync()` steps `GameMode` / `GameModeState` (`Boot` -> `LoadingResources` -> `Ready`), ticks `ModuleBarn` with `GameModuleGroup` bitmasks (`OnEvent`, `Update`, `UpdateLate`, `BuildScene`), and handles low-power keyboard auto-downgrade timers in `Render()` alongside `tweaks::Game::*` (`kHitchFps`, `kAllowPortraitMode`, `kForcePauseInBackground`, etc.).
- **`ModuleBarn` (`module_barn.h`, 4,200 bytes, `alignof == 8`)**: Reflects over container fields using `MetaClass` (`"ModuleGroup"`, `"ClearMemory"`, `96`-byte `MetaMemberFunction`), sorts fields/modules deterministically, resolves `"ArgName"` dependency injections (`m_Link`, `m_FindField`), computes `LevenshteinDistance` (`<= 3`) typo suggestions, supports one-shot interceptors (`WrapCall` / `WrapAll`), and executes/queues `Forward` and `Backward` group-masked calls (`4 ms` / `8`-call budget per `Update()`).
- **`Bootloader` & `SystemLog` (`bootloader.h`, complementing `state/bridge.h`)**: Implements thread-safe `std::recursive_mutex`-guarded `SystemLog` (`40`-byte `SystemLogData` records, token parser `D`, `T`, `G`, `M`, `F`/`f`, `P`/`p`, `SystemLogPriority`, `1 MiB` auto-close log file, `16 KiB` scratch buffer), `BootLoaderLogHandler`, bounds-checked `BootloaderStrCopy`/`Cat`, `BootCommandLine` / `ParseBootCommandLine` (`"level:<name>"`), and `BootVersionInfo` / `ParseBootVersionInfo`.

## 2. Device Capabilities, Quality Presets & Affinity

- **`DeviceInfo` (`device_info.h`, 2,836 bytes / `alignof == 4`, extending 2,664-byte `SystemProperties`)**: Tracks native, screen, HUD, scene, and input `DisplayInfo` blocks (`36`B each), `AudioOutputType`, and `AspectHint`; computes `SetResolutions` / `CalculateResolutions` (`ResolutionHint`: `Default`, `Lower` 0.25x, `Higher` 3.0x, `Native`, `Fixed720p`/`1080p`/`2160p`, `Widescreen` >= 16:9, 8-pixel rounding); and provides `ScreenCenter`, `ScreenDiagonal`, `InchesToPixels`, `PixelsToInches`, `InputToInches`, `PixelsToNormalized`, and `NormalizedToPixels`.
- **`Quality` (`quality.h`, 144 bytes / `alignof == 8`)**: Manages `56`-byte `QualityDef` presets (`16` Desktop tiers, `13` Mobile tiers sorted by GPU rating; `QualityFlags`, `QualityPlatformProfile`) across `QualityOption` tiers (`LowPower`, `Default`, `HighQuality`, `Presentation`), honoring `tweaks::Quality` (`kForceNativeRes`, `kHighFps`, `kForce60fps`, `kForce120fps`, `kForceFps`, `kForceFpsValue`) and persistence hooks (`QualityPlatformHooks`).
- **`AffinityBarn` (`affinity.h`, 736 bytes) & `MatchHint` (72B `Event`)**: Tracks up to `59` peer room slots (`12`B `AffinityPlayerEntry`) updated via decoupled `AffinityUpdateContext` / `AffinityPeerSample`; applies `0.75 * maxMatchDistance` inner hysteresis + dual-raycast line-of-sight decay (`30s` friend, `15s` stranger, `22.5s` acquaintance) vs `5s` recovery; throttles `NetPlayerAffinityMsg` replication every `2.5s`; and enforces level-designer `MatchHint` overrides (`kEnableSplitDebug`, `kLogPlayers`).
- **`Activity` (`activity.h`, 368-byte `FragmentCollectActivity`)**: Implements shared cooperative fragment-collection world activities (`ActivityStatus`: `Idle -> Active -> Succeeded/Failed`, `FragmentCollectActivitySpawnType`, `FragmentCollectActivityStateId`, 2-second grace timer, `64` B `FragmentCollectActivityInfo` HUD telemetry, `20` B `FragmentCollectCompletionInfo`, and `FixUp` legacy migrations).

## 3. Crash Trapping, Scripting Glue & Platform Shims

- **`ExceptionHandler` (`exception_handler.h`, `[ns: :: / OS]`)**: Traps POSIX signals (`RegisterSignal`, `SetSignalHandler` for 15 crash/control signals using `SavedSignalHandler` + `CallOldSignalHandler` chaining) and Win32 unhandled exceptions (`OS::InstallExceptionHandler`, `OS::HandleWindowsException`), guards reentrant crashes via `IsHandlingException()`, flushes `GlobalMessageBuffer`, and populates `ExceptionInfo` (`GenerateException`).
- **`Script` (`script.h`, 160B), `VmHelpers` (`vm_helpers.h`) & `LuaInterface.h` (`lua_interface.h`, `[Dev Build]`)**:
  - `Script` resolves `"Data/<source>"`, executes scripts cleanly via `lua_debugdofile` reading `lua_State*` from `120` B `ResourceArgs`, and binds `ScriptRef` (40B) observers (`OnObserverBind`).
  - `VmHelpers` registers the 6 SIMD/reflected math `MetaType`s (`Vector2`, `VmVec3`/`Vector3` `16B`, `Vector4`, `Quat`, `Matrix3` `48B`, `Matrix4` `64B`) into `MetaSystem` with `LuaPush`/`LuaRead` table marshalers.
  - `platform/lua_interface.h` extends `meta/lua_interface.h` with variadic `lua_callfun<Ret>(L, err, name, args...)` and `lua_callfunApply` backed by `32` B `LuaCallFunContext` and `16` B `LuaCallFunReturn`.
- **`NativeActivity` (`native_activity.h`, 400B `[Dev Build]`) & `SystemIO_android` (`system_io_android.h`, `[Dev Build]`)**:
  - `NativeActivity` hosts portable NDK `ANativeActivity`, `android_app`, `android_poll_source` (`24` B), `AndroidAppCmd` (`0..15`), `NativeActivityBuildConfig`, and `NativeActivityPlatformBridge`.
  - `SystemIO_android` preserves the `9,376`-byte layout (32 `BundleInfoCache` entries, `AAssetHandle` / `PosixFileHandle` streams over `ResourceLocation` & `ResourceOpenMode`, `80` B video frame / `32` B video metadata streaming in `SystemIoVideoPlaybackState`, and `VideoCodec` recording) behind `SystemIOAndroidBridge` so desktop hosts compile cleanly while Win32 `SystemIO` bridges wire up `Sky.exe`.
