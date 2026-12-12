# System 6: Avatar & Player Mechanics

System 6 (`sky_avatar` — **33 headers** in `include/avatar/` and **33 implementation files** in `src/avatar/`, **66 files** total) models every Sky child ("Sky Kid") in the world — the local player, up to 7 remote multiplayer avatars, and up to 51 NPC/spirit/bot avatars — along with ground/rail locomotion, aerodynamic flight, cape energy, wing buffs, death/rebirth sequences, cosmetics, shouts, handholding graphs, social bonds, and rendering.

> **Mental Model:** Think of `AvatarBarn` (`3,439,552 B`) as a **59-slot fixed-memory avatar simulator** (`55,632 B` per `Avatar`) where every Sky Kid—whether local player (slot `0`), remote peer (slots `1..7`), or NPC/bot (slots `8..58`)—is built from the exact same modular components (`AvatarLoco` + `FlightComputer`, `AvatarEnergy`, `AvatarDeath`, `AvatarPose`, `AvatarCollision`, `AvatarOutfit`, `AvatarRender`, `AvatarFollow`, `AvatarShout`). Local avatars drive simulation and emit `PlayerState` snapshots, remote avatars interpolate buffered network samples via `AvatarRemote`, and bots/spirits reuse the same body pipeline via `AvatarAi` / `AvatarBot`. Runtime classes reside in global namespace `::` (with module-scoped `tweaks::*` tunables in their respective headers).

---

## Architecture Overview

```text
+-----------------------------------------------------------------------------+
|                    AvatarBarn (3,439,552B / 0x347BC0, Module)               |
|  - 59 Fixed Inline Avatar Slots (55,632B / 0xD950 each):                    |
|    Slot 0 = Local Player | Slots 1..7 = Remote Peers | Slots 8..58 = Bots   |
|  - 16 Full-LOD Renderers + 26 x 512 KB Mesh Pool | kAvatarJob Parallel Tick |
+-----------------------------------------------------------------------------+
         |                        |                          |
         v                        v                          v
+--------------------+  +--------------------+  +-----------------------------+
| Movement & Physics |  | Life & Progression |  | Cosmetics, Audio & Social   |
| AvatarLoco (3,520B)|  | AvatarEnergy (768B)|  | AvatarOutfit (6,320B)       |
| FlightComputer(32B)|  | WingBuff / Drop /  |  | OutfitDefs (4.21MB) / Shop  |
| AvatarPose (19.8KB)|  |   Deposit          |  | AvatarRender (48,512B)      |
| AvatarCollision    |  | AvatarDeath (1952B)|  | AvatarDiamonds (4,432B)     |
| AvatarMoveAlongRail|  | AvatarBuff (3,776B)|  | AvatarFlair (3,632B)        |
| AvatarManip / Trick|  |                    |  | AvatarShout (128B)/ShoutBarn|
+--------------------+  +--------------------+  | AvatarFollow / FollowGraph  |
         |                                      | AvatarRelationship (600B)   |
         v                                      | AvatarTouch / PickUpAbleBarn|
+--------------------------------------------+  | AvatarSound (832B)/Karaoke  |
| Bots, Remote & Events                      |  | AvatarGuidance (168B)       |
| AvatarAi (704B) | AvatarBot (272B)         |  +-----------------------------+
| AvatarRemote (944B) | AvatarEvents (256B)  |
| SpawnAvatarsBulk / InVolume / OnRail       |
+--------------------------------------------+
```

---

## 1. `AvatarBarn`, `Avatar` Slots & Bulk Spawning

