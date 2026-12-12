# System 4: World State, Level Barns & Cameras

System 4 (`sky_state` — **75 headers** in `include/state/` and **73 implementation files** in `src/state/`, **148 files** total) represents everything that makes up a Sky level at runtime: the host bootloader bridge, world streaming graph, binary level loading, double-buffered replicated world/player snapshots, spatial ambience blending, the prioritized camera stack, render scene bucketing, terrain/cloud/ocean simulation, checkpoints, and world entity barns.

> **Mental Model:** Think of `sky_state` as the **theater stage, lighting rig, snapshot ledger, and generic pool warehouse** of a Sky level. It owns the world topology (`World`, `LevelLink`), binary `.lob4` object instantiation (`LevelObjects`, `ClumpBarn`), double-buffered replication state (`LevelStateBarn` `62,816 B`, `PlayerState` `19,280 B`, `SnapshotWriter`/`Reader`), spatial ambience/cameras (`Environment`, `CameraSystem`, `WhiskerCamera`), physical world surfaces (`TerrainBarn`, `CloudParticleBarn`, `Ocean`), and reusable entity/prop pools (`PlaceableBarn`, `FlameBarn`, `PickupBarn`, `SpiritBarn`, `EmitterBarn`, `MenuBarn`) that [System 7 (Gameplay)](07-gameplay.md) later populates with concrete mechanics. Symbols live in global namespace `::`, with runtime tunables centralized in `include/state/state_tweaks.h` (`tweaks::*`).

---

## Architecture Overview

```text
+-----------------------------------------------------------------------------+
|                         Bootloader & World Streaming                        |
|  Bridge / Bootloader ---> World (80 LevelNodes) ---> StreamLevelLinkBarn    |
|  AllLevelList & WorldInfo -> LevelBarn / LevelData / ChangeLevelManager     |
+-----------------------------------------------------------------------------+
         |                                |                         |
         v                                v                         v
+--------------------+  +------------------------------+  +-------------------+
| Level Loading      |  | Replication & Snapshots      |  | Render & Cameras  |
| LevelObjects (.lob4|  | LevelStateBarn (14,960B x2)  |  | CameraSystem      |
| ClumpBarn (4096)   |  | PlayerState (19,280B)        |  | WhiskerCamera     |
| PrefabBarn (32KiB) |  | SnapshotWriter/Reader (XOR+  |  | CameraGuideBarn   |
| LevelMeshBarn      |  |   Zero-RLE + DeltaHasher)    |  | Environment       |
| LevelInstanceModel |  | PlayerLevelState (96B)       |  | Scene (34 lists)  |
+--------------------+  +------------------------------+  +-------------------+
         |                                |                         |
         v                                v                         v
+-----------------------------------------------------------------------------+
|                     World Simulation & Entity Barns                         |
|  TerrainBarn/Octree/Blob | Ocean/Water/FixedPit | CloudParticleBarn/Card    |
|  StarFragmentBarn | PickupBarn | PlaceableBarn | FlameBarn | FlowerBarn     |
|  SpiritBarn | EmitterBarn | MusicBarn | SheetMusicBarn | GeoNoteBarn        |
|  FriendBarn | MenuBarn | DynamicMenuBarn | GuideBarn | ParentBarn | TVBarn  |
+-----------------------------------------------------------------------------+
```

---

## 1. Host Bridge, World Streaming & Level Loading

### 1.1 Host Bootloader Bridge (`bridge.h`, `Bridge.cpp`, `Bridge_android.cpp`)

`Bridge` (`3,072` bytes; `Bridge_android` `3,592` bytes in Dev builds) is the platform-agnostic seam connecting the native host executable (`WinMain` / `NativeActivity`) to `Game` (`ProgramInterface`):
- Embeds `Bootloader` (`3,048` bytes implementing `BootloaderInterface`), holding app version, server hostname, and platform services (`Renderer`, `SoundSystem`, `SystemAccounts`, `SystemAnalytics`, `SystemCommerce`, `SystemIO`, `SystemProperties`, `SystemRemoteConfig`, `SystemSupport`, `SystemUI_bootloader`).
- Receives `BridgeParameters` (`72` bytes in Dev, leading `40` bytes in Release) and forwards OS lifecycle, resize, pause/resume, `AudioDeviceType`, `InputMode`, and `TGCButton` (`117` virtual buttons) events to `ProgramInterface`.

