# System 10: Rendering, Shaders & VFX

`sky_render` (**53 headers** in `include/render/` and **50 implementation files** in `src/render/`, **103 files** total) implements *Sky*'s entire GPU rendering stack: compressed texture/mesh/shader resources, software hierarchical-Z occlusion culling, tiled forward lighting, volumetric fog, procedural trails/ribbons, declarative render-graph construction (`RenderOutline` + `Compositor`), and `VulkanRenderer`.

> **Mental Model:** Instead of ad-hoc OpenGL-style draw calls scattered through gameplay code, `sky_render` uses a **two-stage declarative frame graph**:
> 1. **Build & Cull (`BuildScene`):** Geometry (`ModelBarn`, `LevelMesh`, `TrailBarn`, `TailBarn`, `SpriteRenderer`, `MarkupRenderBarn`) is frustum- and Hi-Z-culled (`Visibility`), sorted into `RenderList` buckets, and paired with `PipelineInstance` (`272 B`) shader/uniform bindings.
> 2. **Execute Frame Graph (`Compositor` & `RenderOutline`):** `Compositor` (`183,408 B`) walks the command stream recorded in `RenderOutline` (`AddRenderPass`, `AddRenderList`, `QuadDesc`, `ComputeDesc`, conditional `If/Else`) and translates it through `RendererInterface` into either `VulkanRenderer` command buffers (`'VLKN'`) or `StubRenderer` (`'STUB'`) for headless unit verification.

Symbols live in global namespace `::` (plus `VulkanShader::*` in `shader.h`/`vulkan_renderer.h` and `tweaks::*` in `include/render/render_tweaks.h`). Note also that `render::VertexRender` is aliased to `GpuVertexRender` (`504 B`) in `vertex.h` to avoid an ODR collision with `avatar/avatar_render.h`'s 512-byte `::VertexRender`.

---

## 1. End-to-End Frame Rendering Architecture

```text
+-----------------------------------------------------------------------------+
| 1. Scene Submission & Software/Hardware Culling                             |
|    ModelBarn / MeshInstance / ModelInstances / ImposterBarn / FurBarn       |
|    Visibility (2,672 B Hi-Z raster + max-mips) + DropOcclusion (144 B)     |
+------------------------------------+----------------------------------------+
                                     |
                                     v submits draws into named RenderLists
+-----------------------------------------------------------------------------+
| 2. Lighting, Atmosphere & Dynamic VFX                                       |
|    LightHouse (tiled forward) | PointLightBarn (256x96 B) | LightBakeData   |
|    FogVolume (16x1,584 B) | LightPlantsBarn | LightseekerBarn | SnowGlobe    |
|    TailBarn (800 ribbons) | TrailBarn (128 trails, 16,383 nodes)            |
|    SpriteRenderer | Quad / QuadFS | MarkupRenderBarn | PersistentLines      |
+------------------------------------+----------------------------------------+
                                     |
                                     v frustum-cull + distance/state sort
+-----------------------------------------------------------------------------+
| 3. RenderOutline & Compositor (183,408 B)                                   |
|    Embedded 144,208 B RenderOutline command stream (passes, quads, compute) |
|    GlobalShaderUniforms (9,200 B, 160 uniforms) + UniformBuffers (32 slots) |
|    DepthReadback & LuminanceReadback (1,128 B auto-exposure adaptation)     |
+------------------------------------+----------------------------------------+
                                     | RendererInterface ('VLKN' / 'STUB')
                                     v
+-----------------------------------------------------------------------------+
| 4. VulkanRenderer & Pipeline Pools                                          |
|    Triple-buffered VulkanCommandBuffer / VulkanCommandEncoder (3 frames)    |
|    Bitmap-indexed VulkanPool<T>: Shaders, Buffers, Textures, Samplers,      |
|    RenderPasses, PipelineRefs, DepthStencilStates, ResTables, Layouts       |
+-----------------------------------------------------------------------------+
```

---

## 2. Textures, Images, Vertices, Shaders & Materials