- **`AvatarBarn` & `Avatar` (`avatar_barn.h`)**: `AvatarBarn` (`3,439,552` bytes, `Module`) preallocates **59 fixed `Avatar` slots** (`55,632` bytes each) rather than heap-allocating avatars at runtime:
  - **Slot `0`**: Local player avatar (`m_isLocal = true`).
  - **Slots `1..7`**: Remote multiplayer room peers (8-player room cap).
  - **Slots `8..58`**: NPC, spirit, and tutorial bot avatars (`51` slots).
  - Resolves identities (`GetAvatarByPlayerId`, `GetAvatarByUuid`, `GetAvatarFromMPIndex`), notifies `AvatarObserver`s, executes parallel `kAvatarJob` updates, and answers spatial queries (`OBBIntersectAnyAvatar`, `GetClosestAvatar`).
- **`SpawnAvatarsBulk` (`spawn_avatars_bulk.h`)**: Dev/event bulk-spawning `Event`s (`SpawnAvatarsBulk` 144B base, `SpawnAvatarsInVolume` 160B using random or HCP lattice packing, `SpawnAvatarsOnRail` 160B along a `Rail` cross-section).

---

## 2. Locomotion, Aerodynamic Flight, Collision & Poses

- **`AvatarLoco` (`avatar_loco.h`, `3,520` bytes / `0xDC0`)**: Core kinematic controller driving walking, running, sliding, swimming, jumping, orientation interpolation (`ForwardToOri` / `OriToForward`), magnetic `Poi` attractors (`32` x `32`B), external `ForceEntry` impulses (`32` x `32`B), `AutoTargetData` (`136`B), flame targeting (`SetFlameTarget`), rubber-band immunity (`SetRubberBandImm`), and a `1,024`-entry `LocoHistoryEntry` (`80`B) ring buffer for interpolation/anti-cheat.
- **`FlightComputer` (`flight_computer.h`, `32` bytes embedded inside `AvatarLoco`)**: Consumes `64`-byte `FC_Input` telemetry and computes open-wing / closed-wing flight aerodynamics — lift, `ApplyFlightComputerBodyDrag`, wind advection, ground-effect updrafts, and automatic pitch leveling (`kAutoPitch`).
- **`AvatarMoveAlongRail` (`avatar_move_along_rail.h`, `752` bytes, `Event`)**: Moves avatars smoothly along a `Rail` spline using a `64`-sample `SpeedCurveSample` (`8`B) LUT, `96`-byte `AvatarRailState`, and `32`-byte `AvatarSwayState` banking/spin.
- **`AvatarManip` (`avatar_manip.h`)**: Scripted puppeteering (`AvatarKinematicOverride`, `KinematicOverrideType`, `CutsceneTransform`, `InteractionAnimLock`) and grinding events (`AvatarGrindToMarker` 56B, `AvatarGrindToPos` 240B).
- **`AvatarTrick` (`avatar_trick.h`)**: Tracks flight acrobatic rolls/flips (`AerialTrickState`, `AerialTrickType`, exponential angular damping `-2.0698` / `-6.6943`) and trick prop attachments (`AvatarTrickType`: `"CrabRock_01Persistent"`, `"Candle"`, `"CurrencyCandy"`).
- **`AvatarCollision` (`avatar_collision.h`, `3,824` bytes / `0xEF0`)**: Maintains skeletal `BoneAlignedCapsule` (`56`B -> `Capsule` `48`B) and `BoneAlignedSphere` (`32`B -> `Sphere` `32`B) primitives filtered by `Limb` bitmask for raycasts (`RaycastHit`), sphere sweeps (`SweepHit`), and touch overlaps (`SphereOverlapInfo`).
- **`AvatarPose` (`avatar_pose.h`, `19,792` bytes)**: Evaluates the skeletal hierarchy across `AvatarState` postures, `11` `StanceType` personality sets, two-bone handholding IK, foot ground adaptation, head look-at, and `176`-byte `BodyKeyFrame` (`PoseBone`) network samples.

---

## 3. Energy, Wing Buffs, Consumable Buffs & Death / Eden Flow

