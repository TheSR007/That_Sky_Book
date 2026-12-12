# System 5 & ENet: Networking, Protocols & RPCs

System 5 spans `sky_net` (**37 headers** in `include/net/` and **35 implementation files** in `src/net/`) and `sky_enet` (**9 headers** in `include/enet/` and **9 implementation files** in `src/enet/`), totaling **90 files** (**46 headers** and **44 implementation files**). Together they handle real-time multiplayer state synchronization over reliable/unreliable UDP, seamless inter-server room migrations, level authority elections, HTTPS REST APIs, CDN live-content delta sync, WebSocket + MQTT 3.1.1 push messaging, asynchronous DNS, and developer remote tooling.

> **Mental Model:** `sky_enet` + `sky_net` form a **dual-connection transport and protocol fabric** organized around two distinct traffic lanes:
> 1. **Real-Time Room Lane (`sky_enet` -> `NetConnection` -> `NetSession` / `NetGameClient` -> `NetModule`):** A dual-slot (`m_connActive` / `m_connPending`) ENet 1.3.17 UDP pipeline that keeps the current game room alive while seamlessly migrating to the next server room, multiplexing `NetLevelClient` authority election, `SnapshotSyncSession` XOR+Zero-RLE deltas, pure-C critter state (`netState.c`), and `NetRpcClient` gameplay RPCs over Channel `0` (Reliable) and Channel `1` (Unreliable).
> 2. **Cloud & Tooling Lane (`HttpClient`, `WebSocket`, `MqttClient`, `ResourceSyncBarn`, `DevHost`, `DnsResolver`):** Non-blocking TCP/TLS/HTTP1.1, WebSocket, and MQTT 3.1.1 stacks that feed CDN asset updates, cloud backend requests (`sky_account`), and QA remote console commands without stalling the frame loop. Symbols live in global namespace `::` plus `Net::` (`tgc_net.h`, `URL.h`, `URLComponents.h`).

---

## Architecture Overview

```text
+-----------------------------------------------------------------------------+
|                      NetModule (433,288 bytes / 0x69C88)                    |
|  Matchmaking Hash (GetMatchHash) | NetVersion (12B) | NetFlagBarn (100B)    |
|  NetTimeService (NTP RTT/Offset) | NetVarBarn (2,128B, 128 vars)            |
|  NetPlayerBarn (155,592B) | NetLevelList (52,180B) | NetRpcClient           |
+-----------------------------------------------------------------------------+
         |                             |                           |
         v                             v                           v
+---------------------+   +-------------------------+   +---------------------+
| Level & Snapshot    |   | Session & UDP Transport |   | Backend & Streaming |
| NetLevelClient      |   | NetGameClient /         |   | HttpClient (2.51MB) |
| (4,144B Authority)  |   | NetSession (512B Dual)  |   | ResourceSyncBarn    |
| SnapshotSyncSession |   | NetConnection (4,264B)  |   | WebSocket (8,224B)  |
| netState.c (Critter)|   | sky_enet (ENet 1.3.17)  |   | MqttClient (114KB)  |
+---------------------+   +-------------------------+   +---------------------+
                                       |                           |
                                       v                           v
                          +-------------------------+   +---------------------+
                          | NetAddress (20B IPv4/6) |   | SecureMessageSocket |
                          | Net::Uri / URL /        |   | SecureSocket (TLS)  |
                          | URLComponents           |   | TcpMessageSocket    |
                          | DnsResolver (8,120B)    |   | Socket (104B)       |
                          +-------------------------+   +---------------------+
```

---

## 1. Sockets, TLS, DNS & URI Utilities

