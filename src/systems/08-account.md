# System 8: Account, Cloud Backend & Commerce

`sky_account` (**34 headers** in `include/account/` and **32 implementation files** in `src/account/`, **66 files** total) is the engine's cloud-persistence, live-ops, commerce, and telemetry backbone. While [System 5 (Networking & ENet)](05-net-enet.md) handles low-level sockets, HTTP framing, MQTT, and peer-to-peer level rooms, System 8 gives those sockets domain meaning: login sessions, cloud save blobs, friend constellations, inboxes, in-app purchases, User-Generated Content (Shared Spaces, Shared Memories, Social Feeds), moderation infractions, A/B experiments, and real-time analytics.

> **Mental Model:** Think of `sky_account` as three interlocking pipelines wrapped around `AccountBarn` (`4,096 B`):
> 1. **Resource Sync Pipeline (`AccountResource` subclasses):** Declarative REST-backed state caches (wallet currencies, inventory unlocks, wing buffs, world quests, friend lists, inbox, map defs) that automatically fetch, parse JSON, and reconcile with local state.
> 2. **Command & Transaction Pipeline (`AccountServerRequest` & `AccountServerRequestEvent`):** Imperative REST RPCs (login, IAP order/receipt verification, gift messages, chunked UGC uploads/downloads, wing buff deposit/rebirth) queued through `AccountServerClient` (`1,120 B`) with token signing and rate throttling.
> 3. **Telemetry & Guardrails Pipeline (`Analytics`, `StarWatch`, `SoftBanBarn`, `AccountInfraction`, `ABTestingBarn`):** High-frequency MQTT event streaming, anti-spam disconnect monitoring, moderation bitmasks, and deterministic FNV-1a cohort bucketing.

All runtime classes and enums in `sky_account` reside in the global namespace `::` (plus `tweaks::*` in `include/account/account_tweaks.h`).

---

## 1. Core Account Architecture, Persistence & REST Pipeline

```text
+-----------------------------------------------------------------------------+
|                        AccountBarn (4,096 B, ::)                            |
|   AccountState (0..26: AuthReady > 22, Ready == 26, Locked == 16..18)       |
|   Login/Create flow | Outfit/Unlock queries | Registered AccountResources   |
+------+-------------------------------+-------------------------------+------+
       | local save / cache            | queues & syncs                | pushes telemetry
       v                               v                               v
+--------------+           +-------------------------+      +------------------+
| AccountData  |           | AccountServerClient     |      | Analytics (752B) |
| (8,800 B)    |           | (1,120 B)               |      | StarWatch(95,408)|
| - AuthInfo   |           | - NetUri (398 B @ +304) |      | (MQTT :443)      |
| - 64 Recent- |           | - 128b SessionToken     |      +------------------+
|   Players    |           | - Sign, Throttle, Retry |
+--------------+           +------------+------------+
       |                                | REST / HTTP JSON (HttpClient)
       v                                v
  Local VFS files               TGC Account Cloud APIs
```

### Key Foundational Classes
* **`AccountBarn` (`account.h`, `4,096 B`):** Exposed to Lua as `game:accountBarn()`. Coordinates login and account creation (`AccountState`), switching accounts, unlock ownership queries (`HasUnlock`, `PurchaseUnlock`, `SetOutfit`), friend/gift actions, and periodic updates across registered `AccountResource` caches.
* **`AccountData` (`account_data.h`, `8,800 B`):** Persists local credentials (`AccountAuthInfo`, `208 B` containing 16B `userUuid`, 16B `sessionUuid`, and session keys), user settings (`WriteUserData` / `ReadUserData`), previous game/level snapshots, 60-second auto-saves, and a **64-slot ring buffer** of `RecentPlayer` (`136 B` each = `8,704 B`) encounter profiles via `Vfs`.
* **`AccountServerClient` (`account_server_client.h`, `1,120 B`):** Owns the backend `NetUri` (`398 B` at offset `+0x130`), issues and formats 128-bit `AccountSessionToken` (`16 B`) auth headers, signs requests, enforces request throttling, and translates HTTP codes into `AccountServerStatusCode` and `AccountRequestStatus`.
  * *ODR Note:* `AccountSessionToken` here is kept isolated from `net/net_account_types.h` to avoid layout conflicts.