- **`AvatarEnergy` (`avatar_energy.h`, `768` bytes / `0x300` at `Avatar + 0x28`)**:
  - Tracks cape flight wedges (XOR-obfuscated against memory tampering), core flame, underwater breath, rain/dark-water drain, `73` indexed `EnergyRule` triggers (`m_rules[73]` at `+0x124`), injury knockback/drops (`Wound`, `DropParams`, `WoundFxParams`), and multiplayer proximity recharge (`SuperCharge`).
  - Separately simulates local (`UpdateLocal`) and remote (`UpdateRemote`) avatars.
- **`WingBuff` (`wing_buff.h`)**:
  - `WingBuff` (`320`B): World Child of Light collectible (`WingBuffType`, `WingBuffStatus`).
  - `WingBuffDeposit` (`304`B): Eye of Eden statue deposit station (`WingBuffDepositState`).
  - `WingBuffDrop` (`240`B): Scattered winged light orb dropped when struck by krill, crabs, or dark water.
  - `WingBuffProgression`: Maps total winged light count to cape wedge count (`GetLevelAtWingBuffCount`, `GetWingBuffCountForLevel`).
- **`AvatarDeath` (`avatar_death.h`, `1,952` bytes / `0x7A0` at `Avatar + 0xB0`)**:
  - Handles **non-storm death** (crawling on light loss, black-screen fade at 9s, death text at 11s, respawn at 16s) and **Eye of Eden storm death** (`m_UpdateStorm` petrifying `12` `144`-byte `DeathPoseSlot`s, `kDLevelTime = 4.5s`, and soul/rebirth follow-target transitions).
- **`AvatarBuff` (`avatar_buff.h`, `3,776` bytes / `0xEC0`)**: Manages up to `64` active `56`-byte `BuffInstance` slots across `30` `AvatarBuffEffectType`s, `AvatarBuffFxType` tiers, `AvatarBuffRecipientType` scopes, and `BuffDef` configurations.

---

## 4. Cosmetics, Rendering, Flair, Cape Diamonds & Audio

- **`AvatarOutfit` (`avatar_outfit.h`, `6,320` bytes / `0x18B0`) & `OutfitState` (`88` bytes)**:
  - Tracks `10` equipment slots (`OutfitSlotType`: Horn, Hair, Mask, Neck, Wing, Body, Arms, Feet, Prop, Hat), `7` `OutfitColorType` tint channels, `10` `OutfitVoiceType` vocal presets, height/scale, and temporary spell/closet previews (`SetTempById`, `SetTempColor`).
- **`OutfitDefs` (`outfit_defs.h`, `4,214,928` bytes / `0x405090`)**: Parses `OutfitDefs.json` into `2,064`-byte `OutfitOption`s, `216`-byte `OutfitOptionAbility` entries, `80`-byte `OutfitAttachment` bone sockets, and `112`-byte `WingStarColor` charge gradients.
- **`OutfitSelect` (`outfit_select.h`) & `OutfitShop` (`outfit_shop.h`)**:
  - Wardrobe closets (`OutfitSelect` 304B, `OnOutfitShopPurchase`, `CloseOutfitShop`) and shop UI/events (`OutfitShopMenu` 368B extending `Menu` 56B, `ButtonEvent` 656B, `OutfitShopButton` 768B, `ClosetLockedButton` 672B, `OnUnlockOutfit` 64B, `SpendingFx` 144B, `ShopCurrencyType`).
- **`AvatarRender` (`avatar_render.h`, `48,512` bytes / `0xBD80`, 64-byte aligned)**:
  - Manages `OutfitRenderSlot`s (`3,648`B each with `5` `512`-byte `VertexRender` stages), `VertexData` (`936`B), `BufferSplitter` (`56`B), async cloth/skinning via `AvatarSkinJob` (`304`B), and spherical-harmonics ambient probe sampling via `AvatarProbeJob` (`16`B).