- **`NetAddress` & `NetFamily` (`net_address.h`)**: Compact 20-byte endpoint holding a 16-byte IPv6/IPv4-mapped IP (`m_ip`, IPv4 sits in `words[3]` at `+0x0C`), 2-byte host-order `m_port`, and 2-byte `m_family`.
- **`Socket` (`socket.h`, `104` bytes)**: Non-blocking/blocking Berkeley socket wrapper supporting `SocketType`, `ProcessingMode`, `SocketOption`, and `SocketLogLevel`.
- **`SecureSocket` (`secure_socket.h`, `4,136` bytes)**: OpenSSL TLS stream wrapper (`SKY_HAS_OPENSSL=1`) owning a `264`-byte `SslData` handle and staging buffers.
- **`TcpMessageSocket` (`tcp_message_socket.h`) & `SecureMessageSocket` (`secure_message_socket.h`, `4,272` bytes)**: Prefix every TCP/TLS payload with a 4-byte frame header (`16`-bit length + `16`-bit message ID) so stream reads emit discrete messages.
- **`DnsResolver` (`dns_resolver.h`, `DnsResolver.c` / `DnsResolver.cpp`, `8,120` bytes, `Module`)**: Asynchronous DNS worker thread maintaining static overrides (`DnsOverrideEntry`, 420B), a 4-slot pending ring buffer, an 8-entry 60-second cache (`DnsCacheEntry`, 576B), and `DnsResponse` (164B, up to 8 `NetAddress` results).
- **`Net::` Namespace (`tgc_net.h`, `URL.h`, `URLComponents.h`)**:
  - `Net::Uri` (`398` bytes: `scheme[8]`, `host[128]`, `port[6]`, `path[256]`), `Net::Error`, `Net::Interface`, and IPv4/host-byte-order helpers.
  - `Net::URL` and `Net::URLComponents` (`URLQueryItem`, `PercentEncode`, `PercentDecode`, `UriComponentKind`) provide full RFC 3986 URL parsing/resolution without leaking `<winsock2.h>` into public headers.

---

## 2. ENet 1.3.17 Transport (`sky_enet`) & `NetConnection`

### 2.1 `sky_enet` (`include/enet/`, `src/enet/`)

Clean-room C implementation of **ENet 1.3.17** (`0x10311`, `host.c`, `peer.c`, `packet.c`, `protocol.c`, `compress.c`, `list.c`, `callbacks.c`, `win32.c`, `unix.c`), extended with dual-stack IPv4/IPv6 `ENetAddress` support, built-in `enet_crc32` packet integrity checksums, and 472-byte `ENetPeer` records.

### 2.2 `NetConnection` (`net_connection.h`) & `NetFlags` (`net_flags.h`)

- **`NetConnection` (`4,264` bytes / `0x10A8`)**: Wraps ENet host/peer connections, ping heartbeats (`kTgcPeerPingIntervalMs = 2500` ms), retry caps (`kTgcPeerTimeoutLimit = 32`), and an 18-second disconnect timeout (`kTgcPeerTimeoutMinimumMs = 18000`).
- **Two-Channel Framing**:
  - `GetChannelForFlags` routes packets onto **Channel `0` (Reliable)** or **Channel `1` (Unreliable)** (`((flags & 1) | additionalFlag) ^ 1`, matching `NetDeliveryMode` and `NetPacketFlag`).
  - Outgoing client packets carry a **6-byte `ClientToServerHeader`** (`connectionState` / 32-bit FNV-1a UUID hash + `msgType` `NetMsg` + sequence byte).
  - Incoming server packets carry a **4-byte `ServerToClientHeader`** (`msgType` + `reserved` + `u16 length`).
  - Supports 35 `DisconnectType` reason codes (`0..34`: `Unintentional`, `Leaving`, `Moving`, `NetVersionMismatch`, `FlagMismatch`, `BadMove`, `ClientMoveTimeout`, etc.).

---

## 3. Session Migration, Level Authority & Matchmaking

### 3.1 Dual-Connection `NetGameClient` / `NetSession` (`net_game_client.h`, `net_session.h`)

Both `NetGameClient` and `NetSession` model TGC's `512`-byte (`0x200`) session controller:
- Holds **two concurrent `NetConnection` pointers** (`m_connActive` and `m_connPending`) so a client migrating to a new server room keeps its current room alive until the new room handshake succeeds.
- Drives the 7-state **`MoveState` FSM** (`None`, `Queued`, `Connecting`, `Connected`, `Finished`, `Retry`, `Failed`) using a `168`-byte `Move` descriptor (`m_targetAddr`, up to 7 party peer UUIDs `m_others`, timestamp, key) and `MoveGameMsg` / `MoveResultMsg` / `CancelMoveMsg` (`net_game_types.h`).

### 3.2 `NetLevelClient` & Authority Election (`net_level_client.h`, `net_level_merge_state.h`)