* **`AccountServerRequest` (`104 B`) & `AccountResource` (`384 B`, `account_resource.h`):**
  * `AccountServerRequest` is the base polymorphic container for outbound REST calls.
  * `AccountResource` extends `AccountServerRequest` with persistent sync tracking (`AccountResourceSyncStatus`, `AccountResourceType`), where `Sync()` checks bitmask `385` (`{Idle, Failed, Success}`) and `IsSyncing()` checks bitmask `0x7E`.
* **`AccountServerRequestEvent` (`64 B` base inheriting `48 B` `Event`, `account_server_request_events.h`):** Wraps async server requests inside level/quest scriptable `Event` nodes, including capacity-limited queuing via `QueuedAccountServerRequestEvent` (`72 B`) + `RequestQueue`. Examples include `SetCheckpointServerRequestEvent` (`336 B`), `BuyCandleWaxRequestEvent` (`80 B`), `SeasonQuestActivateRequestEvent` (`72 B`), `SeasonQuestClaimRewardRequestEvent` (`72 B`), `QuestRewardRequestEvent` (`136 B`), status unlock add/ack/delete/batch events (`96 B`–`16,456 B`), and wing-buff `Collect` / `Drop` / `Deposit` / `Convert` events (`64 B`–`104 B`).

---

## 2. Synchronized `AccountResource` Catalogs & `AccountServerRequests`

### Live Account Resources (`account_resources.h`, `account_map_data.h`, `account_achievement_stats.h`, `account_consumables.h`)

| Class | Size | Backend Data / Responsibility |
| :--- | :---: | :--- |
| **`AccountUserDataResource`** | `48,600 B` | Master cloud-synced save blob (base64 transport, FNV-1a integrity checksums, version recovery). |
| **`AccountWorldQuestResource`** | `57,736 B` | Persistent world quests, seasonal spirits, and guide shrines. |
| **`AccountWingBuffsResource`** | `29,072 B` | Permanent Wing Buffs unlocked from ancestor trees and restored after Rebirth. |
| **`AccountLocalNotificationResource`** | `9,672 B` | Schedules OS push alarms (`LocalNotification`, `1,160 B`) for Eden reset, Traveling Spirits, and events. |
| **`AccountConsumables`** | `9,608 B` | Inventory counts & cooldowns (`Consumable` `24 B`, `ConsumableDef` `160 B`) for spells, potions, and toys. |
| **`AccountMapDefs`** (`account_map_data.h`) | `65,928 B` | Fixed table of up to `512` map shrine/wing-buff entries (`AccountMapDef`, `128 B`) synced from `/account/get_map_defs`. |
| **`AccountCurrencyResource`** | `552 B` | Active wallet balances (candles, hearts, ascended candles, seasonal currency). |
| **`AccountForgeRatesResource`** | `520 B` | Daily candle-forging chevron tiers (`AccountForgeRate`, `32 B`) paired with `ForgeRateTierUpdateEvent` (`80 B`). |
| **`ScheduledEventResource`** | `480 B` | Calendar time-gates, seasonal intervals, daily resets, and active activities. |
| **`AccountUnlocksResource`** | `448 B` | Owned cosmetics (hair, capes, masks, outfits, instruments, props). |
| **`AccountStatusUnlocksResource`** | `448 B` | Unlocked emotes, stances, calls, and friendship abilities. |
| **`AccountDeviceCapabilitiesResource`** | `392 B` | Negotiates RAM, GPU tier, and refresh-rate profiles with backend. |
| **`AbilityDefResource`** / **`AppIconBadgeNumberResource`** | `384 B` | Syncs friendship ability tables and OS app-icon unread badge counts. |
| **`AccountAchievementStatsResource`** & `TrackingResource` | *Dynamic* | Cloud cache of `AchievementStatType` counters, resettable via Dev-build `AccountAchievementStatsResetRequest` (`/account/reset_achievement_stats`) and uploaded via `AccountAchievementStatsUpdateRequest`. |