- **`AvatarDiamonds` (`avatar_diamonds.h`, `4,432` bytes / `0x1150`)**: Batches instanced cape back star pips (`AvatarDiamondSet` 24B, `16` `CapeDiamondStyle`s, `DiamondTier`, `80`-byte `DiamondInstanceData` up to 200 per `InstanceBuilder` batch).
- **`AvatarFlair` (`avatar_flair.h`, `3,632` bytes / `0xE30`)**: Drives `32` `80`-byte `FlairEmitterConfig` particle trails, cape pulse, `ImmediateVar` (`12`B) curves, and `144`-byte `HuskFX` darkness-drain shader effects (`HuskFxType`).
- **`AvatarSound` (`avatar_sound.h`, `832` bytes / `0x340`)**: Plays surface-aware footsteps, wing flaps, sliding/wind loops (`64`-byte `PersistentSound` + `16`-byte `SoundRef`), and instrument sustain voices.

---

## 5. Shouts, Handholding, Relationships, Touch, AI & Events

- **`AvatarShout` (`avatar_shout.h`, `128`B) & `ShoutBarn` (`shout_barn.h`, `9,792`B, `Module`)**:
  - Steps `ShoutState` (`Idle -> Charging -> Releasing -> Cooldown`), spawns `304`-byte expanding `Shout` acoustic waves (`SourceType`), triggers pitch-varied consecutive honks, reveals nearby spirits/winged light on radar, and enforces `kShoutAntihack` rate limits.
- **`AvatarFollow` (`avatar_follow.h`, `1,408`B) & `AvatarFollowGraph` (`avatar_follow_graph.h`, `6,408`B)**:
  - Maintains a directed acyclic graph of up to `80` `80`-byte `AvatarFollow::Attachment` links (`FollowEntity` 48B, `Slot`) for handholding chains, piggyback, and friend warp. Resolves hand-slot collisions, breaks cycles with priority tie-breakers, and synchronizes reciprocal holds (`SetReciprocal`, `UpdateTree`).
- **`AvatarRelationship` (`avatar_relationship.h`, `600`B)**: Stores `36`-byte `Relationship` records tracking `FriendshipLevel`, unlocked tree nodes (`SocialOfferType`), wax/candle gifting (`OnWaxGiftGiven`, `BondSyncRpc`, `WaxSyncRpc`), and name reveal (`ForceShowName`).
- **`AvatarTouch` (`avatar_touch.h`, `256`B) & `PickUpAbleBarn` (`32,832`B)**: Detects candle lighting and spirit touch overlaps and manages `64` `512`-byte `PickUpAble` carryable props (`PickUpRequestRpc` 56B, `SyncPickUpItemRpc` 96B, `ForcePickUpItem` / `ForceDropItem` / `ForceGiveItem`).
- **`AvatarGuidance` (`avatar_guidance.h`, `168`B)**: Guides avatars toward `Guide` beacons (`ArrivalAction` default `7.5f`) and supports remote rail hijacking (`RailHijackOptions`).
- **`AvatarKaraoke` (`avatar_karaoke.h`, `40`B)**: Synchronizes multiplayer musical duets (`KaraokeNoteEntry` 12B, `KaraokeTapResult`, `PianoButtonRpc` 72B).
- **`AvatarAi` (`704`B), `AvatarBot` (`272`B, `BotStrategy`), `AvatarRemote` (`944`B) & `AvatarEvents` (`256`B)**:
  - `AvatarAi` / `AvatarBot` drive companion perception, look-at, and `AncestorEngineMode` spirit behaviors.
  - `AvatarRemote` runs `RemoteJitterBuffer` dead reckoning over `RemoteKinematicSample`s and projects `RadarPoint` (`48`B) / `UISerendipityTag` (`56`B) HUD markers.
  - `AvatarEvents` dispatches `AvatarEmoteEvent` (`112`B), `AvatarFriendLabelEvent` (`112`B), `AvatarHandholdEvent` (`72`B), `AvatarRailEvent` (`80`B), `AvatarInteractionEvent` (`64`B), and `AvatarCutsceneTrigger` (`96`B).
