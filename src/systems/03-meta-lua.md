# System 3: Meta-Object System, Reflection & Lua VM

System 3 spans `sky_meta` (**8 headers** in `include/meta/` and **7 implementation files** in `src/meta/`) and `sky_lua` (**25 headers** in `include/lua/` and **32 implementation files** in `src/lua/`), totaling **72 files** (**33 headers** and **39 implementation files**). Together they form the engine's reflection and scripting backbone: rather than relying on C++ compiler RTTI or deep virtual inheritance, TGC built a compact static/dynamic C++ reflection database bridged directly to an embedded **Lua 5.2.4** virtual machine.

> **Mental Model:** Think of `sky_meta` + `sky_lua` as the engine's **live schema registry and scripting bridge**:
> 1. **Pre-`main()` Registration (`AutoLister<T>` -> `MetaSystem`):** Static initializers link `MetaType` (`24 B`), `MetaClass` (`104 B`), `MetaVariable` (`80 B`), and `MetaMemberVariable` (`80 B`) descriptors into `g_metaSystem` with zero dynamic allocation.
> 2. **Data & Tooling Reflection (`ObjectJson`, `PropertyRegistry`, `ObjectFactory`):** Binary `.lob4` level loaders and JSON serializers inspect fields by name and byte offset, while `MetaSystem::HashAsString()` hashes the entire schema into a 10-character phonetic tag.
> 3. **Zero-Boilerplate Lua Binding (`LuaInterface` -> `sky_lua`):** Every reflected C++ class, member, and `k*` tweak variable automatically projects into Lua 5.2.4 (`_G[ClassName].__funs` / `.__vars`, `Vars.<FileStem>.<Name>`) inside a strict `14 MiB` `LuaAlloc` heap. All reflection symbols reside in global namespace `::`.

---

## 1. Why the Meta-Object System Exists

Across the Sky engine, `sky_meta` and `sky_lua` serve four critical roles:

1. **Level & Data Deserialization**: Binary level loaders (`Objects.level.bin`) and JSON serializers (`ObjectJson`) resolve class names or numeric IDs through `MetaSystem`, instantiate objects via `ObjectFactory`, and populate fields by name/byte-offset.
2. **Live Hot-Reloading**: During development, `MetaSystem::HotLoad()` / `HotUnload()` and `MetaPatchVtablePtr()` rebind class tables, update `Lua` closures, and patch existing instance vtable pointers after code reloads.
3. **Lua Scripting & Engine Control**: Boot manifests (`Boot.lua`, `Persistent.lua`, `Resources.lua`), level scripts (`LoadLevel.lua`), account logic (`Account.lua`), and debug tools interact directly with C++ singletons (`_G.game`) and class constructors (`_G[ClassName].new`).
4. **Runtime Tweak Variables**: Global/static `k*` tuning variables across Systems 4-19 are registered as `MetaVariable` descriptors and exposed into Lua under `Vars.<FileStem>.<VarName>`.

---

## 2. Core Reflection Architecture (`MetaMemoryClass.h`, `meta.h`)

```text
+-------------------------------------------------------------------------+
|                       MetaSystem (g_metaSystem)                         |
|  - m_classesById [0 .. kMaxMetaClasses (0xA00 / 2560)]                  |
|  - m_classesByName (GetMetaClassByName / GetMetaClassById)              |
|  - Schema Hashing: Hash() (FNV-1a 32-bit) & HashAsString() (10 chars)   |
|  - Lifecycle: Initialize(), HotLoad(), HotUnload(), MetaPatchVtablePtr  |
+-------------------------------------------------------------------------+
         |                        |                         |
         v                        v                         v
+-------------------+   +--------------------+   +------------------------+
| MetaType (24B)    |   | MetaClass (104B)   |   | AutoLister<T> (16B)    |
| m_name, m_size,   |   | m_id, m_flags,     |   | CRTP pre-main list     |
| m_alignment       |   | m_factory, super,  |   | linking globals into   |
+-------------------+   | m_varsByName,      |   | static registry heads  |
                        | m_funcsByName,     |   +------------------------+
                        | m_fastVarHash,     |
                        | m_cachedVtable     |
                        +--------------------+
```

### 2.1 `MetaType` (`sizeof == 24`, `alignof == 8`)

Base runtime descriptor for primitive and math types (`bool`, `Vec3`, `Color`, `TgcUuid`, etc.), storing `__vptr` (`+0x00`), `m_name` (`+0x08`), `m_size` (`+0x10`), and `m_alignment` (`+0x14`).

### 2.2 `MetaClass` & `MetaClassBinaryLayout` (`sizeof == 104` / `0x68`)