### Explicit REST Requests (`account_server_requests.h`)
Alongside resource syncs, **`account_server_requests.h`** implements dedicated one-shot request objects paired directly to backend endpoints:
* **Auth & Config:** `AccountCreateRequest` (`720 B`, `/account/auth/create`), `AccountLoginRequest` (`1,184 B`, `/account/auth/login`), `AccountServerInfoRequest` (`312 B`, `/account/get_latest_build_version`), `AccountServerVars` (`496 B`, `/account/get_vars`), `AccountServerMOTDRequest` (`5,624 B`, `/account/get_motd`).
* **Matchmaking:** `AccountJoinFriendRequest` (`784 B`, `/account/join_friend_game`), `AccountJoinRandomRequest` (`760 B`, `/account/join_random_game`).
* **Progression, Wax & Eden:** `AccountCheckpointSetRequest` (`376 B`, `/account/set_checkpoint`), `AccountCollectPickupBatchRequest` (`2,688 B` packing `56 B` `PickupEmitterQueueItem`s, `/account/collect_pickup_batch`), `AccountBuyCandleWaxRequest` (`152 B`, `/account/buy_candle_wax`), `AccountAcknowledgeForgeRateResetRequest` (`144 B`), `AccountUpdateCollectibleRequest` (`176 B`), `AccountStartSeasonRequest` (`104 B`), `AccountFinalizeSeasonRequest` (`112 B`), `AccountRebirthRequest` (`136 B`), plus `/account/wing_buffs/{collect,drop,deposit,convert}` (`136 B`–`176 B`).
* **Unlocks, Chat & Support:** Status unlock add/ack/delete/batch requests (`144 B`–`16,496 B`), `AccountSendChatMessageRequest` (`216 B`, `/account/chat/send`), `AccountSendTranslateMessageRequest` (`320 B`, `/account/translate`), and support ticket queries (`AccountGetCustomerSupportTicketRequest`, `AccountHasCustomerSupportRepliedRequest`).

---

## 3. Social Roster, Inbox, Friends & Gifts

* **`AccountFriend` (`account_friend.h`, `736 B`):** Represents one friend in `AccountFriendBarn` (`56,264 B`), storing UUID, nickname, favorite/shepherd/beginner/warp flags, wax/heart exchange state, relationship ability progress, and an `84 B` `FriendOutfitState` snapshot at `+0x26C` (`620`).
* **`AccountInbox` (`account_inbox.h`, `10,896 B`) & `UiInboxMenu` (`ui_inbox_menu.h`, `1,064 B`):**
  * Synchronizes `AccountInboxMessage` notifications from `/service/message/api/v2/get_all` and v1 `/get_messages`, `/mark_received`, `/mark_seen`, and `/redeem`, using `MessageTypeDef` (`64 B`, mapped from `Data/Resources/MessageTypes.json`).
  * Supports polymorphic `AccountInboxAttachment` (`16 B`) payloads selected by `AttachmentType`: `AccountInboxAttachmentUnlock` (`48 B`), `AccountInboxAttachmentCurrency` (`24 B`), `AccountInboxAttachmentLink` (`80 B`), and `AccountInboxAttachmentConsumable` (`56 B`).
  * `UiInboxMenu` renders the inbox panel (`InboxMenuState`) using ABI-matched TGUI style descriptors from `ui_inbox_menu_styles.h` (`StyleDimension` `8 B`, `StyleUnit`, `StyleSize`, `StyleEdges`, `StyleCrossAlignment`, `StyleJustification`, `StylePositionType`, `InboxElementStyle`) without pulling in System 11 yet.
* **`AccountGiftMessageResource` (`account_gift_message.h`, `99,016 B`):** Manages `192 B` `AccountGiftMessage` friend heart/candle notes and `96 B` `AccountSocialFeedGiftData` attachments using `AccountMessageType` (`AccountGiftMessageRequest`).
* **`AccountLinkBarn` & `UiAccountLinkMenu` (`account_link.h`, `1,216 B`; `ui_account_link_menu.h`, `24 B`):**
  * Links/unlinks third-party identities (`SystemAccountType`: Apple, Google, Nintendo, PlayStation, Steam, Twitch, Facebook, etc.) using `SystemAccountClientInfo` (`2,584 B` signed credential payload), `AccountLinkEntry` (`144 B`), and `/account/{link,unlink,link_info}_external` requests (`2,912 B`).
  * Imports and invites platform friends via `ExternalAccountFriends` (`19,360 B`, `160 B` `ExternalAccountFriend`, `/account/get_external_friends`) and `Account{Update,Invite,Accept,Confirm}ExternalFriend*` requests/events.
  * `UiAccountLinkMenu` drives `MenuState` panels and `264 B` `DialogResult` outcomes.