### 1.2 World Graph, Portals & Level Transitions

- **`World` & `LevelNode` (`world.h`, `world_info.h`)**: `World` (`23,280` bytes) tracks up to `kMaxLevelsInWorld = 80` spatial `LevelNode` regions (`288` bytes each). Each `LevelNode` pairs a `levelName` (`TgcString`, default `"MentalSpace"`), a bounding `Clump*`, a `Matrix4Pod` transform, and OBB streaming/hysteresis volumes. `WorldInfo` (`160` bytes, extending `Resource` 120B) stores streamable zone pack metadata.
- **`AllLevelList` (`all_level_list.h`, `AllLevelList.h`, `bad_levels.h`, `badLevels.c`)**: `AllLevelList` (`136` bytes, extending `Resource`) loads the universe-wide level manifest (`Data/Scripts/Bin/AllLevelList.lua`) with `AllLevelListObserver`. `badLevels.c` validates `WorldAreaId` exclusions in pure C.
- **`LevelLink` & `StreamLevelLink` (`level_link.h`, `stream_level_link.h`)**:
  - `LevelLinkBarn` (`19,584` bytes) owns up to `80` `LevelLink` (`240` bytes) portals with 64-byte `Obb` trigger volumes and `ExitDetails` spawn anchors.
  - `StreamLevelLinkBarn` (`4,048` bytes) owns `8` `StreamLevelLink` (`496` bytes) seamless slipstream/meditation portals, replicated via `18`-byte `StreamLevelLinkState`.
- **`ChangeLevel`, `ChangeLevelWithFade` & `ChangeLevelManager` (`change_level.h`)**: `ChangeLevel` (`88`B) and `ChangeLevelWithFade` (`136`B, stepping through `FadePhase` out/hold/in) queue transitions into `ChangeLevelManager`, automatically falling back to `"Home"` if `accessFailed` is flagged.
- **`LevelURLBarn` (`level_url.h`)**: `24`-byte module owning a `368`-byte `LevelURLContext` to format and parse `level://` deep-link URLs (`LevelURLParams`, `ParsedLevelURL`).

### 1.3 Binary Level Loading, Clumps, Prefabs & Lifecycle Triggers

- **`LevelObjects` & `LoToc` (`level_objects.h`)**: `LevelObjects` (`2,264` bytes, with a 2,056-byte `SourceArray` of up to `kMaxLevelObjectSources = 64` source paths) parses `.lob4` binary level packages (`kLoMagic = 0x4C4F4234`, `"LOB4"`). Its `44`-byte `LoToc` header locates class tables, object records (`LevelObjectInstance`), string tables, and fixups, constructing objects via `ObjectFactory` and computing the 16-bit `LevelHasher` checksum in `RegisterLevelObjectsForHotDate`.
- **`LevelBarn`, `LevelData`, `LevelDataBarn`, `LevelAllocatedDataBarn` (`level_barn.h`, `level_data.h`, `level_allocated_data.h`)**:
  - `LevelData` (`752` bytes) tracks per-level asset load/LOD state; `LevelDataBarn` (`5,520` bytes) stores `LevelParameters`, bake previews, and `80`-byte `KillBox` out-of-bounds respawn triggers.
  - `LevelAllocatedDataBarn` (`103,024` bytes, `Module`) manages up to `288` arena-allocated `LevelAllocatedData` (`16`B) and `LevelAllocatedObject` (`24`B) instances tied to level load/unload ticks.
  - `LevelStatistics` (`82,504` bytes, Dev Build) records an `80 x 16` table of `LevelStatType` (`36`B) bake, heap, and collision metrics.