Extends type metadata for full C++ classes (`MetaRegistry` in `MetaMemoryClass.cpp`):
- **`m_id`** (`+0x38`): Numeric index (`< kMaxMetaClasses`: `0xA00` / `2560` in Windows 26.3 and Dev 258888; `0x800` / `2048` in older 13.4/15.0 builds).
- **`m_flags`** (`MetaClassFlags` at `+0x18`): Bitfield flags (`Abstract`, `Polymorphic`, `Resource`, `Component`, `Serializable`, `Networked`).
- **`m_defaultObject` (`+0x20`), `m_factory` (`+0x28`), `m_getSuperClass` (`+0x30`)**: Prototype instance, parameterless constructor callback, and inheritance traversal (`IsA()`).
- **Member Maps**: `m_varsByName` (`+0x48`, sorted with case-sensitive `MetaStrLt`), `m_funcsByName` (`+0x50`), `m_fastVarHash` (`+0x58`, 64-bit FNV-1a fast lookup table `MetaFastHashTable`), and `m_cachedVtable` (`+0x60`).
- **Global Lookups**: `GetMetaClassById(u32 id)` and `GetMetaClassByName(std::string_view name)` provide fast global resolution.

### 2.3 `MetaSystem`, `MetaConstant` & Phonetic Schema Hashing (`meta.h`, `Meta.cpp`)

`MetaSystem` (`g_metaSystem` via `GetMetaSystem()`) coordinates `MetaClass`, `MetaType`, `Variable`, and `MetaConstant` registration:
- **Hot Reloading**: `HotLoad()` / `HotUnload()` refresh reflected tables and `MetaPatchVtablePtr(void* obj)` updates live object vtable pointers.
- **Schema Checksum (`Hash` / `HashAsString`)**: Walks registered classes and members, hashing names (including trailing `\0` bytes via `HashStringWithNull`) into a 32-bit FNV-1a digest (`0x811C9DC5` / `0x01000193`). `HashAsString()` encodes that 32-bit hash into a 10-character pronounceable phonetic tag using fixed vowel (`"aeiou"`) and consonant (`"bcdfghjklmnprrsttvwxyz"`) tables so multiplayer builds can immediately spot schema mismatches.

### 2.4 `AutoLister<T>` (`AutoLister.h`)

A non-polymorphic 16-byte CRTP doubly-linked list node (`Link`, `Unlink`, `GetHead`, `GetRange`, `GetAutoList<T>()`). Static global constructors (`_GLOBAL__sub_I_*`) use `AutoLister<T>` before `main()` to register classes, variables, and diagnostics into mutex-guarded global lists without dynamic allocation.

---

## 3. Variables, Member Fields, Metadata & Property Bindings

### 3.1 `VariableHandle`, `MetaVariable`, `Variable` & `MetaData` (`Variable.h`, `Variable.cpp`)

- **`VariableHandle` (`16` bytes / `0x10`)**: Lightweight `(void* m_address, const MetaType* m_type)` pair passed by value to `Apply<>` thunks and JSON encoders.
- **`MetaVariable` / `MetaVariableLayout` (`80` bytes / `0x50`)**: Authentic descriptor for global and `k*` tweak variables storing `m_name` (`+0x00`), `m_address` (`+0x08`), `m_sourceFile` (`+0x10`), `m_type` / `m_flags` (`+0x18`), `m_minValue` / `m_maxValue` clamp bounds (`+0x20` / `+0x28`), optional custom getter/setter (`+0x30` / `+0x38`), `m_ownerClass` (`+0x40`), and 64-bit FNV-1a `m_nameHash` (`+0x48`).
- **`Variable`**: High-level wrapper combining `VariableHandle`, `VariableType` enum, range clamping (`SetRange`, `HasRange`), source file attribution, and custom string getter/setter hooks.
- **`MetaData` (`24` bytes / `0x18`) & `MetaAttribute`**: Singly-linked key-value chain (`key` at `+0x00`, `value` at `+0x08`, `next` at `+0x10`) attached to classes, global variables, and members (carrying tags such as `TweakCategory`, `TweakRange`, or `rpcNetworked`).

### 3.2 Member Bindings & Property Registry (`VariableBinding.h`, `property_registry.h`)

- **`MetaMemberVariable` / `MetaMemberVariableLayout` (`80` bytes / `0x50`)**: Describes a class data member (`m_name`, `m_offset`, `m_type`, `m_flags`, optional getter/setter, `m_ownerClass`, `m_description`, 64-bit `m_nameHash`, `m_customBinding`). Supports scalar, fixed-array, and dynamic-array inspection (`IsArray`).
- **`IVariableBinding` (`MemberFieldBinding`, `MemberPropertyBinding`)**: C++20 runtime adapters created via `BindField()` and `BindProperty()` supporting stringified get/set (`GetValueAsString`, `SetValueFromString`) and `Apply()` member-function invocation thunks.
- **`PropertyRegistry` & `PropertyDescriptor`**: Binds to a `MetaClass` (`BindToMetaClass`) and indexes all properties by 64-bit FNV-1a name hash (`HasProperty`, `HasPropertyByHash`) along with attribute queries (`GetAttribute`, `HasAttribute`).