### Colors, Images & Texture Resources
* **`Color32` & `ColorValue` (`color.h`):** Packed 4-byte `Color32`, reflected 32-byte `ColorValue` (over `16 B` `ColorValueBase` to avoid MSVC 16-byte alignment inflation before the `vfptr`), RGBD HDR packing/unpacking (`AsRGBD`, `FromRGBD`), HSV, and gamma helpers.
* **`Texture` & `Sampler` (`texture_types.h`, `texture.h`):** `Texture` (`104 B`), `Sampler` (`8 B`), `SamplerDescriptor` (`48 B`), `BatchedPixels` (`24 B` sub-region upload), `SamplerCache` (7 `RenderTargetSampler` presets), `GfxTexelFormat`, `GfxTextureUsageFlags`, `TextureStrategy`, and `TextureType`.
* **`Image`, `ImageRegion`, `ImageAnim`, `ImageNames_Package` & `ImageCacher` (`image.h`, `image_region.h`, `image_anim.h`, `image_names_package.h`, `cached_image.h`):**
  * `Image` (`400 B`) streams `.ktx` (KTX1 including block-compressed `Images/Bin/BC/*.ktx`) and raw image files (`ImageContainerFormat`), configuring `SamplerAddress` / `SamplerFilter`.
  * `ImageRegion` (`240 B`) maps an atlas sub-rectangle (`UVRegion` `16 B`, `TextureRegion` `24 B`) to its parent `Image`; `ImageAnim` (`968 B`) stores up to `32` `TextureRegion` flipbook frames.
  * `ImageNames_Package` indexes `ImageDefs.lua`; `ImageCacher` interns `64 B` `CachedImage` entries to resolve sprite/icon names in O(1).

### GPU Buffers, Uniforms, Hot-Reload Globals & Shaders
* **`VertexData`, `GpuBuffer`, `GpuVertexRender` (`vertex.h`, `gpu_buffer.h`):**
  * `VertexData` (`832 B`) packs `VertexFormat` (`164 B`, up to 16 `VertexAttribute`s across 8 `VertexBufferLayout` streams), `40 B` `IndexBufferSlot`s, and `48 B` `StorageBufferSlot`s backed by `32 B` ring-buffered `GpuBuffer` handles (`GfxBufferType`).
  * `GpuVertexRender` (`504 B`) and `GpuVertexRenderSparse` (coalesced `RenderChunk` slices) emit `RenderElement` draw packets into `RenderList`s using `GfxAttr`, `GfxPrimitiveType`, and `GfxType`.
* **`UniformBuffers` & `GlobalShaderUniforms` (`uniform_buffers.h`, `global_shader_uniforms.h`):**
  * `UniformBuffers` manages a bitmap-indexed pool of up to `32` `UniformBuffer` (`72 B`) GPU blocks driven by `ShaderReflection` metadata.
  * `GlobalShaderUniforms` (`9,200 B`) stores up to `160` engine-wide `56 B` uniform entries (camera matrices, fog, time, sun vectors) bound automatically across passes.
* **`GlobalPatcher` (`global.h`):** Maintains an intrusive linked list of `56 B` `GlobalReg` entries hashed via Jenkins OAAT (`GlobalPatcher` `32 B`) to snapshot and restore C++ static/global variables across engine hot-reloads.
* **`Shader`, `ShaderProgram`, `VulkanShader::Module` (`shader.h`):**
  * `Shader` (`392 B`) streams multi-stage `.spv` + `.ref` bundles (`ShaderSource` holding `vs`, `fs`, `cs`, `tc`, `te` byte blobs), compiled into `40 B` `ShaderProgram` / `ShaderFeedbackProgram` handles with `GfxNameIdPair` attribute/auto-uniform maps and `VulkanShader::Module` reflection blocks.

### Meshes, Materials & Instanced Models
* **`MaterialDefBarn` (`material_defs.h`):** Registry of `35` surface `Material` archetypes (`MaterialDef` `240 B`), binding texture maps (`u_normalTex`, `u_normalTex2`, `u_grassMaskTexture`) and `32 B` `MaterialUniform` blocks.
* **`Mesh`, `MeshInstance`, `MeshHelpers` & `Mesh2` (`mesh.h`, `mesh_instance.h`, `mesh_helpers.h`, `mesh2.h`):**
  * `Mesh` (`328 B`) deserializes `.mesh` geometry into embedded `112 B` `MeshData` (`MeshLod` streams with `16 B` `MeshPos`, `4 B` packed `MeshNorm`, `8 B` `MeshUv`, `4 B` `MeshColor`), while `MeshOpt` (`mesh_helpers.h`) optimizes triangle index locality via `sky_meshoptimizer` (with pure-C++ fallback).
  * `MeshInstance` (`176 B`) binds a runtime LOD + precomputed OBB/bounding sphere. `[Dev Build]` `Mesh2` provides half-edge decimation and mesh diagnostics.
