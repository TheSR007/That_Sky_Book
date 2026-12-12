# System 1: Core Engine, Memory & Serialization

System 1 (`sky_core` — **62 headers** in `include/core/` and **42 implementation files** in `src/core/`, **104 files** total) is the foundation layer linked by every other library in the engine. Instead of relying on standard C++ heap allocations, RTTI, or generic streams inside hot gameplay loops, TGC built a deterministic, layout-exact runtime covering primitive types, custom arena/compacting/pool allocators, lock-free and intrusive containers, bit-level serialization, the virtual file system, resource streaming, job scheduling, telemetry logging, and core level-scripting primitives (`Event`, `MPVar`, `StateSwitch`, `Value`).

> **Mental Model:** Think of `sky_core` as the engine's **operating-system chassis and shared vocabulary**. Upper subsystems never touch raw `malloc`, `std::thread`, or platform file handles directly—instead, everything flows through 9 pre-budgeted `Heap` arenas (`ScratchHeap` / `CompactingHeap` / `PoolAllocator`), worker jobs in `JobBarn`, `Vfs` / `ResourceManager` packs, `BinaryStream` / `BitPacker` serializers, and the base `Object` / `Transform` / `Event` / `MPVar` contracts that every higher library builds upon. All core symbols live in the global namespace `::` (with OS synchronization in `OS::` and unclassified tweaks in `tweaks::*` inside `include/core/misc_tweaks.h`).

---

## Architecture Overview

```text
+-----------------------------------------------------------------------------+
|                     High-Level Core Contracts (Shared)                      |
|  Module | ObjectFactory | ObjectDb | Transform | EventBarn | MPVarBarn |    |
|  StateSwitchBarn | ValueBarn | MessageHandler | LuaBootstrap | TweaksCatalog|
+-----------------------------------------------------------------------------+
         |                        |                          |
         v                        v                          v
+--------------------+  +--------------------+  +-----------------------------+
| Assets & I/O       |  | Serialization      |  | Concurrency & Telemetry     |
| Vfs                |  | BitPacker (40B)    |  | JobBarn / JobChain          |
| ResourceManager    |  | BinaryStream (72B) |  | ThreadIdTable / TLS         |
| ResourcePack (TAR) |  | BinaryFile (184B)  |  | GlobalMessageBarn / LogBarn |
| ResourceManifest   |  | JsonReader/Writer  |  | OS::Lock / RwLock / Thread  |
| ResourceBundleBarn |  | Compression (LZ4)  |  | Assert / CallStack / Memory |
+--------------------+  +--------------------+  +-----------------------------+
         |                        |                          |
         v                        v                          v
+-----------------------------------------------------------------------------+
|                        Memory, Types & Containers                           |
|  types.h (Vec2..Matrix4, TgcString 32B, TgcUuid 16B) | Status (error.h)     |
|  Heap (80B) | CompactingHeap (88B) | ScratchHeap | Stack | PoolAllocator    |
|  ObjectPool | IndexAllocator | AtomicQueueB | IList | FreeList | RingBuffer |
+-----------------------------------------------------------------------------+
```

---

## 1. Foundational Types, Strings, Math & Error Handling

### 1.1 Primitive Aliases & Binary-Exact Value Types (`types.h`, `types.cpp`)

Everything in `Codebase/` builds on `include/core/types.h` in the global namespace `::`:

- **Scalar & Semantic ID Aliases**: Fixed-width integers (`u8`..`u64`, `i8`..`i64`, `s8`..`s64`), floats (`f32`, `f64`), pointer-sized ints (`usize`, `isize`, `byte`), and typed IDs (`EntityId`, `AccountId`, `LevelId`, `StarFragmentId`, `CollectibleId`, `QuestId`).
- **`TgcString` (`sizeof == 32`, `alignof == 8`)**: A Small-String-Optimized (SSO) string guaranteeing identical memory layouts across MSVC Debug and Release builds so reflected field offsets never drift. Up to 15 inline characters sit inside the 32-byte struct before spilling to heap storage.
- **`TgcVector<T>` & `TgcArray<T, N>` (`TgcArray.h`)**: Engine vector and fixed-capacity inline array wrappers.
- **SIMD & Unaligned POD Math**:
  - `Vec2` (8B), `Vec3` (12B), `Vec4` (16B, 16-byte aligned), `Quat` (16B, 16-byte aligned), `Matrix4` (64B, column-major, 16-byte aligned), and `Color` (16B RGBA, 16-byte aligned).
  - `Vec4Pod`, `QuatPod`, and `Matrix4Pod` (64B, 8-byte aligned): Unaligned POD equivalents used inside polymorphic classes (classes with a `vptr`) to stop MSVC from inserting 8 bytes of alignment padding after `__vptr` when a member requires 16-byte alignment.
- **`SkyGuid` / `TgcUuid` (`16` bytes, `alignof == 1`)**: 128-bit UUID used across player identity, social relationships, and state replication.
- **`UInt` & `UIntHash` (`UInt.h`)**: Pointer-sized unsigned integer (`usize`, 8 bytes on 64-bit) matching Swift/C++ reflection ABI hashing (`std::hash` compatible).
- **`endian.h`**: Byte-swap and host/network order conversion helpers (`ByteSwap16/32/64`, `HostToNetwork16/32/64`, `NetworkToHost16/32/64`).

### 1.2 Strings, Arrays, String Tables & Obfuscation

- **`String.h`**: Safe bounded string utilities (`CopyStr`, `AppendStr`, `FormatStr`, `StrLen`, `StrNLen`, `StrCmp`, `StrICmp`, `StrIEq`, `StartsWith`, `EndsWith`, `Contains`, `Trim`, `ToLower`, `ToUpper`) plus inline FNV-1a helpers (`HashString32`, `HashString64`).
- **`ArrayUtils.h`**: Fixed-array manipulation primitives operating on `(T* array, CountT* count)` pairs (`ArrayPushBack`, `ArrayInsertAt`, `ArrayRemoveAt`, `ArrayRemoveUnordered`, `ArrayRemoveIf`, `ArrayFindIndex`, `ArrayFindIf`, `ArrayContains`, `ArrayClear`).
- **`FixedString.h`**: Stack/struct-embeddable fixed-capacity character buffer (`FixedString<N>`).
- **`NameStringTable.h`**: Open-addressing hash table storing 12-byte `NameStringTableEntry` slots (`u32 hash`, `u32 reserved`, `i32 index`) keyed by FNV-1a 32-bit string hash (`0` marks an empty slot).
- **`Obfuscated<T>` & `ObfuscatedCompact<T>` (`ObfuscatedTypes.h`)**: Protects sensitive runtime fields (such as currency balances or relationship UUIDs) against memory scanners using address-keyed XOR obfuscation (`ComputeSelfKey`). Dev builds retain a shadow copy and `m_key` to trap accidental raw `memcpy` operations.

### 1.3 Status Codes, Assertions & Debugging (`error.h`, `assert.h`, `tgc_debug.h`)

- **`Status` (`error.h`, `error.cpp`)**: Standardized 32-bit error enum grouped by subsystem range:
  - `0`: `Success` (`IsOk(status)`)
  - `100..199` (Core / Serialization): `BufferOverflow`, `BufferUnderflow`, `InvalidData`, `OutOfBounds`, `NotImplemented`
  - `200..299` (Network): `NetworkDisconnected`, `PacketTooLarge`, `InvalidPacketHeader`, `UnknownRpcCommand`, `RpcExecutionFailed`
  - `300..399` (State Replication): `EntityNotFound`, `StateDesync`, `InvalidDeltaBitmask`
  - `400..499` (Crypto): `CryptoAuthFailed`, `InvalidKeySize`, `DecryptionFailed`
  - `StatusToString(Status)` converts any code to a diagnostic string.