---

## 4. `AvatarAccount` & Cooperative `AncestorEngine`

* **`AvatarAccount` (`avatar_account.h`, `19,864 B` / `0x4D98`):** The live runtime bridge between persistent account caches and an active in-world `Avatar`. Tracks live currency balances and pending reservations (`ReserveCurrencyImmediate`, `StoreCurrencyUntilUpdated`), candle forge progress (`GetForgeCost`, `GetForgePercent`), wing-buff counts and cape level calculation (`GetWingBuffCount`, `GetLevelAtWingBuffCount`), `16 B` `AccountPickup` entries, `896 B` `AccountPickupEmitter` trackers, AFK timers, tutorial progress, and handhold/buddy state.
* **`AncestorEngine` (`944 B`) & `AncestorEngineBarn` (`8,224 B`, `ancestor_engine.h`):** Cooperative multi-player socket/charging mechanisms (e.g., Vault / Temple elders and collaborative gates). Tracks socket transforms, `AncestorEngineState`, `AncestorEngineHoldMode`, and cooperative verification via `LevelCheckParams` (`48 B`) / `LevelCheckResult` (`20 B`).

---

## 5. Commerce, Generic Shops & Celebration FX

* **`Commerce` (`commerce.h`, `185,176 B`, `Module`) & `AccountIAPList` (`185,880 B`, `AccountResource`):**
  * Coordinates storefront product loading (`CommerceLoadProductsRequest`, `202,928 B` -> `CommerceProductInfo` `1,328 B` merged into `CommerceItem` `1,436 B` and `AccountIAPItem` `1,032 B`), order submission (`CommerceSubmitOrderRequest`, `32,984 B`), receipt verification (`CommerceVerifyReceiptRequest`, `32,992 B`, `CommerceVerifyMode`), fulfillment (`CommerceFulfillReceiptItemRequest`, `344 B`), friend gift passes (`CommerceGifteeUpdateRequest`, `184 B`), external store polling/acks (`CommerceExternalUpdateRequest` `136 B`, `CommerceExternalAckRequest` `232 B`), and modal error flows (`CommerceState`, `CommerceDialogState`).
* **`GenericShopBarn` (`account_generic_shop.h`, `9,472 B`) & `AccountGenericShopItemDef` (`213,384 B`):** Drives rotating non-IAP in-game shops (`GenericShopItemDef` `416 B`, `GenericShopItemType`, `GenericShopPurchaseStatus`, `16 B` cycle limits in `GenericShopItemTrackingInfo`, `GenericShopNpcHint` `160 B`, and `AccountGenericShopItemPurchase` `160 B` / `AccountGenericShopItemTracker` `1,168 B`).
* **`PurchaseFx` (`3,920 B`) & `PlayPurchaseFX` (`48 B`, `purchase_fx.h`):** Plays celebratory purchase feedback combining `PurchaseFxItem3D` (`64 B` world orbs/candles), `PurchaseFxItem2D` (`160 B` HUD icons driven through `PurchaseFx2DState`), audio presets (`PurchaseFxType`, `PurchaseFxItemType`, `PurchaseFxModelCategory`), `16 B` `PurchaseFxNextEventRef` chaining, and `96 B` `PurchaseFxRpc` replication to nearby players.

---

## 6. Cloud UGC: Shared Spaces, Recordings & Social Feeds

