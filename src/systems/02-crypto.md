# System 2: Cryptography & Hashing

System 2 (`sky_crypto` — **11 headers** in `include/crypto/` and **13 implementation files** in `src/crypto/`, **24 files** total; unified header `crypto.h`) implements every non-cryptographic hash, checksum, message digest, HMAC authenticator, and Sky-specific protocol hasher used by reflection, resource manifests, level verification, HTTP signing, and ENet multiplayer transport.

> **Mental Model:** `sky_crypto` is a **pure, stateless determinism and integrity toolkit** sitting directly atop `sky_core`. It has no runtime managers, heaps, or background threads—just constexpr-ready hashers (`FNV-1a`, `MurmurHash2/3`, `Jenkins`, `CRC-32`/`32C`), OpenSSL-layout-exact digests (`MD5`, `SHA-256`, constant-time `HMAC`), and the three compact protocol fingerprints (`LevelHasher`, `UuidHasher`, `DeltaHasher`) that let clients and servers detect schema, level-object, or delta-snapshot mismatches in a few bytes. Everything lives in global namespace `::` (plus `Move::` hex helpers in `hmac.h` and `std::hash<SkyGuid>` in `uuid_hasher.h`).

---

## Architecture Overview

```text
+-----------------------------------------------------------------------------+
|                        Engine Protocol Hashers                              |
|  LevelHasher (32b LevelId + 16b Folded Hash)                                |
|  UuidHasher  (32b FNV-1a over 16B SkyGuid + std::hash<SkyGuid>)             |
|  DeltaHasher (8b FNV-1a checksum for PlayerStateDelta snapshots)            |
+-----------------------------------------------------------------------------+
         |                             |                             |
         v                             v                             v
+---------------------------+  +-----------------------+  +-------------------+
| Non-Cryptographic Hashes  |  | Checksums             |  | Cryptographic     |
| FNV-1 / FNV-1a (32 & 64b) |  | IEEE CRC-32           |  | SHA-256 (112B ctx)|
| MurmurHash2 (32 & 64A)    |  | Castagnoli CRC-32C    |  | MD5 (92B ctx)     |
| MurmurHash3 (32 & 128b)   |  | (constexpr LUTs)      |  | HMAC-SHA256       |
| Jenkins OAAT & Lookup3    |  |                       |  | HMAC-MD5 + Move:: |
+---------------------------+  +-----------------------+  +-------------------+
```

---

## 1. General-Purpose Non-Cryptographic Hashes

### 1.1 Fowler-Noll-Vo (`fnv.h`, `fnv.cpp`)

Sky relies on FNV hashes for fast deterministic IDs across reflection, UI, outfits, and networking:

- **32-bit FNV-1 & FNV-1a**:
  - Offset basis: `kFnv32OffsetBasis = 0x811C9DC5`
  - Prime: `kFnv32Prime = 0x01000193`
  - Functions: `Fnv1_32`, `Fnv1a32`, and `Fnv1a32CaseInsensitive` (folds ASCII `'A'..'Z'` to lowercase).
  - Used by `PropertyRegistry`, `LevelId`, `UuidHasher`, `OutfitState::GetSlotHash`, and `NetModule::GetMatchHash`.
- **64-bit FNV-1 & FNV-1a**:
  - Offset basis: `kFnv64OffsetBasis = 0xCBF29CE484222325`
  - Prime: `kFnv64Prime = 0x100000001B3`
  - Functions: `Fnv1_64`, `Fnv1a64`, and `Fnv1a64CaseInsensitive`.
  - Used by `GetMetaClassByName`, `MetaClass` fast variable hash tables (`m_fastVarHash`), and `VariableBinding`.

### 1.2 MurmurHash (`murmur.h`, `murmur.cpp`)

- **`MurmurHash2_32` (`0x5bd1e995`) & `MurmurHash2_64` (`MurmurHash64A`)**: Used for vertex/meshopt deduplication and internal bucket hashing.
- **`MurmurHash3_32` & `MurmurHash3_128`**: Produces 32-bit or 128-bit (`Hash128`, 16 bytes `h1, h2`, `alignas(8)` with `<=>` three-way comparison) digests.

### 1.3 Bob Jenkins OAAT & Lookup3 (`jenkins.h`, `jenkins.cpp`)

- **`JenkinsOneAtATime`**: Drives `VariableHashKernel` and `ObjectHashKernel` in `sky_core` (`variable_hash.cpp`).
- **`JenkinsLookup3` (32-bit) & `JenkinsLookup3_64` (`hashlittle2`, 64-bit `(c << 32) | b`)**: Uses `Rot32`, `Mix3`, and `Final3` (default `0xdeadbeef` seed convention) for hash-table mixing.

---

## 2. Cyclic Redundancy Checks (`crc32.h`, `crc32.cpp`)

Both CRC-32 variants generate 256-entry reflected lookup tables at compile time via `MakeCrcTable(poly)` and share a `constexpr`-compatible `CrcImpl` loop:

- **IEEE 802.3 CRC-32**:
  - Polynomial: `0xEDB88320`, `kCrc32Init`, `kCrc32FinalXor`.
  - Streaming & one-shot APIs: `Crc32Update`, `Crc32Finalize`, `Crc32`.
  - Matches `enet_crc32` for ENet packet verification and `ResourceManifest` header integrity validation.
- **Castagnoli CRC-32C**:
  - Polynomial: `0x82F63B78`, `kCrc32cInit`, `kCrc32cFinalXor`.
  - Streaming & one-shot APIs: `Crc32cUpdate`, `Crc32cFinalize`, `Crc32c`.