- **`assert.h` & `tgc_debug.h` / `tgc_debug.cpp`**: Provides `SKY_ASSERT` macros routing through pluggable `AssertHandler` callbacks (`AssertImpl`, `AssertMsgImpl`, `VAssertMsgImpl`, `DefaultAssertHandler`) plus `OS`-level debugging helpers (`IsDebuggerRunning`, `WaitForDebugger`, `PauseDebugger`, `Notify`, `GetCallStack`, `TraceCallStack` producing `CallStack` and `TracedCallStack`).

---

## 2. Memory Management & Allocators

Sky avoids unbudgeted `malloc`/`new` calls during gameplay. At startup (`Game::Initialize`), the engine carves memory into **9 bounded heaps** (System, Module, Scratch, Level, Render, Resource, Streaming, Sound, ENet) and routes every allocation through explicit allocators:

| Allocator | Header / Source | Size | Purpose & Mechanics |
| :--- | :--- | :--- | :--- |
| **`Heap` / `StaticHeap<N>` / `SystemHeap`** | `heap.h`, `Heap.cpp` | 80B (`0x50`) | Primary 16-byte-aligned arena (`MspaceHeader`, `ChunkHeader`). Up to 63 active non-static heaps are registered globally. Every block carries a 24-byte `HeapTag` (`"HPTG"` magic `0x47545048`, interned via `s_HeapMakeTag()` which strips `"tag_"`). OOM fires `SetHeapAssertHandler` before falling back to `MallocFallbackAlloc`. |
| **`CompactingHeap`** | `compacting_heap.h`, `CompactingHeap.cpp` | 88B | Handle-based relocatable heap for fragmented geometry buffers (`CollisionGeoBarn`). Callers hold indirection handles (`u8**`) instead of raw pointers. Sorted 16-byte `Node` headers sit at the front of the buffer while payload blocks grow after `m_head`. `CompactInternal()` slides live blocks down with `memmove` (bounded by `maxBytes`/`maxGap`) and rewrites `*handle` in place. |
| **`ScratchHeap` & `ScratchArray`** | `ScratchHeap.h`, `ScratchHeap.cpp` | 24B TLS slot | Per-thread LIFO stack allocator stored in `ThreadLocalData` (`ThreadScratchHeapData`: `base`, `top`, `end`). Each allocation pushes an 8-byte previous-top header; `Free()` must happen in LIFO order. Oversized requests fall back to 16-byte `PlatformAlignedAlloc`. |
| **`Stack` & `StackScope`** | `Stack.h` | - | Fixed-capacity linear bump allocator over a caller buffer with 4-byte alignment and zero per-allocation overhead. Used heavily by `ParseJson` to allocate AST nodes, rolled back cleanly by RAII `StackScope`. |
| **`StackItemAllocator<T, N>`** | `StackItemAllocator.h` | - | Fixed inline stack buffer allocator for short-lived STL/container items. |
| **`Pool` & `PoolAllocator` / `StlPoolAllocator`** | `TGCOS.h`, `stl_allocator.h`, `StlAllocator.cpp` | - | Fixed-size block `Pool` with intrusive freelist and occupancy bitmap. `PoolAllocator` manages 14 segregated `Pool` buckets spanning `[8..32768]` bytes (`<= 1024` resolves in O(1) via `m_sizeToPool` LUT; exhausted buckets spill upward before heap fallback). `StlPoolAllocator<T>` bridges STL containers to `GetGlobalPoolAllocator()`. |
| **`ObjectPool<T, Capacity>`** | `ObjectPool.h` | Templated | Preallocated contiguous slot pool with bitmap/freelist tracking, backing `MPVarBarn`, `StateSwitchBarn`, and gameplay barns. |
| **`IndexAllocator`** | `IndexAllocator.h` | Templated | Compact dense ID/slot allocator with free-index recycling (Dev Build utility). |

### 2.1 Core Containers

