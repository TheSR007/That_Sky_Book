# System 14: Physics, Collision & Procedural Geometry

`sky_physics` (**11 headers** in `include/physics/` and **9 implementation files** in `src/physics/`, **20 files** total) implements *Sky*'s custom collision detection and environmental force engine — avoiding heavy third-party rigid-body physics in favor of fast two-level triangle-mesh BVHs, sphere/capsule sweeps, wind/boom force fields, procedural voxel terrain, and attribute-aware mesh decimation. Runtime tunables live in `include/physics/physics_tweaks.h`, and all runtime classes belong to global namespace `::`.

> **Mental Model:** `sky_physics` solves three distinct spatial problems with minimal dynamic allocations:
> 1. **Static & Moving Geometry Collisions (`CollisionGeoBarn`, `CollisionInstTree`):** A world-space binary AABB-BVH (`CollisionInstTree`) quickly filters down to candidate `CollisionGeoInstance`s (`464 B`), each pointing to a shared local triangle BVH (`CollisionGeo`, `96 B`) packed in a `CompactingHeap`.
> 2. **Aerodynamics & Buoyancy (`EnvironmentForces`, `PhysicsSphere`):** Directional wind volumes, shockwave booms, dynamic wind-blocker planes, and rolling/buoyant rigid spheres (`BeachBall`, snowballs) compute smooth analog forces rather than discrete impulse chains.
> 3. **CSG Voxels & Mesh Decimation (`MarchingCubes`, `Noise`, `ProceduralGenHelpers`, `Simplify`):** Generates organic caves/islands/clouds and produces level-of-detail collision/visual geometry via Lindstrom-Turk 9D quadric simplification.

## 1. Two-Level BVH Collision Engine (`collision_geo.h`, `collision_inst_tree.h`, `collision.h`)

```text
+-------------------------------------------------------------------+
|               CollisionGeoBarn (1,163,424 bytes)                  |
|  Manages CollisionGeo meshes + CollisionGeoInstances              |
|  Backed by CompactingHeap for relocatable geometry buffers        |
+-------------------------------------------------------------------+
         |                                      |
         | Broadphase (World AABB-BVH)          | Narrowphase (Local BVH)
         v                                      v
+-------------------------------+   +-------------------------------+
| CollisionInstTree (213,008 B) |   | CollisionGeo                  |
| 26.3: kMaxInsts = 2048        |   | Triangle BVH + vertex attrs   |
|       kMaxNodes = 4096        |   | (materials, normals, lighting)|
+-------------------------------+   +-------------------------------+
```

- **`CollisionGeoBarn` (`collision_geo.h`, 1,163,424 bytes / `0x11C0A0`)**: Central collision registry backed by `CompactingHeap`. Exposes `Raycast`, `RaycastPacket`, `SphereBroadPhase`, `SphereCast`, `SphereOverlaps`, `PushOut`, `LegacyPushOut`, `Intersect`, and dynamic instance transforms (`AddInstance`, `MoveInstance`, `RemoveInstance`, `SetInstanceStationary`), using `80` B `CollisionGeoMeshData`, `56` B `CollisionGeoInstanceData`, `12` B `MeshLight` baked vertex light tuples, and an `18,440` B `CollisionGeoCtx` candidate buffer.
- **`CollisionInstTree` (`collision_inst_tree.h`) & `Collision` (`collision.h`)**: Dynamic double-buffered binary AABB-BVH organizing `CollisionGeoInstance`s (`48` B `CollisionInstTreeNode`s, `kMaxInsts = 2048`, `kMaxNodes = 4096` in 26.3, decoupled via `CollisionInstOps`). Supports incremental refinement (`Refine`, `UpdateInstance`), `1,952` B `CollisionContext` snapshots (up to 40 `48` B `CollisionAvatarCapsule`s), `CollisionLayer` bitmasks, `32` B `RaycastFilter` (`RaycastBackfaceMode`), `48` B `RaycastResult`, `16` B `RaycastPacketResult`, `2,072` B `GeoInstSet` (`128` x `16` B `GeoInstSetEntry`), plus Dev Build `BvhCollisionMesh` (`64` B, `32` B `BvhCollisionNode`, `40` B `BvhCollisionLeaf`, `48` B `BvhCollisionRay`, `56` B `BvhMeshRaycastHit`).
- **`CollisionGeo` (`96` B) & `CollisionGeoInstance` (`464` B)**: Pre-order local triangle BVH (`32` B `CollisionBvhNode`, `m_CalculateBvh`, `m_RaycastBvh`, `m_SphereCast`, `SphereNarrowPhase`, `CapsuleNarrowPhase`) plus per-triangle surface attributes (`GetPrimaryMaterial`, `GetVertColors`, `GetVertLights`, `GetNormal`).
- **`PhysicsSphere` (`physics_sphere.h`, 160B / `PhysicsSphereParams` 64B) & `GeometryHelpers` (`geometry_helpers.h`)**: Rigid-body sphere solver (`PhysicsSphereWorldContext`, `PhysicsSphereAvatarCollider`, `PhysicsSphereRaycastHit`) with world raycast push-out, spherical-cap buoyancy, rolling angular coupling, multi-bone avatar kick collisions, `48` B `Matrix3`, `64` B `Ray`, `OBBtoOBBResult`, and `TriTriResult` SAT/triangle intersection tests.

