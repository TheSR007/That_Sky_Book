# Introduction & Engine Architecture

**That Sky Book** is a high-level architectural guide to the clean-room C++20 reimplementation of thatgamecompany's (TGC) Sky engine in `Codebase/`. It documents all **19 engine subsystems** plus **ENet 1.3.17** and **Lua 5.2.4** (reconstructed across `0.26.3` Windows/Android/iOS dumps, unstripped `13.4` / `15.0` ELFs, Dev Build `258888`, and `25.2` Lua reflection dumps).

## How `Codebase/` Is Organized

Each subsystem compiles as a standalone static library in `Codebase/CMakeLists.txt` and composes into the umbrella target `sky_engine`:

```text
+-------------------------------------------------------------------------+
|                              sky_engine                                 |
+-------------------------------------------------------------------------+
|  Platform & Dev:     sky_platform (13: Game, ModuleBarn), sky_dev (12)  |
|  Gameplay & Social:  sky_gameplay (7), sky_services                     |
|  Account, UI & Cap:  sky_account (8), sky_ui (11), sky_capture (19)     |
|  Audio & Render:     sky_audio (9), sky_render (10)                     |
|  Sim & Creatures:    sky_animation (16), sky_locomotion (15),           |
|                      sky_ai (17), sky_physics (14), sky_input (18)      |
|  World & Avatar:     sky_avatar (6), sky_net (5) + sky_enet,            |
|                      sky_state (4)                                      |
|  Foundation:         sky_meta (3), sky_crypto (2), sky_core (1),        |
|                      sky_lua (Lua 5.2.4)                                |
+-------------------------------------------------------------------------+
```

### Subsystem Map (**1,302 indexed C/C++ files across 19 Systems**)

| System | Directory | CMake Target | Files | Status / Test Executable |
| :--- | :--- | :--- | :---: | :--- |
| [System 1: Core Engine](systems/01-core.md) | `include/core/`, `src/core/` | `sky_core` | 104 | Complete (`test_core`) |
| [System 2: Cryptography & Hashing](systems/02-crypto.md) | `include/crypto/`, `src/crypto/` | `sky_crypto` | 24 | Complete (`test_crypto`) |
| [System 3: Meta-Object & Lua VM](systems/03-meta-lua.md) | `include/meta/`, `src/meta/`, `lua/` | `sky_meta`, `sky_lua` | 72 | Complete (`test_meta`, `test_lua`) |
| [System 4: State & World Barns](systems/04-state.md) | `include/state/`, `src/state/` | `sky_state` | 148 | Complete (`test_state`) |
| [System 5: Network Protocol & ENet](systems/05-net-enet.md) | `include/net/`, `src/net/`, `enet/` | `sky_net`, `sky_enet` | 90 | Complete (`test_net`, `test_enet`) |
| [System 6: Avatar & Mechanics](systems/06-avatar.md) | `include/avatar/`, `src/avatar/` | `sky_avatar` | 66 | Complete (`test_avatar`) |
| [System 7: Gameplay & Progression](systems/07-gameplay.md) | `include/gameplay/`, `src/gameplay/` | `sky_gameplay` | 237 | Complete (`test_gameplay`) |
| [System 8: Account & Cloud Backend](systems/08-account.md) | `include/account/`, `src/account/` | `sky_account` | 66 | Complete (`test_account`) |
| [System 9: Audio & Sound](systems/09-audio.md) | `include/audio/`, `src/audio/` | `sky_audio` | 58 | Complete (`test_audio`) |
| [System 10: Rendering & VFX](systems/10-render.md) | `include/render/`, `src/render/` | `sky_render` | 103 | Complete (`test_render`) |
| [System 11: UI & TGUI Framework](systems/11-ui.md) | `include/ui/`, `src/ui/` | `sky_ui` | 127 | Complete (`test_ui`) |
| [System 12: Dev Tools & Telemetry](systems/12-dev.md) | `include/dev/`, `src/dev/` | `sky_dev` | 37 | Complete (`test_dev`) |
| [System 13: Platform & Lifecycle](systems/13-platform.md) | `include/platform/`, `src/platform/` | `sky_platform` | 26 | Complete (`test_platform`) |
| [System 14: Physics & Geometry](systems/14-physics.md) | `include/physics/`, `src/physics/` | `sky_physics` | 20 | Complete (`test_physics`) |
| [System 15: Locomotion & Rails](systems/15-locomotion.md) | `include/locomotion/`, `src/locomotion/` | `sky_locomotion` | 35 | Complete (`test_locomotion`) |
| [System 16: Animation & Cloth](systems/16-animation.md) | `include/animation/`, `src/animation/` | `sky_animation` | 29 | Complete (`test_animation`) |
| [System 17: Creatures, AI & Steering](systems/17-ai.md) | `include/ai/`, `src/ai/` | `sky_ai` | 33 | Complete (`test_ai`) |
| [System 18: Input & Touch](systems/18-input.md) | `include/input/`, `src/input/` | `sky_input` | 16 | Complete (`test_input`) |
| [System 19: Media, Capture & Replay](systems/19-capture.md) | `include/capture/`, `src/capture/` | `sky_capture` | 11 | Complete (`test_capture`) |

Vendored third-party libraries supporting these targets include **ENet 1.3.17** (`sky_enet`), **Lua 5.2.4** (`sky_lua`), **Yoga v1.19.0** (`sky_yoga`), **Dear ImGui v1.89.9** (`sky_imgui`), **meshoptimizer** (`sky_meshoptimizer`), **qrcodegen** (`sky_qrcodegen`), **stb** (`sky_stb`), **Vulkan / volk / VMA**, and **FMOD Studio** (`'FMST'` / `'STUB'`).