* **`ModelBarn`, `Model` & `ModelInstances` (`model.h`, `model_instances.h`, `tessellation.h`):**
  * `Model` (`800 B`) & `ModelBarn` manage skeletal/static scene instances (`ModelOptions`, 4 `ModelRenderPass` slots), while `ModelInstances` drives hardware-instanced foliage/prop batches. `tessellation.h` provides topological edge subdivision (`TessMeshInfo` `32 B`, `TessVertInterface`).

---

## 3. Visibility, Lighting, Fog, Shadows & GPU Readbacks

* **`Visibility` (`visibility.h`, `2,672 B`, `alignof == 16`):** Extracts 6 frustum planes, software-rasterizes occluder geometry into a CPU depth buffer, builds a hierarchical 2x2 max-depth mip pyramid, and performs SIMD sphere/AABB occlusion tests before draws reach `RenderList`, logging `VisibilityStats` when `tweaks::Visibility::kLogVisibilityStats` is active.
* **Forward & Tiled Lighting (`point_light.h`, `light_house.h`, `light_bake.h`):**
  * `PointLightBarn` (`24,608 B`) pools up to `256` inverse-square windowed `PointLight` (`96 B`) sources.
  * `LightHouse` (`24 B` pImpl over `~37.5 KB` `LightHouseImpl`) assigns `48 B` `LightHouseLight` entries (`LightHouseLightType`) to `6 B` screen-space `LightHouseTileSpan` frustums for tiled forward lighting and shadow casting.
  * `LightBakeData` / `LightBakeInfo` (`LightBakeNormFormat`) transform baked mesh vertex attributes for offline radiosity / lightmap passes.
* **Atmosphere & Character Shadows (`fog_volume.h`, `drop_occlusion.h`):**
  * `FogVolume` (`25,408 B`) manages pooled `1,584 B` `FogVolumeSphere` local volumetric scattering volumes with `FogVolumeStats` telemetry.
  * `DropOcclusion` (`144 B` `Event`) drives fade-enveloped soft ground/ambient occlusion spheres (`OcclusionSphereOutput`, `OcclusionType`).
* **Camera Framing & GPU Readbacks (`snap_to_cam.h`, `depth_readback.h`, `luminance_readback.h`):**
  * `SnapToCam` (`264 B` `Event`) executes rail/target cinematic shots (`SnapToCamCamera`, `BlendTransitionCamera`).
  * `DepthReadback` (`24 B` pImpl + `296 B` impl `[Dev Build]`) reads hardware depth buffers back to CPU.
  * `LuminanceReadback` (`1,128 B` + `256 B` impl) drives temporal eye-adaptation and auto-exposure.

---

## 4. World Light Flora, VFX Pools, Ribbons & Text Rendering

| System / Class | Memory Footprint | Role |
| :--- | :---: | :--- |
| **`LightPlantsBarn`** (`light_plants.h`) | `34,096 B` | `16` reactive `LightFlowerPatch` (`720 B`) + `64` `LightShroom` (`352 B`) + `LightFlowerPatchSetCanOpen` (`64 B`). |
| **`LightseekerBarn`** (`lightseeker.h`) | `608 B` | Up to `2` glowing `LightseekerLight` guide orbs (`272 B`) gliding along `Marker` paths. |
| **`DailyLightRefreshFx`** (`daily_light_refresh_fx.h`) | `144 B` | `Event` orchestrating the Daily Light Refresh visual burst (`DailyLightRefreshFxFlag`). |
| **`FurBarn`** (`fur_barn.h`) | `24 B` pImpl | `[Dev Build]` shell/strand creature fur (`400 B` `FurInstance`, `32 B` `FurStrandSample`). |
| **`ImposterBarn`** (`imposter.h`) | Pooled (`32` slots) | Renders distant OBB-baked billboard `Imposter`s (`160 B`, `20 B` `ImposterVertex`). |
| **`SnowGlobe`** (`snow_globe.h`) | `560 B` (`Placeable`) | Interactive winter snow globe prop combining model, emitters, and audio. |
| **`TailBarn`** (`tail.h`) | `677,264 B` | Up to `800` circular ribbon tails (`TailNode` `64 B`, `TailRibbon` `768 B`, `TailVertex` `24 B`). |
| **`TrailBarn`** (`trail.h`) | `2,057,488 B` | Up to `128` particle/cape trails across `16,383` nodes (`Trail` `192 B`, `TrailNode` `28 B`, `TrailVertexQuad` `96 B`, `AttachTrail` `96 B`). |
| **`SpriteRenderer`** (`sprite_renderer.h`) | `1,416 B` | Batched 2D/billboarded sprite drawer (`80 B` `SpriteDef`, `24 B` `SpriteVertex`). |
| **`Quad` & `QuadFS`** (`quad.h`) | `1,376 B` / `280 B` | Indexed 4-vertex quad mesh (`24 B`/`28 B` verts) and vertex-less fullscreen compositor quad. |
| **`PersistentLines`** (`persistent_lines.h`) | `12,320 B` | `256`-entry circular debug line buffer (`48 B` per line). |
| **Particle & Shader `Event`s** | `176`–`224 B` | `particle_events.h` (`FloatToEmitterMult`, `SetEmitterMult`, `SetEmitterMultOverTime`) and `set_mesh_shader_param.h` (`SetMeshShaderParam`). |
| **`MarkupRenderBarn` & `MarkupRender`** (`markup_renderer.h`) | `24 B` / `1,376 B` | Renders GPU Terathon Slug text blocks (`FontData` `1,568 B`, `SlugFontRef` `32 B`) plus up to `3` `48 B` `InlineImage` quads. |