## 2. Environmental Wind, Boundaries & Blocker Occlusion (`environment_forces.h`)

- **`EnvironmentForces` (23,424 bytes)**: Aggregates directional wind zones (`Wind`, 256B), radial/directional impulse fields (`Boom` 224B -> `BoomSphere` / `BoomCone`), and level boundary rail clumps (`Boundary`, 16B, evaluated via `BoundaryInfo`).
- **Dynamic Wind Blockers**: World props and geometry register oriented `WindBlockerPlane` (48B) entries via `AddBlockerPlane` (ttl = 2 frames), decaying over ticks (`UpdateBlockerPlanes`) and attenuating wind queries (`GetBlockerWindMult`, `GetWind`, `GetAirDensityForAlt`).

## 3. Procedural Geometry, Voxels & Mesh Simplification

Sky generates caves, clouds, and organic terrain blobs using CSG voxel fields and mesh processing:

- **`MarchingCubes` (`marching_cubes.h`)**:
  - Evaluates `TerrainBlobContext` (`704` B in 26.3 / `672` B in 13.4/15.0) and `TerrainBlobSampler` (`80` B) density/CSG fields (`BakePreview` `48` B, `CombineDensity`, `SampleAndCombineDensityPyro`).
  - Runs dense and sparse flood-fill marching cubes (`FloodFillMarchingCubes`, `MarchingCubesParallel`) using `FFSample` (`32` B), `FFVoxel` (`80` B), `FFMap` (`16` B), `FFBox` (`48` B), `FFQueueCoord` (`24` B), `FFSeed` (`16` B), `MCMaterial` (`4` B fp16 blend weight + `materialId`), `MCMaterialMixer` (up to `12` materials), `MCVoxel` (`48` B), and `MCVert` (`32` B).
- **`Noise` (`noise.h`, `336` B `Module`), `ProceduralGenHelpers` (`procedural_gen_helpers.h`) & `Simplify` (`simplify.h`)**:
  - `Noise` loads `Data/Tex3D/<name>.vol` volumetric noise cubes (`4,096` B `VolumetricHeader`, `'VOLU'`) and computes 2D/3D analytical gradients.
  - `ProceduralGenHelpers` populates hexagonal OBB point grids via `CellGridPopulator` (`41,120` B) and composite `CellGridPopulator::Batch` (`657,968` B, up to 16 grids of `32` B `CellGridCell`s tuned by `12` B `CellGridOptions` & terrain/water/cloud hooks `CellGridEnvContext`).
  - `Simplify` (`SiContext` `256` B, `SiVert` `352` B, `SiEdge` `64` B, `SiTri` `152` B, `SiQuadric` `280` B, `SiIdxHeap` `24` B, `SimplifyMeshInfo` `32` B, `SimplifyOptionalParams` `32` B, `SimplifyBoundaryInfo` `12` B, `SimplifyMode`) performs parallel 9D Lindstrom-Turk attribute-aware quadric error metric (QEM) mesh decimation (`Simplify`, `SimplifyEstimateMemory`).