- **`NetLevelClient` (`4,144` bytes / `0x1030`)**: Synchronizes `NetLevelData` (`4,112` bytes: version, channel, level hash, 1-byte `NetLevelMergeState`, and 4,096B serialized `LevelState` payload) via `NetLevelDataMsg` (`4,124` bytes).
- **Level Authority Election**: Elects one client in the room as authoritative for shared level puzzles/creatures via `NetLevelElectionNominee` (`6`B), `NetLevelDataHeartbeatMsg` (`8`B), and `NetLevelDataRevokeMsg` (`4`B).
- **`NetLevelMergeState` (`1` byte, `LevelMergeState` / `NetLevelMergeType`)**: Controls server room merging (`Default/Merged = 0`, or split inhibition codes `OffUnspecified = 31`, `OffCandleSpaceConstellation = 32`, `OffNoSplit = 33`, `OffTutorial = 34`).

### 3.3 `NetModule`, Versioning, Roster & Flags

- **`NetModule` (`net_module.h`, `433,288` bytes / `0x69C88`)**: Central networking coordinator binding:
  - **`NetTimeService` (`net_time_service.h`)**: 16-slot ping ring (`NetTimePingMsg` 2B, `NetTimePongMsg` 24B) computing clock offset and RTT via NTP equations `RTT = (T4 - T1) - (T3 - T2)` and `Offset = ((T2 - T1) + (T3 - T4)) / 2`.
  - **`NetPlayerBarn` (`net_player.h`, `155,592` bytes)**: In-room roster storing `19,440`-byte `NetPlayer` records (`PlayerId`, 4B).
  - **`NetLevelList` (`net_level_list.h`, `52,180` bytes)**: Directory of `768` `44`-byte `NetLevel` entries and `72`-byte `NetLevelGroup` matchmaking clusters.
  - **`NetVersion` (`net_version.h`, `12` bytes)**: Packs `levelHash`, `rpcHash`, `playerStateSz`, and server/client versions (`kServerVersion = 377`, `kClientVersion = 5019`, `ComputeMatchHashVersionBasis()` = `0x68BD8BDD` in 26.3) to reject incompatible clients (`NetVersionDisconnectReason`).
  - **`NetFlagBarn` (`net_flags.h`, `100` bytes)**: Manages `8` `8`-byte `NetFlag`s (`NetFlagUint` `72`B) and `16` `NetExclusiveFlag` locks (`None`, `Shared`, `Exclusive`) preventing conflicting simultaneous actions.
  - **`NetVarBarn` (`net_var.h`, `2,128` bytes)**: Replicates up to `128` typed `NetVarBase` (`16`B) variables (`NetVarEntry` 16B).
  - **`NetConfigParser` (`net_config.h`, `5,128` bytes)**: Caches up to `32` `160`-byte `NetConfigValue` entries into `NetConfig`.

---

## 4. Gameplay Messages, RPCs, Snapshots & Critter Sync

### 4.1 Multiplexed Messages & `NetRpcClient` (`net_update.h`, `net_game_types.h`, `net_rpc.h`)

Outer `NetMsg::Game` packets start with a 3-byte `GameMsgHeader` dispatching inner `NetGameMsg` opcodes (`NetUpdate.cpp`: `NetSendAllAffinity`, `HandleGameMsg`, `NetPlayerAffinityMsg` 17B, `NetPlayerMetricsMsg` 40B, `KickMsg` 256B).

Discrete gameplay actions travel as reflected RPCs over transport opcode `14` (`kNetRpc_TransportOpcode`), inner opcode `2` (`kNetRpc_InnerOpcode`):
- **`NetRpc` (`40` bytes)** and **`NetRpcEvent` (`72` bytes)**: Base classes for up to `kNetRpc_MaxTypes = 256` RPC types (`<= 2048`B per object).
- **`NetRpcClient`**: Registers RPC schemas by 32-bit FNV-1a type hash, serializes payloads into a `5,628`-byte `BinaryStream`, and validates incoming sender identities via `IsRpcSourceValid()` against `NetPlayerBarn` to block spoofed RPCs.

### 4.2 Differential Snapshots & Pure-C Critter Sync (`snapshot.h`, `net_state.h`, `netState.c`)