* **Shared Spaces & Apartments (`account_shared_space.h`):**
  * `AccountSharedSpace` manages cloud-saved Shared Spaces and Aviary Apartments with `WelcomeLevel` access control.
  * Props are packed into `128 B` `SharedSpaceProp` entries inside `8,320 B` `SharedSpaceData` blobs and synced via `AccountSharedSpaceGetRequest` (`216 B`) / `AccountSharedSpaceSetRequest` (`8,432 B`), `AccountAparmentUpdateStatusRequest` (`128 B`, preserving TGC's original spelling), `AccountApartmentLeaveRequest` (`104 B`), `AccountFriendsInApartmentRequest` (`104 B`), and their matching `*Event` wrappers.
* **Shared Memory Recordings (`account_recording.h`):**
  * Transfers chunked avatar performance recordings (`AccountRecording` `200 B`, `AccountRecordingSeekEntry` `8 B` byte-range seek table) across CDN and cloud endpoints using `AccountRecordingGetRequest` (`224 B`, `v1/get` & `v2/get`), `AccountRecordingSetRequest` (`312 B`, `v1/create` & `v2/create`), `AccountChunkGetRequest` (`184 B` HTTP range-GET), and `AccountChunkSetRequest` (`312 B`, `/service/recording/api/v2/update`). Decoupled from `sky_gameplay` via `AccountRecordingService` and `IAccountRecordingHandler`.
* **Social Feeds (`account_social_feed.h`):**
  * `AccountSocialFeedBarn` creates, edits, hides, likes, and queries candle/boat/shrine notes (`SocialFeedData` `288 B`, `SocialFeedExtraData` `40 B` 3D placement, `SocialFeedReactions` `16 B`) through `AccountSocialFeedRequest`.

---

## 7. Telemetry (`Analytics`, `StarWatch`), Moderation, Testing & A/B Cohorts

* **`Analytics` (`analytics.h`, `752 B`):** Central telemetry dispatcher tracking FPS/CPU frame metrics, cooldown-batched light-charge events (`16` `AnalyticsCharger` slots of `32 B`), checkpoint progression (`AnalyticsCheckpointId`, 67 milestones), button/view impressions (`AnalyticsButton`, `AnalyticsView`), persistent `AnalyticsUserProperty` / `AnalyticsFixedParam` keys, debug-trace throttling, and scriptable `SendAnalyticsEvent` (`344 B`) nodes, decoupled via `AnalyticsRuntimeHooks`.
* **`StarWatch` (`95,408 B`) & `StarWatchBarn` (`320 B`, `star_watch.h`):** Connects over `MqttClient` (`sky_net`) to `https://stream.starwatch.ai:443`, serializing `1,408 B` `AnalyticsParams` blocks (10 x 140B key-value slots) with `DeviceInfo::GetDeviceIdentifier()` and queuing them in a ring buffer for asynchronous telemetry streaming.
* **`SystemAnalytics` (`8 B`) & `SystemAnalytics_android` (`32 B`, `system_analytics.h`):** Bridges telemetry events and Crashlytics breadcrumbs to native mobile SDKs via `SystemAnalyticsAndroidBridge` and `JniRefType`-tracked JNI references.
* **`AccountInfraction` (`account_infractions.h`, `4,488 B`):** Tracks local `AccountAccessStatus` (`24 B`, 15 `AccountAccessType` flags, 6 `AccountInfractionReason` codes) and `AccountInfractionInfo` (`32 B`), plus a **32-slot cache** of `112 B` `RemotePlayerInfraction` records queried in 8-UUID batches (`AccountBatchAccessStatusRequest` `240 B`, debounced over a 2-second window by `200 B` `BatchAccessStatusRequestEvent`).
* **`SoftBanBarn` (`soft_ban.h`, `1,560 B`):** Real-time session anti-abuse tracker storing `48 B` `SoftBanEntry` accumulators. When abusive remote interactions (`SoftBanReason`: Follow, Carry, etc.) exceed score `15.0` inside a `30.0s` sliding window, it triggers an `"infraction"` telemetry report and disconnects offending peers.
* **`ABTestingBarn` (`ab_testing.h`, `24 B`) & `IfInABTestingGroup` (`112 B`):** Assigns deterministic `ABTestingGroup` cohorts from user UUIDs using FNV-1a + MWC hashing and gates level `Clump` activation by `ABTestingGroupType`.
* **`Survey` (`survey.h`, `152 B`):** Event-driven in-game questionnaire trigger (`SurveyQuestionnaireEntry`, `SurveyEnvironmentHooks`) with FNV-1a viewed-history tracking and probabilistic roll gating.
* **Admin & Script Test Events (`account_test_events.h`):** Provides System 8's ODR-guarded `Event` (`48 B`) base along with `AccountAddCurrency` (`112 B`), `AddCurrencyEvent` (`48 B`), `AddFriendsEvent` (`56 B`), `DoAccountRequest` (`48 B`), `OnAccountCurrency` (`88 B` with `OnFloatOperator`), `OnLevelUp` (`64 B`), and `OnNetEaseSubmissionMode` (`64 B`).