- **`Clump` & `ClumpBarn` (`clump.h`, `clump_barn.h`)**: `ClumpBarn` (`507,024` bytes) owns an embedded `408,656`-byte heap and a `4,096`-slot pool of `24`-byte `Clump` containers (`kMaxClumpCapacity = 0xFFFE`). A `Clump` groups variable-length `Object*` lists so level triggers, `StateSwitch`, and `LevelNode`s can enable, disable, or compact entire object groups together.
- **`Parent` & `ParentBarn` (`parent.h`)**: `ParentBarn` (`70,768` bytes) pools `160`-byte `Parent` transform constraints binding child `Object`s to parent `Object`s, `Npc`s, avatars, or skeleton bones, topologically sorting dependencies across `Update()` and `UpdateLate()`.
- **`PrefabBarn` & `CodePrefab` (`prefab.h`)**: `PrefabBarn` (`33,168` bytes) owns a `StaticHeap<32768>` arena and `32`-slot pool of `24`-byte `CodePrefab` objects.
- **`BSTGuidBarn` (`bst_guid_barn.h`)**: `8,208`-byte barn storing up to `1,024` `8`-byte `BSTGuid` Binary Scene Tree GUID entries.
- **`OnLevelStart` & Level Branch Events (`on_level_start.h`)**: Auto-starting `Event` nodes evaluated on level load: `OnLevelStart` (`64`B), `OnGameLoading` (`56`B), `OnGameReady` (`56`B), `OnBetaMode` (`64`B), `OnDemoMode` (`56`B), `OnConsoleMode` (`64`B), `OnPCMode` (`64`B), `IfTweakVar` (`96`B), and `IfLevelHasAvailableQuest` (`72`B).

### 1.4 Checkpoints (`checkpoint.h`)

- **`CheckpointBarn` (`2,576` bytes)**: Manages `268`-byte `AccountCheckpoint` records synced to the backend, `80`-byte `Checkpoint` respawn/teleport beacons, `16`-byte `CheckpointState` clump-resume lists, `112`-byte `DebugWarpPos` QA anchors, and `AnalyticsCheckpoint` telemetry beats.
- **Checkpoint Events**: `CheckpointRestore` (`96`B), `ClearCheckpointState` (`56`B), `IfInHomeLevel` (`112`B), `SetLevelAsHomeLevel` (`48`B), and `OnDidCompleteArc` (`64`B).

---

## 2. Replicated World & Player State Snapshots

Sky separates slow-changing level state (`LevelState`) from high-frequency avatar state (`PlayerState`) and compresses `PlayerState` over UDP/ENet using XOR + Zero-RLE differential snapshots:

```text
  Sender (Local Avatar)                                     Receiver (Remote Avatar)
  ---------------------                                     ------------------------
  PlayerState (19,280B)                                     PlayerState (19,280B)
         |                                                         ^
         v                                                         | ApplyDelta()
  SnapshotWriter (95,920B) --- [Zero-RLE XOR Delta + 8b CRC] ---> SnapshotReader (95,912B)
  (16-slot history ring,                                    (16-slot history ring,
   0xFEFEFEFE guard canaries)                                verifies DeltaHasher 8b)
```

### 2.1 `LevelState` & `LevelStateBarn` (`level_state.h`, `level_barn.h`)

- **`LevelStateBinary` (`14,960` bytes / `0x3A70`, 16-byte aligned)**: Flat POD buffer synchronized via `BinaryStream`. Houses `MoveObjectAlongRailEntry` (`16`B), `CandleGateState` (`76`B = 4B header + 6 x 12B `CandleGateSlot`), `RainSyncLevelState` (`8`B), `DarkCreatureNetState` (`20`B), `DarkstoneEntry` (`8`B x 512), `StarFragmentNetState` (`24`B), `AncestorEngineLevelState` (`36`B), `WaxChunkLevelState` (`64`B), `WorldQuestState` (`24`B), `FragmentCollectActivityState` (`24`B), `StageState` (`4`B), `MPBoolState`, `MPTimerState`, `MPIntPools`, `TurretState`, `KingState`, and `TagState`.
- **`LevelStateBarn` (`62,816` bytes / `0xF560`)**: Double-buffers `m_localState` (`+0x10`) and `m_remoteState` so authoritative incoming updates never tear mid-frame writes.
- **`PlayerLevelState` (`player_level_state.h`, `96` bytes)**: Per-player level synchronization header carrying `NetVersion` (`12`B) and `levelSequence` (`+0x0C`) to detect schema or level-object mismatches.

### 2.2 `PlayerState` & Differential `Snapshot` Sync (`player_state.h`, `player_state_delta.h`, `snapshot.h`)