- **`IList` / `IListNode` (`intrusive_list.h`, `IntrusiveList.cpp`)**: Circular sentinel-headed doubly-linked intrusive list (`16` bytes each). Empty lists point `sentinel.prev` and `sentinel.next` to `&sentinel`.
- **`FreeListMixin` & `FreeListIntrusive` (`FreeListMixin.h`, `FreeListIntrusive.h`)**: Embedded intrusive free-list mixins for pooled objects (`m_IsFree`, `FreeSentinel`).
- **`RingBuffer<T, N>` (`RingBuffer.h`)**: Fixed-capacity circular FIFO queue (`Push`, `Pop`, `TryPop`, `Front`, `Back`, `IsEmpty`).
- **`AtomicQueue` / `AtomicQueue2` / `AtomicQueueB` / `AtomicQueueB2` (`LockFreeQueue.h`)**: Multi-producer multi-consumer lock-free ring queues using cache-line index shuffling (`LockFreeRemapIndex`) and `LockFreeSpinPause`. `AtomicQueueB` backs `JobBarn`'s worker submission queues.

---

## 3. Serialization, Compression, JSON & UUIDs

### 3.1 Bit-Level & File Serialization

```text
+---------------+      writes/reads      +------------------+    packs LSB->MSB    +------------+
| Game Structs  | ---------------------> | BinaryStream     | -------------------> | BitPacker  |
| (Vec3, Uuid)  |   range & pivot comp.  | (72 bytes)       |   byte-aligns blobs  | (40 bytes) |
+---------------+                        +------------------+                      +------------+
                                                  ^
                                                  | inherits & adds 100B FourCC TOC
                                         +------------------+
                                         | BinaryFile       |
                                         | (184 bytes)      |
                                         +------------------+
```

- **`BitPacker` (`bit_packer.h`, `bit_packer.cpp`, `sizeof == 40`)**: Packs and unpacks 1..32-bit integers in **little-endian LSB-first bit order**, spilling high bits across byte boundaries. Writing or reading byte-aligned blobs automatically advances past any partially occupied byte.
- **`BinaryStream` (`binary_stream.h`, `binary_stream.cpp`, `sizeof == 72`, `alignof == 8`)**: Bidirectional (`Mode::Read` / `Mode::Write`) serializer wrapping `BitPacker` and a `Context` (`u64 version`, `u64 flags`). Provides raw primitive operators (`operator&`), `TgcUuid` serialization, `SerializeCompressed` (computing exact bit width via `m_BitsRequired(min, max)`), and `SerializeCompressedWithPivot` (quantizing `f32`, `f64`, `Vec3`, and `Vec4` relative to a pivot and range).
- **`BinaryFile` (`binary_file.h`, `binary_file.cpp`, `sizeof == 184`)**: Extends `BinaryStream` with a 100-byte (`0x64`) serialized `TOC` supporting up to 8 FourCC-tagged `SectionHeader` entries (`StartSection`, `SerializeTOC`, `Finish`). On close in write mode, `Finish()` seeks back and patches final section offsets and byte lengths into the TOC.
- **LZ4 Block Compression (`compression.h`, `compression.cpp`)**: Clean-room LZ4 block compressor and safe decompressor (`Compress`, `Decompress`, `CompressBuffer`, `DecompressBuffer`, `CompressBound`) supporting standard (`CompressionType = 0`) and high-compression (`CompressionType = 1`, `LZ4_compressHC`) paths (`kHashLog = 14`, `kMinMatch = 4`, `kMaxDistance = 65535`).

### 3.2 JSON, Reflection Serialization & Delta Encoding

- **`JsonReader`, `JsonValue`, `JsonWriter` (`json.h`, `json.cpp`)**: Recursive-descent JSON DOM parser (`JsonValue` supporting string, int64, uint32, bool, array, object) paired with a fast streaming `JsonWriter` featuring a 16-level nesting stack (`BarnType::None/Array/Object/Field`) and automatic comma/field sequencing.
- **`JsonSerializer` (`json_serializer.h`, `json_serializer.cpp`)**: Bidirectional (`JsonSerializerDir::Write = 0`, `Read = 1`) adapter unifying `JsonWriter` and `JsonReader` across primitives, UUIDs, vectors, nested objects, and arrays.
- **`ObjectJson` (`object_json.h`, `object_json.cpp`)**: Reflection-driven `EncodeJson` / `EncodeObject` / `DecodeJson` / `ReadObject` / `ReadPod` pipeline converting reflected `MetaClass` object graphs to/from JSON.
- **`JsonDeltaData` (`JsonDeltaData.h`)**: Compact 8-byte descriptor (`TgcVector<JsonDeltaField>* m_fields`, where each `JsonDeltaField` is 96 bytes storing field name, `JsonDeltaFieldType` `0..7`, and byte offset) enabling `[bitmask, field0, field1, ...]` delta JSON arrays that transmit only modified fields.

