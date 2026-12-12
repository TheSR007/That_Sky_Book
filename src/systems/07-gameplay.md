# System 7: Gameplay

System 7 (`sky_gameplay` — **119 headers** in `include/gameplay/` and **118 implementation files** in `src/gameplay/`, **237 files** total) is where the world comes alive. While [System 4 (State & World)](04-state.md) owns the generic `Level` container, `Placeable` spatial hooks, `Event` triggers, and snapshot buffers, System 7 implements every specific interactive mechanic that players touch in *Sky*: quests, ancestor spirits, constellations, candles and gates, dark dragons and storm hazards, collectible winged light, social spaces, shared memories, musical instruments, mini-games, seasonal shops, and cozy interactive props.

> **Mental Model:** Think of `sky_state` as the theater stage, lighting rig, and script cue system (`Event`, `Placeable`, `LevelState`), and `sky_gameplay` as all the actors, puzzles, props, creatures, and social playgrounds performing on that stage. Nearly every gameplay class either inherits from `Event` (an invisible trigger or manager activated by level scripts), inherits from `Placeable` (a 3D interactive prop placed in the world or summoned from a player's back), or sits inside `Game` as a global `*Barn` / `*Lord` pool manager.

---

## 1. High-Level Architecture & Link Invariants

Because `sky_gameplay` is huge and touches almost every subsystem below it (`core`, `state`, `net`, `avatar`, plus upward data hooks to `account`, `audio`, `render`, and `ui`), the engine enforces strict physical and linkage boundaries so `sky_gameplay` compiles cleanly without circular link errors or ODR collisions.

```text
+-------------------------------------------------------------------------+
|                           System 7: sky_gameplay                        |
|                                                                         |
|  +-----------------------+   +---------------------+   +--------------+ |
|  | Progression & Lore    |   | Light, Wax & Hazard |   | Props & Toy  | |
|  | - QuestBarn / Prefab  |   | - CandleBarn / Gate |   | - BathTub    | |
|  | - NpcBarn / Ancient   |   | - WaxChunk / Pickup |   | - BeachBall  | |
|  | - Seasons / Constell. |   | - DarknessManager   |   | - TeaSet     | |
|  | - Achievements/Spirit |   | - DarkCreature(Krill|   | - BuddyBarn  | |
|  +-----------+-----------+   | - Storm/Rain/Shard  |   | - ClockTower | |
|              |               +----------+----------+   | - Race/Soccer| |
|              v                          |              +------+-------+ |
|  +--------------------------------------+---------------------+-------+ |
|  |                    Social, UGC & Economy Layer                     | |
|  | - SharedSpaceBarn / SpellBarn / StageBarn / RecordingCandleBarn    | |
|  | - SocialFeedBarn / V2 / Shrines / MessageBoats / Chat / GiftTree   | |
|  | - FriendDisplayLord / RelationshipMenu / ItemBarn / Shop / Lootbox | |
|  +--------------------------------------------------------------------+ |
|                                                                         |
|  Shared Invariants:                                                     |
|  - Gameplay `Event` (48B) comes ONLY from `gameplay/candle_gate.h`      |
|  - `CandleGateSlot` (64B runtime) != `state/level_state.h` (12B saved)  |
|  - Decoupled Context/Event-out patterns keep audio/physics optional     |
+------------------------------------+------------------------------------+
                                     |
        inherits Placeable / Event   |   snapshots, RPCs, tweaks
                                     v
           sky_state (04)   /   sky_net (05)   /   sky_avatar (06)
```

### Critical Architectural Rules in `sky_gameplay`
1. **Gameplay `Event` vs. `core/event.h` (`LNK2005` Isolation):** Gameplay headers and sources never `#include "core/event.h"` directly; instead, triggers inherit the 48-byte `Event` defined in `gameplay/candle_gate.h` and `ButtonEvent` / `TriggerButtonEvent` from `gameplay/season_quest_giver.h`. This prevents duplicate `Event::Event()` definitions when linking `sky_core` and `sky_gameplay` together.
2. **`LevelState` vs. `CandleGateSlot` Separation:** `state/level_state.h` defines a 12-byte serialized `CandleGateSlot` for persistence, whereas `gameplay/candle_gate.h` defines a 64-byte runtime `CandleGateSlot`. Gameplay headers forward-declare `struct LevelState;` and pass nullable `LevelState*` pointers rather than including `state/level_state.h` alongside `candle_gate.h`.
3. **Decoupled Simulation Contexts:** Props that touch physics, animation, audio, or rendering (`WindChimes`, `BeachBall`, `CrabCurse`, `Dazzle`, `HackySackGame`, `Buddy`) accept lightweight `*UpdateContext` structs and emit discrete event records (`WindChimesAnimState`, `CrabCurseSoundEventType`, `HackySackStepEvent`) rather than hard-linking unfinished higher-level libraries into unit tests.
4. **Centralized Runtime Tweaks (`gameplay_tweaks.h`):** All debug and balance tuning variables (`tweaks::BeachBall::kShowBeachBallDebug`, `tweaks::Beamo::kBeamoDebugMode`, `kBeamoDebugSpheres`, etc.) live in one central `include/gameplay/gameplay_tweaks.h` header, included by `.cpp` translation units as needed.

---

## 2. Core Gameplay Patterns

Almost every class in System 7 follows one of four structural idioms:

| Pattern | Typical Size / Lifetime | How It Works |
| :--- | :--- | :--- |
| **`*Barn` / `*Lord` Pool** | Large fixed-capacity flat array inside `Game` | Pre-allocates all runtime slots up front (zero per-frame heap churn): e.g. `CandleBarn` (`768` candles), `DarkstoneBarn` (`512` darkstones), `BubBarn` (`2,048` bubbles), `NpcBarn` (`130` NPCs), `FriendDisplayLord` (`150` friend statues). |
| **`Event` / `ButtonEvent` Subclass** | `48B` base (`Event`) or `656B` (`ButtonEvent`) | Attached to `.lob` level triggers and activated via `OnStart()` / `Update()` / `OnStop()`. `autoStart` sits at `Event + 0x28`. |
| **`Placeable` Subclass** | `~512B`–`900B` (inherits ~`496B` `Placeable`) | World props placed in levels or spawned from a player's back (`PlaceableMode`: preview, placed, carried, shop display). |
| **`Def` + `NetState` / `RPC` Split** | Compact `36B`–`952B` defs & `48B`–`224B` RPCs | Static JSON/Lua design templates (`QuestDef`, `NpcDefs`, `CollectibleDef`, `RelationshipAbilityDef`) separated cleanly from mutable runtime slots and wire RPC payloads. |

---

## 3. Quests, Spirits, NPCs, Seasons & Constellations

This pillar orchestrates guided storytelling, daily objectives, ancestor memory replays, seasonal events, and realm gate progression.

### Quests & Daily / Seasonal Givers
* **`QuestBarn` (`647,808 B`):** The master quest coordinator. Manages both player quest state (`QuestPlayerState`, `72 B`, holding 16 `WorldQuestPlayerEntry` slots of `4 B` each) and active shared world quests via `WorldQuestPool` (`23,208 B` = 16 `WorldQuest` slots of `1,448 B`).
  * Static config records: `QuestDef` (`128 B`), `WorldQuestDef` (`184 B`), `WorldQuestEntry` (`568 B`), `CreatureQuestDef` (`88 B`), `CreatureQuestWaveDef` (`96 B`), `WorldQuestTable` (`176 B`), and `Activity` (`24 B`).
  * Progression enums & authority: `WorldQuestStateCode`, `QuestState`, `QuestStartType`, `QuestJoinType`, `QuestAvailabilityType`, and `LegacyQuestId`. Driven by `QuestStateManager` (`136 B`), `OnQuestState` (`144 B`), and synchronized with `FinishQuestRpc` (`48 B`).
* **`QuestPrefab` Family (`quest_prefab.h`):** Ready-made level prefabs inheriting `Event` / trigger wiring for common quest archetypes:
  * `QuestPrefab` (`416 B`) base orchestrator
  * `Carry` (`480 B`) — escort/transport objectives
  * `Gather` (`432 B`) — light/item collection objectives
  * `GatherAncestor` (`464 B`) — spirit memory gathering
  * `GatherCreature` (`656 B`) — creature herding / rescue
  * `ScavengerHunt` (`592 B`) — multi-node exploration hunts
* **`DailyQuestsGiver` & `SeasonQuestGiver` (`daily_quests_giver.h`, `season_quest_giver.h`):**
  * `DailyQuestsGiver` (`136 B`) + `TalkToQuestGiver` (`672 B`) implement the Home / Aviary quest shrine workflow with `DailyQuestRequestState` handling client-server activation and candle reward redemption.
  * `SeasonQuestGiver` (`176 B`) pairs with `SeasonQuestButton` (`704 B`), `TalkToSeasonQuestGiver` (`672 B`), and `TalkToSeasonQuestGiversBackpack` (`672 B`). Also provides System 7's canonical `ButtonEvent` (`656 B`) base.

### Ancestor Spirits, NPCs & Shop Trees
* **`AncientSpirit` (`1,184 B`, `ancient_spirit.h`):** Implements the signature walk-the-light memory replay mechanic. Transitions through `AncientSpiritStartState` and `AncientSpiritQuestState`, steering the glowing spirit shell along memory nodes while players carry the flame through darkness or rain before watching the final kneeling cutscene.
* **`NpcBarn` (`2,709,776 B`, `npc.h`, `npc_events.h`):** A massive pooled barn holding `130` pre-allocated `Npc` slots (`20,816 B` each) backed by `NpcDefs` (`78,864 B`) and `SpiritInfo` metadata. Companion event actions in `npc_events.h` drive cutscene animation (`Npc_PlayAnim`, `104 B`), friendship/expression unlocks (`Npc_RelationshipAbility`, `152 B`), and spirit-guided level warps (`Npc_Teleport`, `120 B`).
* **`SpiritShop` & `SpiritShopsResource` (`spirit_shop.h`, `spirit_shops_resource.h`):** `SpiritShop` (`328 B`) renders and manages an individual spirit's branching unlock tree (nodes, locks, spells, wing buffs, cosmetics). `SpiritShopsResource` (`1,132,952 B`) caches the full world catalog of loaded spirit shops, triggered by `OpenSpiritShopButton` (`768 B`) and `PurchaseSpiritShopItem` (`224 B`).
* **`Constellations` & `ConstellationGateBarn` (`constellations.h`, `constellation_gate.h`):**
  * `Constellations` (`860,208 B`) manages Home / realm constellation tables (`Constellation` `640 B`, `ConstellationItem` `200 B`, `ConstellationMarker` `104 B`, keyed by `ConstellationName`), handling both spirit constellations and the friend constellation orbit.
  * `ConstellationGateBarn` (`25,584 B`) manages up to `16` `ConstellationGate` (`336 B`) realm barriers with explicit requirement evaluators (`ConstellationGateLevelRequirement`, `ConstellationGateCollectibleRequirement`, `ConstellationGateOutfitRequirement` checked against `OutfitRequirementType`) and gate `State`.

### Seasons, Scheduled Events & Achievements
* **`Seasons` (`49,728 B`, `seasons.h`):** Tracks active and historical seasonal campaigns (`Season` `784 B`, `SeasonTemplateEntry` `96 B`), quest availability, seasonal candle conversion, and cosmetics.
* **`ScheduledEventBarn` & `EventCurrencyBarn` (`scheduled_event.h`, `event_currency.h`):**
  * `ScheduledEventBarn` (`2,584 B`) schedules recurring in-world events (e.g., Days of Bloom/Sunlight, Granny's dinner, Geyser eruptions, Eden reset) using `ScheduledEvent`, `ScheduledEventDef`, and `ScheduledEventSchedule`, kept aligned to server UTC via `OnLocalTime` (`80 B`) and `SyncTimeRPC` (`56 B`).
  * `EventCurrencyBarn` (`9,608 B`) parses `EventCurrencyDef` (`72 B`) records and maps `EventCurrencyClientType` aliases (tickets / seasonal tokens) to UI counters and daily pickup caps.
* **`AchievementBarn` & `AchievementShrine` (`achievement.h`, `achievement_shrine.h`):**
  * `AchievementBarn` (`45,704 B`) tracks `AchievementDef` (`184 B`), `DailyQuestDef` (`152 B`), and `AccountAchievement` (`72 B`), counting up to **345** distinct metrics across `AchievementStatType`, grouped by `AchievementStatGroupType`, alongside `AchievementId`, `DailyQuestDifficulty`, and `DailyQuestDisplayType`.
  * `AchievementShrine` (`832 B`) holds 4 `AchievementShrineChild` (`72 B`) components and drives activation cutscenes via `SequenceState`.

---

## 4. Light, Wax, Candles, Gates, Darkness & Storms

This pillar governs *Sky*'s core thermodynamic loop: players spend light to fly and open doors, gather wax from flames and dark plants to forge candles, and lose winged light when battered by rain, dark water, Krill, or Eden's shattering storm.

### Candles, Flames & Gates
* **`CandleBarn` (`683,936 B`, `candle.h`, `candle_events.h`):** Pre-allocates `768` `Candle` (`112 B`) slots and `CandleObject` (`208 B`) visual instances, typed by `CandleMeshType`. Triggered in levels by `CandleCreate`, `CandleDestroy`, and `CandleLight`.
* **`CandleGate` & `Gate` (`candle_gate.h`, `gate.h`):**
  * `CandleGate` (`784 B`) manages multi-player candle doors with up to `6` `CandleGateSlot` (`64 B`) flames, interactive `CandleGateOfferEvent` (`672 B`), `PendingDeposit` (`12 B`) optimistic local deposits, and `CandleGateAnalyticsEvent` telemetry.
  * `Gate` (`608 B` / `648 B` `NeoGate`) handles physical/synchronized barrier doors across peers via `GateSyncRpc` and `GateDupeBlockRpc` (preventing double-triggers on race conditions).
* **`BlazeBarn` & `EmberBarn` (`blaze.h`, `ember.h`):**
  * `BlazeBarn` (`73,760 B`, `256` `Blaze` slots of `288 B`) handles dynamic flame emitters/burnable clusters (`BlazeRpc` `56 B`, `OnBlaze` `72 B`).
  * `EmberBarn` (`10,272 B`, `64` `Ember` slots of `160 B`) handles lingering glowing embers spawned during burn/blaze reactions.

### Wax, Pickups & Star Fragments
* **`Pickup` & `WaxPickupSpawnerZone` (`wax_pickup.h`, `wax_pickup_spawner_zone.h`):**
  * `Pickup` (`352 B`) + `PickupEmitterBarn` (`8,608 B`) drive individual glowing wax orbs and seasonal candle sparks through `PickupState` and `WaxPickupType`, dispatched via `OnWaxPickup` (`64 B`), `OnForgeGift` (`64 B`), and `PickupGoTo` (`56 B`), with `WaxPickupEffectBehavior` particle flight toward the player's candle meter and `RedeemAwardFailHintType` fallback UI.
  * `WaxPickupSpawnerZone` (`4,752 B`, `Event`) spawns region-wide random floating, ground-hugging (`WaxSpawnerRayHit`), or interactive pickup models (`WaxSpawnerPickupNode` `272 B`, `WaxPickupNodeState`) governed by `WaxPickupSpawnerZoneType`, deterministic daily seeding, and `WaxSpawnedItemRecord` telemetry.
* **`WaxChunkBarn` (`10,352 B`, `wax_chunk.h`):** Pre-allocates `32` `WaxChunk` (`288 B`) physics balls (such as social bonfire wax buns), supporting 3 size tiers (`WaxChunkType`), 3 physics modes (`WaxChunkSimMode`: Default, NoPhysics, Firework), regional pushes (`WaxChunkForce` `64 B`, `WaxChunkForceType`), and `Create/Activate/PopWaxChunkRpc`.
* **`StarFragment` & `FragmentScoreKeeper` (`star_fragment.h`, `fragment_score_keeper.h`):** Powers timed multi-player fragment collection races (e.g., Season of Shattering / Aurora shards). Configured by `StarFragmentParams` (`304 B`) and four enums (`StarFragmentBehaviorType`, `StarFragmentGatherType`, `StarFragmentRadarType`, `StarFragmentCoreCompleteCondition`), scored cooperatively in `FragmentScoreKeeper` (`4,176 B`, `State`).

### Darkness, Krill, Rain & Eye of Eden Storms
* **`DarknessManager` (`224 B`, `darkness_manager.h`, `darkness_events.h`):** Tracks environmental shadow/drain fields, `LightNode` (`32 B`) safe havens (`OnLightNode` `72 B`), wing-shatter death effects (`DarkDeathFx` `48 B`), and networked wing-loss notifications (`DarknessDeathRpc` `64 B`, `SmokeMonsterRpc` `88 B`).
* **`DarkCreatureBarn` (`8,496 B`, `dark_creature.h`):** Drives Dark Dragons (Krill). Each `DarkCreature` (`704 B`) runs a patrol/searchlight/wind-up/charge `DarkCreatureState` machine driven by `DarkCreatureParams` (`104 B`), classifying spotted avatars or crabs (`DarkCreatureTargetType`) and broadcasting `WindUpRpc`, `ChargeRpc`, and `LostTargetRpc`.
* **`DarkstoneBarn` (`373,888 B`, `darkstone.h`):** Pre-allocates `512` `Darkstone` (`624 B`) burnable darkness plants and manages procedural/scripted `SoulTrap` (`168 B`, `SoulTrapType`) crystal formations via `SetSoulTrap` (`64 B`), `SpawnSoultraps` (`448 B`), and `DarkstonePluckRpc` (`56 B`).
* **`RainBarn` (`252,880 B`, `rain.h`):** Simulates realm rain volumes (Hidden Forest) via `RainCurtain` (`144 B`), `RainInst` (`12 B`), and runtime parameter triggers (`SetRainParams` `72 B`) that drain cape energy unless sheltered.
* **`StormEventSpawnerBarn`, `MeteorFall`, `ShardFall`, `Shardnado` (`storm_event_spawner.h`, `meteor_fall.h`, `shard_fall.h`, `shardnado.h`):**
  * `StormEventSpawnerBarn` (`148,624 B`) coordinates world-scale Shattering / Eden eruptions through `StormEventSpawner` (`26,576 B`), `StormEventDef` (`640 B`), `DarknessSpawnWaveDef` (`808 B`, `DarknessContentType`), and `ThorTheMasterOfStorm` (`1,456 B`, `ThorNodeTrigger` `24 B`) lightning strikes.
  * `MeteorFall` (`368 B`, `MeteorFallPhase`), `ShardFall` (`2,704 B`, `16` `ShardFallEntry` slots of `160 B`), and `Shardnado` (`1,456 B`, `16` `ShardnadoShard` slots of `80 B`) govern falling red/black shard barrages and swirling vortex debris.

---

## 5. Collectibles, Items, Hints, Shops & Lootboxes

This pillar bridges world exploration, player inventory/props, contextual onboarding tutorials, and storefront transactions.

* **`CollectibleBarn` & `collectible_events.h` (`collectibles.h`, `collectible_events.h`):**
  * `CollectibleBarn` (`80,064 B`) manages world collectibles (`Collectible` `192 B`, `CollectibleDef` `256 B`, typed by `CollectibleType`: Winged Light, Emotes, Voices, etc.) and checks `CollectibleAvailability` plus equipped `CollectibleVoice`.
  * `collectible_events.h` implements `Star` (`240 B`, shiny Children of Light statues), `Unlock` (`144 B`), `CollectCollectible`, and `StormKeyUnlock` (Eden statue deposits that award Ascended Candles).
* **`ItemBarn` (`98,896 B`, `item.h`, `item_events.h`):** Holds `60` active carried/summoned `Item` (`336 B`) instances plus specialized subclasses:
  * `Item_Ball` (`528 B`), `Item_CrabShell` (`384 B`), `Item_DragDeluxe` (`448 B`), `Item_GodKey` (`384 B`), `Item_PointAt` (`368 B`), `Item_PremiumCandle` (`592 B`), `Item_Shield` (`448 B`, oriented with `FrontAxis`).
  * Synchronized via `OfferCandleRpc` (`96 B`, `OfferAction`), `UseItemRpc` (`48 B`), and `AcceptGiftButton` (`656 B`).
* **`HintBarn`, `HintCam` & `SetCameraShake` (`hint.h`, `hint_cam.h`, `hint_events.h`, `camera_shake.h`):**
  * `HintBarn` (`24,288 B`) holds `94` priority-ordered `Hint` (`256 B`) slots (`HintType` `0..93`, where lower index = strictly higher priority) with `TextArgs` (`144 B`). A subtle engine invariant: `SetHint` initializes a **2-frame TTL** (`framesRemaining = 2`), while `HintBarn::Update` decays `visibleCountdown` at the top of the tick and `framesRemaining` at the bottom without wiping active slots — ensuring contextual prompts vanish cleanly on the exact frame gameplay stops requesting them.
  * `hint_events.h` provides `ActivateBSTHint` (`656 B`), `Npc_Prompt` (`104 B`), and `HideBubbleButtons` (`48 B`); `HintCam` (`160 B`) smoothly frames objectives; `SetCameraShake` (`80 B`) applies `dt`-clamped (`[0.0001f, 0.333f]`) trauma impulses.
* **`AccountShopInfo` & `AccountLootboxes` (`shop_info.h`, `lootboxes.h`):**
  * `AccountShopInfo` (`183,696 B`) indexes `ShopInfo` (`560 B`) storefronts and `ShopItemInfo` (`36 B`) prices/entitlements.
  * `AccountLootboxes` (`60,304 B`) caches granted bundle/spell rewards (`Lootbox` `168 B`) and executes redemption flows via `LootboxRedeemEvent` (`88 B`).

---

## 6. Social Spaces, Memories, Shrines, Chat & Relationships

*Sky* treats asynchronous and synchronous social expression as a core engine pillar: Shared Spaces, Shared Memories, Message Boats, concert stages, friend constellations, and tiered friendship trees.

* **Shared Spaces & Stage (`shared_space.h`, `shared_space_events.h`, `shared_space_shrine.h`, `shared_space_spell.h`, `stage.h`, `stage_events.h`):**
  * `SharedSpaceBarn` (`546,112 B`) manages user-decorated rooms (`SharedSpace` `4,336 B`, edited via `SharedSpaceEditState`). World entry points are handled by `SharedSpaceShrineBarn` (`59,072 B`, `SharedSpaceShrine` `368 B`, `SharedSpaceShrineFeed` `26,096 B`, `SharedSpaceNote` `848 B`).
  * `SharedSpaceSpellBarn` (`90,240 B`) lets players summon portable Shared Spaces anywhere via `SharedSpaceCandleEvent` (`4,512 B`), `SharedSpaceSpellFeed` (`27,840 B`), and `SharedSpaceSpellObject` (`848 B`).
  * `StageBarn` manages public performance areas (`StagePodium` `336 B`, `AccountStage`, `ClaimStageRpc`, `CancelClaimStageRpc`) where players book time on stage for instruments or skits.
* **Shared Memories / Social Recorder (`social_recorder.h`, `recording_candle.h`, `recording_shrine.h`):**
  * `SocialRecorderBarn` (`256 B`) records and plays back compressed avatar movement, pose, shout, and music streams inside `SocialRecorderContext` (`3,424 B`, driven by `SocialRecorderState`), using `SeekTable` (`32 B`) and `SocialChunkEntry` (`48 B`) for chunked streaming.
  * Placed and consumed in-world via `RecordingCandleBarn` (`94,128 B`, `RecordingCandleObject` `896 B`) and `RecordingShrineBarn` (`59,056 B`, `RecordingShrine` `448 B`, `RecordingShrineState`).
* **Social Feeds, Shrines & Message Boats (`social_feed.h`, `social_feed_v2.h`, `social_meditation_shrine.h`, `social_shrine.h`, `social_message_boat.h`, `social_hud.h`, `social_events.h`):**
  * `SocialFeedBarn` (`40,960 B`, `RequestState`, `QueueTaskType`, `SocialFeedType`) and its successor `SocialFeedV2Farm` (`25,968 B`, `SocialFeedPrompt` `200 B`, `SocialNoteBlockerNode` `112 B`, `SocialFeedTypeV2`) handle asynchronous server-backed note fetching, moderation blocking, and caching.
  * `SocialMeditationShrineBarn` (`61,552 B`, `SeasonMeditationShrine` `288 B`, `SocialMeditationShrineNote` `784 B`), `SocialShrineBarn` (`34,128 B`, `SocialShrine` `176 B` with Like/Edit/Delete/Hide/Report buttons), and `SocialMessageBoats` (`1,040 B`) display notes left by friends and strangers.
  * `SocialHud` (`18,280 B`) renders floating currency counters (`StateCounter` `336 B`, `StateMagazine` `48 B`, keyed by `SocialHudCurrencyType`) and unread notifications (`HintInbox` `1,184 B`), alongside `SocialTab` / `SocialMenu` and `social_events.h` (`CandleSpaceJoin`, `GiftMessageButton` with `AccountMessageType`, `LaunchFirework` with `FireworkPhase`, `SocialSeek`, `SocialSparkler`, `SocialGoTo` with `SocialGoToState` / `SocialGoToTimerBehavior`).
* **Chat, Friends, Gifts & Relationships (`chat.h`, `friend_display.h`, `gift_tree.h`, `gift_message_events.h`, `relationship_ability_defs.h`, `relationship_menu.h`, `relationship_menu_widget.h`):**
  * `Chat` (`49,520 B`) buffers recent `ChatMessage` (`840 B`) entries tagged with `ChatChannel`, `ChatSourceId` (`20 B`), and `ChatSourceInfo` (`88 B`), performing profanity filtering and translation state.
  * `FriendDisplayLord` (`7,840 B`) spawns up to `150` `FriendDisplay` (`496 B`) constellation statues in Home/Aviary plus `InviteDisplayLord` (`2,656 B`).
  * `GiftTree` (`480 B`, `GiftFruit` `96 B`) grows visual collectible hearts/light sent by friends; `GiftMessageBox` (`35,072 B`, `GiftMessageItem` `136 B`, `GiftMessageBoxState`, `GiftMessageBoxResultReason`, `AccountGiftMessageType`) handles daily heart-gift claims.
  * `RelationshipAbilityDefs` (`63,328 B`, `RelationshipAbilityDef` `952 B`), `RelationshipMenu` (`6,336 B`), and `RelationshipMenuWidget` (`160 B`, `RelationshipCostType`, `RelationshipNodeState`) render and unlock the player-to-player friendship tree.

---

## 7. Interactive World Props, Mini-Games, Companions & Flow Triggers

System 7 also contains dozens of specialized interactive props, cooperative mini-games, botanical/particle effects, and level-scripting flow gates:

| Sub-Category | Modules & Key Details |
| :--- | :--- |
| **Interactive Props & Furniture** | `BathTub` (`512 B`, `BathTubType`), `BirthdayFlags` (`512 B`), `BloomSapling` (`592 B`), `BloomTree` (`592 B`), `BubbleMachine` (`544 B`), `ButterflyFountain` (`624 B`), `Cannon` (`544 B`), `InstrumentRack` (`608 B`, `InstrumentTrackType`), `JuiceCup` (`672 B` + `WearJuiceCup` `48 B`), `LargeBonfire` (`512 B`), `LemonadeStand` (`608 B`), `MarshmallowSet` (`512 B`, `MarshmallowStick` `176 B`, `Marshmallow` `80 B`, `MarshmallowState`), `MusicShell` (`544 B`, `MusicShellType`: Standard / Office), `Pinwheel` (`528 B`), `Pipe` (`512 B`), `Rose` (`528 B`), `SkyArtBook` (`576 B`, `SkyArtBookSetup` `216 B`), `Sparkler` (`528 B`), `Spell` (`576 B`), `Table` (`528 B`, `TableMode`, `TableType`), `TeaSet` (`832 B`, `TeaSetAction`), `WindChimes` (`512 B`, `WindChimesAnimState`). |
| **Mini-Games & Sports** | `BeachBall` (`672 B`, `BeachBallStyle`: BeachBall / SnowBall + `BallGoal` `80 B`), `HackySackGame` (`896 B`, `HackySackStepEvent`), `PlaceableRace` (`4,384 B`, `32` `RaceCheckpoint` `64 B` + `PlaceableRaceSaveData` `2,096 B`, `RaceState`, `RaceMedalRank`, `PlaceableRaceRpcKind`), `SkyBallGoals` (`1,008 B`, `PlaceSkyBallGoalsPlaceableType`: CasualWood / CompetitiveStone, `SkyBallTeam`), `LoveBoat` (`1,264 B`, `LoveBoatSeatHearts` `656 B`). |
| **Companions, Spirits & Curses** | `BuddyBarn` (`88 B`, `8` utility-AI `Buddy` pets of `2,928 B`, `BuddyParams` `224 B`, `BuddyNetState` `112 B`, `BuddyPersonalityMode`, `BuddyAnimState`, `BuddyTargetKind`), `BotFlightCrew` (`784 B`, `AvatarScaleReference` `16 B`), `LineUpBarn` (`304 B`, `LeadDragonLineUp` `48 B`, `LineUpRole`, `LineUpState`, `LineUpType`), `VisitingVendor` (`896 B`, `6` cosmetic preview slots + `OnTapSwitchHat`, `VisitingVendorState`), `CatCurse` (`32 B`), `CrabCurse` (`48 B`, `8`-slot `CrabCurseVisualPool`, `CrabCurseAnimState`, `CrabCurseSoundEventType`). |
| **Environment Mechanics & Visual Pools** | `BeamoBarn` (`564,960 B`, `Beamo` `176 B`, `BeamoDecal` `128 B`, `BeamoRef` `384 B`), `BubBarn` (`366,624 B`, `2,048` `Bub` `176 B`, `SplashBub` `48 B`, `BubInst` `72 B`), `ClockTower` (`2,240 B`, `8` `ClockBell` `224 B`), `DazzleBarn` (`25,712 B`, `64` `Dazzle` `368 B`, `AdvancedDazzle` `72 B`, `SetDazzleProperties` `88 B`), `DazzleTouchBarn` (`1,376 B`, `DazzleChamScrubBarn` `17,424 B`, `DazzleChamScribe` `128 B`, `OnDazzle` `896 B`, `ScrubTargetType`), `DazzleSpin` (`576 B`, `OnDazzleSpinAligned` `88 B`), `HuskEffectBarn` (`27,744 B`, `192` `HuskEffect` `176 B`, `HuskGlowType`), `KelpForest` (`328 B`, `KelpLilypad` `224 B`), `MysticalSphereBarn` (`7,760 B`, `32` `MysticalSphere` `240 B`), `PortalBarn` (`7,296 B`, `12` `Portal` `480 B`, `PortalType`), `SquishySphereBarn` (`40 B`, `SquishySphere` `1,680 B`), `StrobeObject` (`208 B`), `TransporterBarn` (`2,600 B`, `16` `Transporter` launch pads), `TubeBarn` (`4,352 B`, `64` wind/water tubes). |
| **Meditation & Realm Transitions** | `MeditationBarn` (`25,632 B`, `32` `MeditationArea` circles of `800 B`, `MeditationType`, `MeditationDialogType`), `MeditationFire` (`152 B`, `MeditationFireServer` `56 B`, `MeditationTeleport` `224 B`, `GateFeedback` `128 B`, `ClearRecentPlayers` `48 B`). |
| **Level Flow, Randomizers & Retail Demo** | `DissolveEvent` (`96 B`, `DissolveEventImpl` `96 B`), `Enable`, `EnableByPlayerCount`, `EnableByPlayerId`, `EnableCollision`, `EnableSequence`, `ExclusiveEnabledGroup`, `FireLimit`, `LoopEnable`, `NetworkedRandomEnable`, `FireTriggerAtRandom` (`200 B`, `ShuffleBag`, `FireRandomlySelectedTriggers` `72 B`, `SetRandomFloat` `112 B`), `RandomSurfaceItems` (`96 B`), `TransformObject` (`224 B`, `ObjectValue` `24 B`), plus kiosk build flows `RetailDemoTitleScreen`, `RetailDemoLevelBoundary`, `RetailDemoCustomizeCharacter`, and `RetailDemoEndScreen` (`retail_demo_events.h`). |