- **`PlayerStateBinary` (`19,280` bytes / `0x4B50`) & `PlayerState`**: Encodes `StanceMode` (`Idle`, `Walking`, `Running`, `Gliding`, `Flying`, `Diving`, `Swimming`, `Sliding`, `HandHolding`, `Piggyback`, `Carried`, `Sitting`), `PlayerKinematicsBinary` (`112`B at `+0x4940`), `PlayerSpeedsBinary` (`8`B at `+0x4A08`), `PlayerEnergyBinary` (`12`B at `+0x4A24`), `PlayerMovementFlags`, `PlayerCosmetics`, `PlayerSocial`, and `PlayerQueuedState` (`1,096`B) containing `QueuedBodyKeyFrame` (`176`B / `0xB0` skeletal samples, optionally throttled via `kThirtyHzKeyframes`).
- **`Snapshot` (`5,640` bytes = 8B header + `5,632`B payload)**: Sequence-numbered compressed frame buffer.
- **`SnapshotWriter` (`95,920`B) & `SnapshotReader` (`95,912`B)**: Each holds a 16-slot ring buffer of `Snapshot`s guarded by `0xFEFEFEFE` canaries. `SnapshotWriter::GenerateDelta` XORs the current state against the last client-acknowledged base sequence and encodes runs of zero bytes with **Zero-RLE** (`PlayerStateDelta`), appending an 8-bit `DeltaHasher` checksum validated by `SnapshotReader::Read`.

---

## 3. Environment Blending, Camera Stack & Render Scene

### 3.1 Spatial Ambience (`environment.h`, `Environment.cpp`)

- **`Environment` (`233,696` bytes, `Module`)**: Evaluates up to `4` priority layers, each containing up to `96` `EnvHull` (`56`B) OBB volumes per variable type, plus up to `35` pooled `EnvNode` (`1,136`B) designer volumes.
- **`EnvVars` & `MetaLerper` (`24`B)**: `9` reflected `EnvVars` structs (`AmbienceSun` 80B, `AmbienceSky` 208B, `AmbienceFog` 40B, `AmbienceBloom` 20B, `AmbienceUnderwater` 64B, `AmbienceToneMap` 8B, `AmbiencePointLight` 48B, `CloudEnvParams` 8B, `FogVolumeParams` 16B) are smoothly blended by `MetaLerper` using reflection offsets without per-type boilerplate.

### 3.2 Camera Stack & `WhiskerCamera` (`CameraSystem.h`, `cameras.h`, `whisker_camera.h`, `camera_guide.h`, `pause_camera_config.h`)

```text
  Priority 6 (Highest): ManualControlCamera / PauseCameraConfig / SnapToCamCamera
         |
  Priority 0 (Lowest):  WhiskerCamera (3rd-person gameplay + CameraGuide hints)
         v
  CameraSystem (78,720B) --[BlendTransitionCamera cosine ease]--> Camera (1,136B GPU state)
```

- **`CameraSystem` (`78,720` bytes)**: Maintains a doubly-linked priority stack of `CameraNode`s (`304`B) delimited by `PassThruCamera` sentinels across `CameraType` lanes `0..6` (with `7` = `Invalid`), tracked safely via `CameraRef` / `CameraRefBase`. Concrete nodes include `LookAtCamera`, `SnapToCamCamera`, `ManualControlCamera`, `BlendTransitionCamera`, and `WhiskerCamera`, fed by `CameraKeyFrame` (`160`B) and `CameraState` (`112`B) to emit the final `1,136`-byte GPU `Camera` (projection, jittered TAA matrices, frustum rays, and previous-frame reprojection).
- **`WhiskerCamera` (`1,552` bytes)**: Primary gameplay camera casting avoidance whiskers (`UpdateWhiskers`, `UpdateCollision`), applying handheld/impact shake (`UpdateShake`), blending `CameraGuide` framing hints (`CamHintSettings` 16B, `ScreenSizeHint` 24B), and driving DOF and radial flight blur.
- **`CameraGuideBarn` (`11,552` bytes)**: Pools `72` `160`-byte `CameraGuide` OBB volumes (`CameraGuideOBB`) plus `72`-byte `LevelCameraDefaults` triggers.
- **`PauseCameraConfig` (`264` bytes, `Event`)**: Cycles up to `32` scenic `CameraKeyFrame` viewpoints while idle or paused (`PauseCameraState`).

### 3.3 Render Scene & Level Geometry (`scene.h`, `LevelMesh.h`, `level_model.h`, `level_instance_model_barn.h`)