### 3.3 UUIDs & Core Hashing

- **`TGCUuid` (`TGCUuid.h`, `TGCUuid.cpp`)**: Implements UUIDv4 generation (`GenerateTgcUuidV4`, `GenerateRandomUuid`), canonical string formatting/parsing (`uuid_to_string`, `uuid_from_string`, `FormatTgcUuid`, `ParseTgcUuid`), standard and URL-safe Base64 conversion (`TgcUuidToBase64`, `TgcUuidFromBase64`), `JsonSerializer` / `JsonWriter` integration, and runtime type-tagged checked copies (`CopyTgcUuidChecked`).
- **`VariableHasher` (`variable_hash.h`, `variable_hash.cpp`)**: Computes Jenkins One-At-A-Time 32-bit state hashes over memory and reflected object graphs, using `VariableHashContext` (max recursion depth `kMaxObjectDepth = 32`) to prevent infinite loops on cyclic object references.
- **`ResourceHasher` (`resource_hash.h`, `resource_hash.cpp`)**: Computes 32-bit FNV-1a file hashes and compares them against 16-byte `ResourceHashEntry` baselines (`filename`, `savedSize`, `expectedHash`) during `ResourceIntegrityCheck`.

---

## 4. Virtual File System & Resource Streaming Pipeline

```text
  Data/Packs/*.pack -----> ResourcePack (73,736B, max 3,072 TAR entries)
                                 |
  resource.manifest -----> ResourceManifest (TGCManifest\r\n + CRC32)
                                 |
  Bundle Downloads  -----> ResourceBundleBarn (31,064B, 840B ResourceBundle entries)
                                 |
                                 v
  Vfs (Bundle / DirectFilePath) ---> ResourceManager (42,848B) ---> Resource (120B)
                                                                       |-- ResourceObserver (32B intrusive)
```

- **`Vfs` (`vfs.h`, `vfs.cpp`)**: Abstracts file I/O across two modes: `Vfs::Type::Bundle` (resolved against mounted packs/bundles) and `Vfs::Type::DirectFilePath` (direct filesystem path). Supports partial offset reads (`ReadFileSegment`), `.tmp`-staged atomic writes (`WriteFile`), `DeleteFileA`, `FileSize`/`FileDate`, and cumulative `GetBytesRead()` / `GetBytesWritten()` counters.
- **`ResourcePack` (`resource_pack.h`, `resource_pack.cpp`, `sizeof == 73736`)**: Mounts POSIX TAR `.pack` files directly in memory, indexing up to `kMaxPackEntries = 3072` 24-byte `ResourcePackEntry` headers (`header`, `size`, `mtime`, `data`).
- **`ResourceManifest` (`resource_manifest.h`, `resource_manifest.cpp`)**: Parses `"TGCManifest\r\n"` binary asset manifests (`ResourceManifestHeader` + IEEE 802.3 CRC32 verification with polynomial `0xEDB88320`), indexing asset entries, bundle IDs, offsets, and hash lookup tables.
- **`ResourceBundleBarn` & `ResourceBundle` (`resource_bundles.h`, `resource_bundles.cpp`)**: A `31,064`-byte subsystem managing downloadable asset bundles (`840`-byte `ResourceBundle` records), `ResourceBundleStatus` transitions, level-to-bundle dependencies, and bundle emulation toggles (`SetBundleEmulation`).
- **`Resource` & `ResourceManager` (`resource.h`, `resource.cpp`)**:
  - `Resource` (`120` bytes) tracks load reference counts (`IncLoadCount` / `DecLoadCount`), `forceNoAsync` overrides, and an intrusive doubly-linked list of `ResourceObserverBase` (`32` bytes) nodes so callers are notified on reload/unload without dangling pointers.
  - `ResourceManager` (`42,848` bytes) orchestrates sync/async load queues, executes `Data/Resources/Boot.lua`, `Persistent.lua`, `StreamableDefs.lua`, and per-level `Data/Levels/<Level>/Resources.lua` manifests, and supports `HotLoad()` / `HotUnload()`.