---

## 3. Cryptographic Digests & Message Authentication

### 3.1 MD5 (`md5.h`, `md5.cpp`)

Matches OpenSSL's `MD5state_st` (`MD5_CTX`) binary layout for compatibility with asset bundle ETags and legacy HTTP digests:
- **`Md5Context` (`92` bytes)**: `state[4]` (`+0x00`, 16B), `bitsLo` (`+0x10`, 4B), `bitsHi` (`+0x14`, 4B), 64-byte block buffer, and pending byte count.
- **`Md5Digest` (`16` bytes)**: Little-endian 128-bit digest container with span/array conversions and `<=>` comparison.
- **`Md5` Class & Low-Level Primitives**: Incremental (`Reset`, `Update`, `Finalize`) and one-shot `Md5::Hash`, built over RFC 1321 `Md5TransformBlock`, `Md5Update`, `Md5Finalize`, and round functions `Md5F/G/H/I` + `Md5FF/GG/HH/II`.

### 3.2 SHA-256 (`sha256.h`, `sha256.cpp`)

Constexpr-capable FIPS 180-4 SHA-256 engine matching OpenSSL's `SHA256_CTX` footprint:
- **`Sha256Context` (`112` bytes)**: 8-word chaining state (`h[8]`), 64-bit bit counter, and 64-byte compression block.
- **`Sha256Digest` (`32` bytes)**: Big-endian 256-bit digest container with `begin/end/data/size`, `std::span`/`std::array` conversions, and `operator==`/`<=>`.
- **`Sha256` Class**: Supports stateful `Reset`/`Update`/`Finalize`, static `Sha256::Hash`, and implicit conversion to `Sha256Digest`.

### 3.3 HMAC-SHA256, HMAC-MD5 & `Move::` Hex Helpers (`hmac.h`, `hmac.cpp`)

Implements RFC 2104 / RFC 4231 inner-pad (`0x36`) and outer-pad (`0x5c`) construction (automatically hashing keys longer than 64 bytes before padding):
- **`HmacSha256` & `HmacMd5`**: Provide incremental `Init` / `Update` / `Finalize`, static one-shot `Sign(key, data)`, and constant-time `Verify(key, data, expectedSignature)` to prevent timing side-channels when validating server payloads and session tokens.
- **`Move::HmacBytesToHex` & `Move::HmacHexToBytes`**: Reproduces TGC's lowercase/uppercase hex marshaling helpers used when formatting HMAC signatures for HTTP/session headers.

---

## 4. Sky-Specific Protocol Hashers

Three specialized classes in `sky_crypto` enforce consistency between game clients and `That_Sky_Server`:

### 4.1 `LevelHasher` (`level_hasher.h`, `LevelHasher.cpp` / `level_hasher.cpp`)

Sky uses two distinct level hashes:

1. **32-bit `LevelId` (`ComputeLevelId`)**:
   - Formula: `Fnv1a32(levelName)` (e.g., `"CandleSpace"`, `"MainStreet"`).
   - Used in HTTP headers (`x-sky-level-id`), checkpoint saves, `NetLevelList::GetCurrentLevelId`, and ENet `JoinGameMsg`.
2. **16-bit Folded Level Object Hash (`ComputeLevelHash16`, `FoldHash16`, `Fold32To16`)**:
   - During `RegisterLevelObjectsForHotDate`, the engine iterates every object in the loaded level, concatenates their resolved C++ class names without separators (substituting `"void"` for unresolved types), hashes the blob with `Fnv1a32`, and XOR-folds the 32-bit digest into 16 bits:
     ```cpp
     u16 hash16 = static_cast<u16>((hash32 >> 16) ^ (hash32 & 0xFFFFu));
     ```
   - Transmitted inside `NetVersion` (`ComputeNetVersion`) so clients with modified or mismatched level object tables are rejected before they can desync shared progression.
   - Also provides `ComputeLevelHashLittleEndian` and `ComputeLevelHashFromHex` for compatibility with server tooling (`Hash_Level.py`).

### 4.2 `UuidHasher` (`uuid_hasher.h`, `UuidHasher.cpp` / `uuid_hasher.cpp`)

- **`HashGuid(const SkyGuid&)`**: Computes 32-bit FNV-1a directly over the 16 raw bytes of a player's `SkyGuid` / `TgcUuid`.
- Used on ENet peer connections and outgoing client message headers as a compact 4-byte player session identifier without resending 16-byte UUIDs on every packet.
- Also provides `HashGuidLittleEndian` (byte-swapped 32-bit digest), `HashUuidString` (parses canonical UUID strings first), and a `std::hash<SkyGuid>` specialization.

### 4.3 `DeltaHasher` (`delta_hasher.h`, `DeltaHasher.cpp` / `delta_hasher.cpp`)

Guards compact `PlayerStateDelta` network payloads in `SnapshotWriter::Get` and `SnapshotReader::Read` against bit-flipping or framing corruption using a specialized **8-bit FNV-1a** checksum:
- **Offset basis**: `kFnv8OffsetBasis = 197u` (`0xC5`)
- **Prime**: `kFnv8Prime = 147u` (`0x93`)
- **Step**: `hash = static_cast<u8>(147u * (hash ^ byte))`
- APIs: `Fnv1a8(data, length, basis)`, `DeltaHasher::ComputeChecksum`, and `DeltaHasher::VerifyChecksum`.