- **`SnapshotSyncSession` & `SnapshotSyncChannel` (`snapshot.h`)**: Pairs `SnapshotWriter` and `SnapshotReader` for dual `Avatar` + `LevelData` streams, framing `3`-byte `SnapshotPacketHeader` (`sequence`, `baseSequence`, 8-bit `DeltaHasher` checksum) envelopes (`SnapshotDeltaEnvelope`, `SnapshotDiffMetrics`).
- **`netState.c` (`net_state.h`)**: Pure-C bounds-checked critter replication packing `128`-byte `CritterNetState` (`CrabNetState`, up to `NET_CRITTER_MAX_COUNT = 160` critters, `13` animation weights) and `112`-byte `BuddyNetStateC` (`8` weights) using `NetStateDirtyFlags` (`POS`, `VEL`, `OFFSET`, `AI`, `TARGET`, `ANIM`, `OWNER`) and local-owner echo filtering (`critterIdx < numCritters`).

### 4.3 `NetProfiler` & `NetReachability`

- **`NetProfiler` (`net_profiler.h`, `74,352` bytes)**: Samples incoming/outgoing `PacketProfileEntry` (`24`B) rings, `NetProfileStats` (`48`B), `NetProfileEntry` (`96`B) serialization scopes, and RTT graphs.
- **`NetReachability` (`48`B) & `NetReachabilityHud` (`24`B) (`net_reachability.h`)**: Polls `SystemIO` every `3.0s` (with a `5.0s` grace window and `1500ms`/`3000ms` traffic stall timeouts) to present an `8.0s` disconnection banner.

---

## 5. HTTP, CDN Sync, WebSocket, MQTT & DevHost

- **`HttpClient` (`http_client.h`, `2,516,424` bytes / `0x2665C8`, `Module`) & `HttpParsing` (`http_parsing.h`)**:
  - Runs async HTTP/1.1 requests in `314,024`-byte `HttpClientRequest` ring slots (48 KB request / 256 KB response buffers, `HttpClientRequestArgs` 2,120B up to 32 headers, `HttpClientRequestInfo` 472B) using `HttpRequest` (`2,048`B) and streaming `HttpParser` (`2,888`B, chunked transfer, `Content-Length`, 204/304 handling, `HttpHeader` 528B).
- **`ResourceSyncBarn` (`resource_sync.h`, `320` bytes)**: Spawns `"ResourceSync Worker"` (`ResourceSyncWorkerContext` `23,344`B) to diff local vs CDN `ResourceManifest` (`80`B, `64`-byte `ResourceManifestEntry`, `SyncAction`) and download batches of up to 64 files via `.tmp` atomic renames, emitting `1,408`-byte `SyncTelemetryEvent`s.
- **`WebSocket` (`websocket.h`, `8,224` bytes) & `MqttClient` (`mqtt_client.h`, `114,720` bytes)**:
  - `WebSocket` implements RFC 6455 full-duplex framing (5,120B TX ring, 2,048B RX staging, client masking, ping/pong).
  - `MqttClient` implements **MQTT 3.1.1** over `MqttWebSocketProvider` (`32`B) with a `19,728`-byte `MqttSubscriptionManager` (16 `72`-byte `MqttSubscription` slots), 60s keepalive, and reconnect backoff (`10s`/`20s`) powering `StarWatch` push events.
- **`SkyNetClient` (`sky_net_client.h`, `1,632` bytes) & `DevHost` (`dev_host.h`, `2,232` bytes)**:
  - `SkyNetClient` coordinates `IdentifySkyNetService`, `PresenceService`, `CommandService` (remote Lua execution), `DevHostCommandService` (`8`B), and `MessageService`.
  - `DevHost` connects over TCP ports `3437` (`Listen`) / `3439` (`ConnectRemote`) to sync workstation assets, stream logs, and execute console commands.
- **Shared Account Types (`net_account_types.h`)**: Houses layout-verified wire structs shared with `sky_account`: `AccountProfile` (96B), `AccountSessionToken` (16B), `AccountKey` (32B), `AccountCurrency` (160B across 40 `CurrencyType` slots), `AccountCurrencyProgress` (32B), `AccountLevelState` (272B), `AccountLinkInfo` (144B), `AccountCollectible` (56B), `AccountWingBuff` (56B), `AccountWorldQuest` (56B), `AccountPickupEmitterEvent` (160B), `AccountUnlock` (8B), and `AccountStatusUnlock` (1B).