---

## 5. Concurrency, Threading, Messaging & OS Abstraction

- **`OS` Namespace (`TGCOS.h`, `tgc_os.h`, `tgc_os.cpp`)**:
  - Synchronization primitives: reentrant `OS::Lock` (recursive mutex / Windows `CRITICAL_SECTION`), `OS::RwLock`, `OS::ConditionVariable`, and RAII guards (`ScopedLock`, `ScopedReadLock`, `ScopedWriteLock`).
  - `OS::Thread` (`m_ForkInternal`, `SetAffinity`, `Join`, `SetCurrentThreadName`), high-resolution clocks (`GetMicroseconds`, `GetMilliseconds`, `SleepMs`, `SleepUs`, `FormatHttpTime`), aligned memory helpers (`AlignedAlloc`, `AlignedFree`, `AlignedSize`), `OS::GetMemoryInfo` (40B `MemoryInfo` via Win32 `GetProcessMemoryInfo` + `GlobalMemoryStatusEx`), and `OS::GetPerformanceRanking` (`PerformanceRanking` tiering for graphics quality presets).
- **`ThreadIdTable` & `ThreadLocalData` (`thread_local_data.h`, `thread_local_data.cpp`)**: Assigns each active OS thread a dense `0..63` integer ID (`kMaxThreads = 64`) stored in 16-byte `ThreadIdEntry` slots so per-thread scratch heaps and telemetry buffers avoid hash lookups or locks.
- **`JobBarn`, `Job`, `JobChain` & `JobInterface` (`job.h`, `job.cpp`)**:
  - `JobBarn` (`134,912` bytes, 64-byte aligned) spawns `[1, 32]` worker threads backed by a lock-free `AtomicQueueB` and a fixed pool of `kMaxJobs = 1024` 64-byte job slots.
  - Supports `AddJob`, `Kick`, `Sync`, `TrySync`, `WaitFor` (with caller work-helping so waiting threads execute pending jobs instead of spinning), batch `JobChain` dependency lists, `Crunch()`, and `JobInterface` runtime callbacks (`SetManagedCallback`, `SetThreadChangeCallback`). Falls back to synchronous execution if called before initialization.
- **Telemetry Buffering & RTTI Messaging (`MessageHandler.h`, `GlobalMessageBuffer.cpp`, `log.h`, `log.cpp`)**:
  - **Low-Contention Telemetry**: Each of the 64 registered threads writes 8-byte-header `MessageHeader` records (`MessageType` `0..7`: `Log`, `NetGraph`, `ThreadHeader`, `StatsdMetric`, `StatsdEvent`) into a 1 KiB `ThreadMessageBuffer` and flushes batches (prefixed with a 16B `ThreadHeader`) into a 512 KiB (`0x80000`) ping-pong global buffer driven by `GlobalMessageBarn` (`12` bytes). During crash exception handling, locking is bypassed (`SetHandlingException(true)`) so crash logs still flush.
  - **`LogBarn` (`12` bytes)**: Computes an active log bitmask (`Warn`, `Info`, `Debug`, `Dev`) and calls `FlushLogs(mask)` into registered `LogSink`s (`DefaultConsoleSink`).
  - **Typed Object Message Dispatch**: `MessageHandler<T>` / `MessageHandlerBase` and `MessageTypeInfo` maintain per-class handler maps (`AddHandler`), enabling `SendMessageToHandler(Object* receiver, const Object* msg)` to walk message inheritance chains and invoke matching member callbacks.

---

## 6. Object Graph, Scene Transforms & Level Scripting Primitives

### 6.1 Modules, Objects, Spatial DB & Scene Graph