- **`Scene` (`4,640` bytes)**: Collects `112`-byte `DrawPacket` submissions into `34` `136`-byte `RenderList` queues (`SceneRenderList` `0..33`, e.g., `VisibilityMesh`, `TerrainDepth`, `Opaque`, `OpaqueTwoFace`, `Pano`, `Ocean`, `Ghostly`, plus Dev-only lists `34..39`) configured by `40`-byte `RenderListSettings` and sorted via `RenderSortMode` (`None`, `BackToFront`, `FrontToBack`, `ByShader`).
- **`LevelModelBarn` (`56,608` bytes), `LevelModel` (`16`B), `LevelMaterial` (`2,032`B), `LevelShaderParam` (`112`B)**: Manages placed geometry and per-material shader/texture overrides.
- **`LevelMeshBarn` (`4,473,120` bytes)**: Pools up to `1,536` `LevelMesh` (`2,912`B) entities with `144`-byte `LevelMeshShaderParam` overrides, LODs, repulsion fields, and sprite passes (`SpriteRendering`, `ModelRenderPass`).
- **`LevelInstanceModelBarn` (`24`B handle -> `135,248`B `LevelInstanceModelBarnData`)**: Batches up to `512` `256`-byte `LevelInstanceModel` entries grouped by `128`-byte `LevelInstanceModelGroup`s, emitting packed `80`-byte `LevelInstanceGpuEntry` records per frame.

---

## 4. Terrain, Clouds & Ocean Simulation

- **Terrain (`terrain_barn.h`, `terrain_blob.h`, `terrain_octree.h`)**:
  - `TerrainBarn` (`24`B) manages `TerrainModel`, `TerrainMesh`, `TerrainLodChunk`, and dynamic `SandRippleEmitter` footsteps/impacts.
  - `TerrainBlob` (`640`B, `OrientedBoundingBox` `96`B) defines CSG implicit primitives (`BlobShape`: Cone, Sphere, Spiral, Cube, Rail, Wedge, Rail_Tube; `BlobType`: Solid, Inverted, Paint, Replace, Erosion, Bump; `BlobNoise`) for procedural marching-cubes terrain.
  - `TerrainOctree` (`96`B) provides `AABB` spatial octrees for raycasts, shadow cascades, and triangle queries.
- **Clouds (`cloud_particle_barn.h`, `cloud_tex_gen.h`, `cloud_card.h`)**:
  - `CloudParticleBarn` (`51,248`B) simulates a `1,024`-particle Structure-of-Arrays ring buffer (`12`-byte `CloudParticleRenderData`) and `32` `64`-byte `CloudPhysicsSphere` disturbance volumes that recharge flying avatars.
  - `CloudTexGen` (`1,536`B, `Module`) generates 3D density/noise volumes and `64`-byte spherical-harmonics `CloudProbe` lighting grids.
  - `CloudCardBarn` (`132,512`B) pools `512` `128`-byte `CloudCard` billboards and `128`-byte `CloudCardRuntime` descriptors for distant silhouettes.
- **Ocean & Water (`ocean.h`)**:
  - `Ocean` (`13,072`B) runs `UpdateOceanJob` for Gerstner waves, manages `656`-byte `Water` volumes (`WaterType::water` vs toxic `ooze` draining cape energy) and `112`-byte `FixedPit` cutouts (`footprint`, `cutout`, `drain`), and answers `IsInWater`, `DepthInWater`, `NearestWaterIsDark`, and `RaycastAgainstWater`.

---

## 5. World Simulation, Economy & Interactive Barns

- **Stars, Wax & Economy**:
  - `StarFragmentBarn` (`183,248`B): Owns `128` `StarFragment` (`592`B) entities (Winged Light, Memory Fragments, Dark Shards), `FragmentSpawner` (`176`B) pools, and `StarFragmentParams` (`304`B).
  - `PickupBarn` (`3,648`B, `Module`) & `PickupEmitter` (`1,072`B, `1`-byte `PickupEmitterLevelState`): Tracks collected wax/currency across `CurrencyType` (`0..30+`), batching claims via `CollectPickupBatchServerRequestEvent` (`2,648`B) and `EmitterPickupRecord` (`72`B).
  - `FlameBarn` (`467,440`B): Pools `448`-byte `Flame` entities (`FlameType`, `FlameSound`) and `5` embedded `928`-byte `SpriteRenderer`s (Flame, CandleAura, HeartAura, StarAura, Rainbow).
  - `FlowerBarn` (`3,766,624`B): Generates procedural meadows from `288`-byte `FlowerPatch` regions into `24`-byte `FlowerVert` instances, plus `720`-byte interactive `LightFlowerPatch` plants.