---

## 5. `RenderOutline`, `RenderList`, `Compositor` & `VulkanRenderer`

* **`RenderOutline` (`render_outline.h`):** Records an explicit command stream (`RenderOutlineCommand`, `16 B`, opcodes `0..9` in `RenderOutlineCommandType`) defining render targets (`RenderOutlineTarget` including MSAA and ping-pong toggles), passes (`RenderPassArgs` `232 B`, `RenderPassAttachment` `28 B`, `PassDependency` `8 B`), depth/stencil presets (`DepthStencilState` `16 B`), pipeline states (`RenderPipelineState` `56 B`), `RenderOutlineRenderList` buckets (`64 B`), fullscreen `QuadDesc` draws, `ComputeDesc` (`1,352 B`) compute dispatches, and conditional `IfDesc` (`32 B`) branches.
* **`RenderListBatcher` (`render_list.h`):** Evaluates 6-plane `FrustumVolume` (`96 B`) culling across registered `RenderList`s, sorts packets by depth/state, and records `RenderListStats`.
* **`PipelineInstance` (`render_pipeline.h`, `272 B`):** Binds shader handle, compiled pipeline, uniform buffer dirty shadows (`48 B` `PipelineUniformSlot`), external float-pointer overrides (`16 B` `PipelineUniformPtr`), texture/sampler pairs (`24 B` `PipelineTextureSlot`), vertex streams, and SSBO slots.
* **`Compositor` (`compositor.h`, `183,408 B`):** Embeds the `144,208 B` `RenderOutline`, allocates `224 B` `CompositorRenderTarget`s, `48 B` `CompositorRenderPass`es, and `32 B` `CompositorComputePipeline`s, and drives the entire frame (`CreateRenderTargets`, `CreateQuads`, `CreateComputePipelines`, `ResizeComponents`, `ExecRenderList`, `ExecRenderBlock`, bloom/HDR tonemapping, and `TakeScreenshot` / `ProductionScreenshot`).
* **`RendererInterface` & `VulkanRenderer` (`renderer_interface.h`, `renderer_utils.h`, `vulkan_renderer.h`):**
  * `RendererInterface` binds `Renderer` (`VulkanRenderer` `'VLKN'` or `StubRenderer` `'STUB'`), configures `RendererConfiguration` & `RendererDeviceCaps`, and manages `RendererCache` persistence via `Vfs`.
  * `VulkanRenderer` manages triple-buffered `VulkanCommandBuffer` / `VulkanCommandEncoder` rings (`kMaxFramesInFlight = 3`), pipeline caching (`VulkanRendererCache`), and fixed-capacity `RendererSlotPool` / `VulkanPool` managers (`VulkanBuffer` `72 B`, `VulkanTexture` `160 B`, `VulkanSampler` `8 B`, `VulkanRenderPass`, `Pipeline`, `Program`, `VulkanDepthStencilState` `72 B`, `VulkanResourceTable`, and `DescriptorLayout` `96 B` driven by `72 B` `StageReflection`).