- **`Module` (`module.h`)**: 12-byte non-polymorphic base descriptor (`m_classId`, `m_flags`, `m_moduleId`) inherited by engine subsystems and barns.
- **`Object` & `ObjectFactory` (`object_factory.h`, `object_factory.cpp`)**: `Object` is the root reflected entity base (`4`-byte MetaClass handle in native reflection); `ObjectFactory` (`88` bytes) maps class names to factory constructors for binary/JSON level loading and attaches created instances to a target container (`SetBarnContainer`).
- **`ObjectDb` & `WorldObject` (`object_db.h`, `object_db.cpp`)**: `ObjectDb` (`655,456` bytes, 16-byte aligned) tracks active `WorldObject*` spatial entities under `OS::RwLock` and performs predicate-filtered, distance-sorted radius queries (`QueryNearby`, returning up to `kMaxNearbyResults = 256` `QueryResult` entries).
- **`ObjectManip` (`object_manip.h`, `object_manip.cpp`, `ObjectManip.c`)**: C++ and pure-C utilities for querying/toggling `Object` enabled state (`GetObjectEnabled`, `SetObjectEnabled`, `SetObjectResumeEnabled`), extracting transforms/scales/OBBs (`GetObjectTransform`, `GetObjectObb`, `GetClumpWorldObbs`), and matrix math (`ObjectManip_Mat4Multiply`, `ObjectManip_CombineWorldObb`).
- **`Transform` (`transform.h`, `transform.cpp`, `sizeof == 240`, `alignof == 16`)**: Intrusive hierarchical 3D scene-graph node linking `m_parent`, `m_firstChild`, `m_prevSibling`, and `m_nextSibling`, caching local TRS + stretch vectors and lazily propagating dirty flags to compute `GetWorldMatrix()`.
- **`Units` (`units.h`, `units.cpp`)**: Converts points and direction vectors between `Units::World (0)`, `Pixels (1)`, `Inches (2)` (via DPI), and `Normalized (3)` screen coordinates (`ConvertScreenUnitsPoint`, `ConvertUnitsPoint`).
- **`GameplayTimer` (`gameplay_timer.h`, `gameplay_timer.cpp`)**: 4-byte timestamp (`kUninitializedTime = -1.0f`) measuring elapsed seconds against the 280-byte engine `GameTime` struct (`totalGameTime` at `+0x24`), safely clamping negative deltas on clock reset.

### 6.2 Events (`Event.h`, `Event.cpp`)

`Event` (`48` bytes, 8-byte aligned) is the base class for all level triggers, cutscene actions, and gameplay events:

- **Lifecycle & Persistence**: Each `Event` carries `m_metaClassId`, `autoStart`, `EventPersistence` (`None`, `Level`, `Game`, `LevelLate`), `EventStateFlag` (`+0x28`), `EventHighLevelFlag` (`+0x29`), and an intrusive reference count (`m_refCount`) managed by `EventRef<T>` / `EventRefBase` (`16` bytes).
- **`EventBarn` (`kMaxEvents = 2560` pooled `16`-byte `EventNode` slots)**: Allocates events (`CreateEvent`, `CreateLevelEvent`), assigns sequence IDs (`AllocateSequence`), and steps queued state transitions (`PendingStart`, `PendingStop`, `Running`, `Killed`) deterministically during `RunEventNow()` (`OnStart`, `Update`, `OnStop`, `OnRestart`, `RenderFlush`).

### 6.3 Reactive Values (`value.h`, `value.cpp`)

`ValueBarn` (`18,528` bytes, 16-byte aligned, with an 80-slot free list and embedded `Heap`) pools lightweight `Value` nodes (`16` bytes) used for visual data-driven triggers inside levels:
- `Float` (`24`B): Dynamic scalar value.
- `SetFloat` (`80`B) & `IncrementFloat` (`72`B): Smoothly writes or increments a target `Float` (`snappiness`, `time`, `numSteps`).
- `FloatSplit` (`64`B): Splits a float into integer whole and fractional parts.
- `FloatEnable` (`64`B): Enables/disables linked objects when an input float crosses a threshold.
- `IfEnabled` (`88`B): Conditional branch firing `events` or `inverseEvents` depending on whether target objects are enabled.