---

## 4. Embedded Lua 5.2.4 VM & Reflection Bridge

```text
+-----------------------------------------------------------------------+
|                        Lua 5.2.4 VM (sky_lua)                         |
|  _G.game   _G["AvatarBarn"].__funs / .__vars   Vars.<File>.<kVar>     |
+-----------------------------------------------------------------------+
         ^                         ^                        ^
         |                         |                        |
+--------+-------------------------+------------------------+-----------+
|                  LuaInterface (MetaLuaBind* / Upvalues)               |
|  Metatables: Function, Variable, MemberFunction, MemberVariable       |
|  LuaUpvalContext -> native pointer, MetaClass*, Variable*, type tag   |
+-----------------------------------------------------------------------+
         ^                                                  ^
         |                                                  |
+--------+------------------+                   +-----------+-----------+
|    MetaSystem (C++ ABI)   |                   |       LuaAlloc        |
|  MetaClass, MetaVariable  |                   | 128B (0x80) manager   |
+---------------------------+                   | 14 MiB heap in Game   |
                                                +-----------------------+
```

### 4.1 `sky_lua` (`include/lua/`, `src/lua/`)

Full embedded **Lua 5.2.4** interpreter (`lapi`, `lauxlib`, `lbaselib`, `lbitlib`, `lcode`, `lcorolib`, `ldblib`, `ldebug`, `ldo`, `ldump`, `lfunc`, `lgc`, `liolib`, `llex`, `lmathlib`, `lmem`, `loadlib`, `lobject`, `lopcodes`, `loslib`, `lparser`, `lstate`, `lstring`, `lstrlib`, `ltable`, `ltablib`, `ltm`, `lundump`, `lvm`, `lzio`, `linit`) compiled directly as `sky_lua`.

### 4.2 `LuaAlloc` (`lua_alloc.h`, `LuaAlloc.cpp`)

Models TGC's `0x80` (128-byte) `LuaAlloc` state/allocator manager (`Alloc.cpp` in dumps):
- Creates `lua_State*` via `lua_newstate(ms_Alloc, this)` backed by an engine `Heap` with a strict memory budget (e.g. `0xE00000` = 14 MiB in `Game::Initialize`).
- Tracks `GetAllocatedBytes()` and `GetCapacity()`, triggers garbage collection during `HotLoad()`, and tears down cleanly in `Terminate()`.

### 4.3 `LuaInterface` (`lua_interface.h`, `LuaInterface.cpp`)

Exposes the entire C++ reflection graph into Lua:
- **Metatables (`MetaLuaAddMetatables`)**: Registers `FunctionMetatable`, `VariableMetatable`, `MemberFunctionMetatable`, and `MemberVariableMetatable` wiring `__call`, `__index`, `__len`, and `__tostring` to `MetaLuaCFunction`, `MetaLuaCMemberFunction`, `MetaLuaCVariable`, and `MetaLuaCMemberVariable` (using `LuaUpvalContext` userdata closures).
- **Class Binding (`MetaLuaBindClass`)**: Populates `_G[ClassName]` with:
  - `__metadata` (`MetaLuaBindClassMetaData`)
  - `__funs` (`MetaLuaBindMemberFunctions`)
  - `__vars` (`MetaLuaBindMemberVariables`, iterated by `Data/Scripts/LoadLevel.lua`)
  - `new` (`MetaLuaNewImpl`), `cast` (`MetaLuaCast`), `__eq`, `__index`, `__tostring`, `__gc`, `__ctype`, `__sizeof`, `__alignof`, and `__meta`.
- **Tweak Variable Table (`Vars.<FileStem>.<VarName>`)**: `MetaLuaVariablePushFileTable()` strips directory paths and extensions from each `MetaVariable`'s source filename, and `MetaLuaBindVariable()` binds the live variable under `Vars.<FileStem>.<Name>`.
- **Hot-Reload Rebinding & Reflection Dump**: `MetaLuaRebindClass()`, `MetaLuaRebindMemberFunctions()`, and `MetaLuaRebindMemberVariables()` refresh tables after `HotLoad()`, while `MetaLuaDump()` serializes the full reflection table to text (matching `Global_Dump_Full.txt`).
- **System 13 Integration**: `platform/lua_interface.h` extends `sky_meta` with typed variadic C++->Lua call templates (`lua_callfun<Ret>`, `lua_callfunApply`), `VmHelpers` registers SIMD math `MetaType`s (`Vector2`..`Matrix4`), and `Script` runs `"Data/<source>"` Lua scripts.