## End-to-End Application Flow (Boot to Frame Loop)

To understand how the 19 subsystems connect at runtime, trace one boot and one frame through the engine:

```text
+-------------------------------------------------------------------------+
| 1. OS Boot & Host Bridge (WinMain / NativeActivity -> Bridge/Bootloader)|
|    Reads AppInfo.tgc + CLI args -> creates BridgeParameters -> OnStart()|
+-------------------------------------------------------------------------+
                                    |
                                    v
+-------------------------------------------------------------------------+
| 2. Game Startup (GameEntry -> Game::Alloc -> Game::Initialize)          |
|    - Allocates 9 bounded Heaps (System, Module, Scratch, Level, Render, |
|      Resource, Streaming, Sound, Enet)                                  |
|    - Starts Lua 5.2 VM (LuaAlloc) & MetaLuaInitialize (_G.game, Vars.*) |
|    - Configures Vfs + ResourceBundleBarn across Data/ bundles           |
|    - Links subsystems & dependencies via ModuleBarn into ModuleGroups   |
+-------------------------------------------------------------------------+
                                    |
                                    v
+-------------------------------------------------------------------------+
| 3. Per-Frame Tick (Game::Update -> Game::UpdateSync -> ModuleBarn)      |
|    Boot -> LoadingResources (Boot.lua, Persistent.lua) -> Ready:        |
|    OnEvent -> Update (Net, Input, Avatar, AI, Gameplay, Physics) ->     |
|    UpdateLate (Cameras, Audio, UI) -> BuildScene (34 SceneRenderLists)  |
+-------------------------------------------------------------------------+
                                    |
                                    v
+-------------------------------------------------------------------------+
| 4. Frame Presentation (Game::Render -> Compositor -> VulkanRenderer)    |
|    RenderFlush (UI/Hud/Debug) -> Compositor passes (Shadow, Opaque,     |
|    Sky, Ocean, Transparency, Bloom/Tonemap, HUD) -> PostRender          |
+-------------------------------------------------------------------------+
```

## Core Architectural Pillars

1. **Global Namespace `::` and Authentic Sub-Namespaces**
   Nearly all engine classes live in `::`. Specialized scopes use `Net`, `OS`, `tgui`, `tguiStyles`, `tguiPrefabs`, `Steering`, `Terathon`, and `VulkanShader`.
2. **Modules and Barns Instead of Deep Inheritance**
   Rather than allocating thousands of independent heap objects or building a heavy ECS, the engine groups gameplay and world subsystems into `Module`s (a 12-byte non-polymorphic descriptor storing `m_classId`, `m_flags`, and `m_moduleId`) and fixed-capacity **Barns** (such as `AvatarBarn`, `PickupBarn`, `SpiritBarn`, `EventBarn`, `MPVarBarn`). Barns preallocate pools (`ObjectPool`) or contiguous arrays to avoid dynamic allocation churn during gameplay.

3. **Clumps for Variable-Length Level Object Groups**
   Designer triggers, `StateSwitch`, and `LevelNode`s toggle variable-sized groups of `Object*` entities atomically through `Clump` and `ClumpBarn`.
4. **Reflection Without Heavy Virtual Tables (`MetaClass` & `ObjectFactory`)**
   `MetaSystem` registers C++ layouts and methods once at startup and binds them to Lua (`_G[ClassName].__funs`, `.__vars`, `.new`). Binary level loaders (`Objects.level.bin`, `.json`) instantiate objects by name through `ObjectFactory`.
5. **Centralized Runtime Tweak Variables (`tweaks::*`)**
   All tunable `k*` parameters live centrally in `<domain>/<domain>_tweaks.h` headers (`namespace tweaks::<Class>`), indexed into Lua `Vars.<FileStem>.<Name>` and `DebugTweak` for live tuning and regression tests.
6. **Bit-Packed State Replication (`BinaryStream`, `BitPacker`, `MPVar`)**
   Multiplayer synchronization combines `BitPacker` bit streams, deterministic hashes (`LevelHasher`, `UuidHasher`, `DeltaHasher`), `MPRoot`/`MPNode`/`MPVar` state variables, and `SnapshotWriter`/`SnapshotReader` XOR Zero-RLE deltas over ENet.
7. **Link-Isolated Decoupling & ABI Parity (`*Hooks`, `Pimpl`, `Pod`/`Base` Split)**
   Subsystems avoid circular library links via runtime callback hook tables (e.g., `GameSubsystemHooks`, `StepControllerExternalHooks`, `FmodStudioSoundSystemHooks`, `MarkupDataContext`), fixed-size opaque storage / `Pimpl` handles (`Input`, `ButtonMapping`, `WebRemote`, `LightHouse`, `FurBarn`, `LurkerBarn`), non-16-aligned `*Base` structs preventing MSVC `vfptr` padding bloat before SIMD `Matrix4` / `Color` members (`ColorValueBase`, `LightShroomBase`, `LightseekerLightBase`, `JellyfishBase`), and strict ODR boundaries (such as System 7 reusing `gameplay/candle_gate.h`'s `Event` instead of `core/event.h`).

## Game Data Layout

Windows `0.26.3` (`279033`) game assets sit in `build/data/` across `AppInfo.tgc`, `13` locale `Strings/*.lproj/Localizable.strings` files, and `11` asset bundles under `build/data/assets/` (**8,767** files across `.mesh`, `.meshes`, `.spv`, `.ref`, `.ktx`, `.bank`, `.bin`, `.animpack`, `.lua`, `.luac`, `.json`, `.slug`, `.fnt`, `.vol`, `.bnvib`, `.manifest`, `.dat`).