### 6.4 Multiplayer Variables (`MPNode.h`, `MPVar.cpp`)

`MPRoot` (`WorldQuest`, `MeditationArea`, `StarFragmentBarn`, etc.) owns child `MPNode` / `MPVar` instances (`MPRegisterChildren`), backed by `MPVarBarn` (`16,608` bytes):
- **`ObjectPool<MPBool, 128>`** (`MPBool`, `24`B): Edge-cached booleans (`mpBools` @ offset `13761` in `LevelStateBinary`).
- **`ObjectPool<MPTimer, 64>`** (`MPTimer`, `16`B): 64-bit expiration timestamps (`kInactiveTime = DBL_MAX`).
- **`ObjectPool<MPInt, 512>`** (`MPInt`, `24`B): Bounded 16-bit unsigned integers packed into `MPIntPools` (`1,056` bytes = `8` buckets x `64` slots at offset `+13890..+14945` of `LevelStateBinary`, `finalSyncBool @ 14946`). When merging remote and local states (`MergeVars`), `MPIntState` resolves conflicts via unsigned maximum (`max(a, b)`).

### 6.5 Multi-State Puzzle Switches (`state_switch.h`, `StateSwitch.cpp`)

- **`StateSwitch` (`144` bytes)**: Network-synchronized 8-state puzzle controller (`SwitchState::State_Unswitched = 0`, `State_1`..`State_8`, `9 = uninitialized`). Each state points to a 9-slot `Clump*` allocated from `ClumpBarn` so transitioning states enables one clump of objects/events while disabling the rest.
- **`SetStateSwitch` (`72` bytes)**: An `Event` trigger setting a `StateSwitch` to `desiredState`.
- **`StateSwitchBarn` (`2,360` bytes)**: Manages up to 16 `StateSwitch` nodes per level, reads/writes 4-byte `StageState` slots in `LevelStateBinary` (`stageSwitches @ 13145`), and merges state (`CanMergeStateSwitchStates` / `MergeStateSwitchStates`).
- **`SwitchStateRpc` (`48` bytes)**: Client-to-authority RPC payload requesting a `StateSwitch` transition.

### 6.6 Lua Bootstrap, Tweak Catalog & UltimateMemoryBook

- **`LuaBootstrap` (`lua_bootstrap.h`, `LuaBootstrap.cpp`)**: Embeds `kSkyLuaBootstrapScript` (`Sky_Lua.lua` directives: `DebugPrint`, `new("ClassName")`, `StringStream`), initializes `_G.game`, platform, and config strings (`InitializeLuaState`), and provides traceback-logging wrappers (`lua_debugcall`, `lua_debugdofile`, `lua_debugdostring`, `lua_debugdofile_luafun`).
- **`misc_tweaks.h` & `tweaks_catalog.cpp`**: `misc_tweaks.h` houses 110 unclassified `k*` runtime tweak variables across 8 classes (`Cloud`, `Mannequin`, `Marker`, `PicnicBlanket`, `SetWind`, `SquishablePlushie`, `Surfboard`, `Tutorial`). `tweaks_catalog.cpp` (`VerifyTweaksCatalogLinkage()`) links all 16 centralized `*_tweaks.h` headers into `sky_core` to enforce C++20 ODR consistency at compile/link time.
- **`UltimateMemoryBook` (`ultimate_memory_book.h`, `UltimateMemoryBook.cpp`)**: The 656-byte (`0x290`, 16-byte aligned) Season of Remembrance (`AP17UltimateMemoryBook`) interactive prop extending `Table` (`496`B) via the 16-byte non-16B-aligned `UltimateMemoryBookObjectBase` vfptr guard. Simulates hover levitation (`0.5` target height + `1.5 rad/s` bob), figure-8 star banner `Cloth` anchoring, `"MemoryBookStars"` particle emission, `"StarLampLP"` / `"StarLampTouch"` audio, avatar light recharge (`<= 36.0` sq-units), and smoothed avatar head look-at tracking.