- **Placeables, Spirits & VFX**:
  - `PlaceableBarn` (`2,153,088`B) & `Placeable` (`496`B): Manages `32` prop slots (unlocked `0..7`, stage `8..23`, locked `24..31`), `64` `960`-byte `PlaceableDef`s, and network sync (`PlaceableRpc` 224B, `DestroyPlaceableRPC` 72B). `SharedSpaceHomeShrine` (`192`B, `shared_space_home.h`) manages Nest/Home privacy (`SharedSpaceHomePrivacy` RPCs).
  - `SpiritBarn` (`93,536`B): Drives `AncientSpirit` (`1,184`B) memory trails and `SpiritOrb` (`960`B) guides (`SpiritState`).
  - `EmitterBarn` (`2,540,224`B): Pools `3,072` `784`-byte `Emitter`s (`EmitterRef` 16B) and `1,024` `128`-byte `ManualSpawnRecord` bursts, backed by `EmitterDefTown` (`258,864`B, `528`-byte `EmitterDef`s) and `LevelEmitterParam` (`1,216`B). `AnimationEmitter` (`1,968`B, `animation_emitter.h`) attaches up to `11` emitters directly to skeletal `AnimationInstance` playheads.
  - `LensFlareBarn` (`104,672`B) & `LensFlair` (`192`B, authentic spelling): Computes screen-space flares in `LensFlareJob` (`32`-byte `LensFlareInst`).
  - `LevelUpFx` (`240`B), `StarBlingFx` (`144`B), and `LevelUpFxRpc` (`80`B) (`level_up.h`): Synchronize friendship/spirit level-up effects.
- **Audio, Music, Social, UI & Video Barns**:
  - `MusicBarn` (`2,096`B): Coordinates `80`-byte `MusicCue` transitions, `32`-byte `MusicSeekFader`, and `1,088`-byte `MusicSyncTable` multiplayer sync.
  - `SheetMusicBarn` (`25,968`B): Catalogs `104`-byte `SheetMusicEntry` / `SheetMusicDef` scores and drives `SheetMusicKaraoke` (`15`-key pitch mapping, `3000`ms approach, `16`-slot ring buffer) and `56`-byte `SheetMusicTracker`.
  - `GeoNoteBarn` (`98,480`B): Streams `1,168`-byte `GeoNote` social candles/boats (`1,056`B `GeoNoteData`, `832`B `SocialData`, `8`B `EmojiEntry`/`EmojiReaction`, `80`B `DisablePlaceNoteRegion`).
  - `FriendBarn` (`5,344`B, `Module`): Caches `64` `72`-byte `Friend` entries and drives the `656`-byte `FriendGame` join state machine (`JoinFriendState`).
  - `BuddyRequestBarn` (`1,120`B): Drives co-op puzzle prompts (`64`-byte `BuddyRequestSlot`, `BuddyRequestState` `0..12`).
  - `AudienceBarn` (`24`B -> `28`B `AudienceMember`) & `AudienceReservationBarn` (`24`B -> `104`B `AudienceReservationService`, `408`B `AccountAudienceReservationRequest`): Power mega-concert crowds and venue reservations (AURORA / SkyFest).
  - `GuideBarn` (`123,216`B): Pools world guidance beacons (`GuideSlot` / `Guide`) and `104`-byte `GuideRail` splines.
  - `MenuBarn` (`1,312`B) & `DynamicMenuBarn` (`9,520`B): `MenuBarn` owns `56`-byte `Menu` instances and `OpenMenu`/`OnOpenedMenu` events; `DynamicMenuBarn` instantiates JSON-driven `DynamicMenuDefs` (`50,192`B) controls (`DynamicMenuParagraphDef`, `DynamicMenuListDef`, `DynamicMenuImageDef`, `DynamicMenuLinkDef`, `DynamicMenuEventTimeCounterDef`, `DynamicMenuAPPurchaseButtonDef`).
  - `VideoTextureBarn` (`24`B) & `TVBarn` (`24`B): Decode video streams (`VideoStreamDesc`), parse WebVTT subtitles (`VideoSubtitleTrack` / `VideoSubtitleCue`), run broadcast schedules (`VideoScheduler`, `Video`, `VideoControl`, `IfVideoSupported`), and render in-world `TVScreen` quads.

All System 4 runtime tweak variables (`CameraPlaceable`, `Environment`, `WhiskerCamera`, `Ocean`, `CloudParticleBarn`, etc.) are centralized in `Codebase/include/state/state_tweaks.h`.
