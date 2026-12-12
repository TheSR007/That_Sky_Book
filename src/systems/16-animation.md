# System 16: Animation, Rigging & Cloth

`sky_animation` (**15 headers** in `include/animation/` and **14 implementation files** in `src/animation/`, **29 files** total; `test_animation` verified passing) drives skeletal animation playback, multi-layer locomotion blending, procedural secondary motion (spines, skirts, look-at, joints), tweeners/timelines, and real-time position-based cloth physics for capes and banners. All classes reside in global namespace `::`, with tunables centralized in `include/animation/animation_tweaks.h`.

> **Mental Model:** *Sky*'s animation system layers three distinct time-domains on top of a character rig:
> 1. **Keyframe & Sequence Tracks (`AnimationPack`, `AnimationList`, `AnimationController`):** Decompresses quantized `SQT` tracks and blends up to **8 prioritized locomotion layers** (`MovementAnimSet`) plus event-driven action clips (`PlayAnimation`, `OnTapPlayAnim`).
> 2. **Procedural Rigging & Pose Unwrapping (`BodyPoseSolver`, `FloppySpine`, `FollowableJoint`, `LookAt`):** Smooths networked keyframes, trails `"_Sim"` spine joints behind the avatar (`FloppySpine`), constrains tethered handholding (`FollowableJoint`), and turns eyes/heads smoothly toward friends or wind.
> 3. **Real-Time Cloth & Terrain Seam Skirts (`Cloth`, `Skirterator`):** Runs an 8-iteration position-based dynamics cape solver over avatar capsules alongside ear-clipped terrain seam skirts (`SkirtBarn`).

## 1. Animation Assets & Skeletal Blending

```text
+----------------------+     samples SQT      +-----------------------+
| AnimationPack (464B) | -------------------> | AnimationInstance     |
| AnimPackData (.animpack)                    | Active clip playback, |
| Keys + Mirroring     |                      | time, blend weights   |
+----------------------+                      +-----------------------+
                                                         ^
                                                         | weighted by
                                                         |
+----------------------+     6-dir x 6-speed   +-----------------------+
| AnimationList        |     across 8 layers   | AnimationController   |
| Clip IDs & Lookup    | --------------------> | MovementAnimSet[8]    |
+----------------------+                       +-----------------------+
```

- **`AnimationPack` & `AnimPackData` (`animation_pack.h`, 464 B `Resource` / `304` B data)**: Loads `.animpack` binary archives (`AnimPackCompression`, optional LZ4 decompression), storing `48` B `SQT` bone transforms (`QuantizedQuat` `8` B, `QuantizedTrans` `6` B, `KeyedChannelFlag`), spline `56` B `InterpVars`, and automatic left/right mirrored animation generation (`ComputeMirrorInfo`, `MirrorBoneSQT`, `MirrorBoneInfo`).
- **`AnimationInstance` (`animation_instance.h`, `5,392` B / `0x1510`) & `AnimationList` (`animation_list.h`, `122,928` B inside `123,032` B `AnimationManager`)**:
  - `AnimationInstance` embeds a `608` B `AnimationSoundStorage` block (`AnimationSoundHooks` for System 9 decoupling) and manages active `Playhead` clip sampling (`EasingFunction`), looping, crossfading, and additives.
  - `AnimationList` deserializes `Data/Meshes/Bin/AnimationList.dat` into `512` `AnimationFile` (`48` B) entries, `96` B `AnimationMetaData`, `104` B `AnimationSoundEffect` frame cues, `4,528` `AnimationSequence`s (`40` B, `AnimationSequenceList`) with `40` B `AnimationReference`s, `AnimationMap` (`304` B) / `AnimationMapList` (`40` B), `12` B `NameStringTableEntry` hash tables, and `120` B `CompiledAnimationList`.
- **`AnimationController` (`animation_controller.h`, `8,632` B / `0x21B8`)**: Drives procedural locomotion blending across up to **8 prioritized `MovementAnimSet` layers** (`1,040` B each: `Default`, `Nervous`, `Wind`, `Water`, `Weak`, `Crawl`, etc.). Each layer holds up to 6 speed-tiered `MovementAnimDef` (`152` B) entries with 12 `MoveAnimSlot` / `MoveDirSlot` directional blends (`Move`, `MoveUp`, `MoveDown`, `MoveLeft`, `MoveRight`, `MoveBack`), variation crossfades, stride-normalized playback speed, and `SmoothedDir` slope/yaw filtering.
- **`PlayAnimation`, `OnTapPlayAnim`, `Timeline`, `Tweener` (`play_animation.h`, `on_tap_play_anim.h`, `timeline.h`, `tweener.h`)**:
  - `PlayAnimation` (`160` B `Event`) triggers clips/sequences on `LevelMesh` targets linked to `24` B `Float` speed/progress nodes (`PlayAnimationModelHooks`).
  - `OnTapPlayAnim` (`528` B `Event`), `OnScreenCameraButton` (`56` B `Event`), and `StopGrinding` (`80` B `Event`) power bench/seat prompts and synchronized animations (`OnTapPlayAnimContext` / `Callbacks`).
  - `TimelineBarn` (`4,358,208` B `Module` owning up to `512` `8,512` B `Timeline` instances with `24` B `TimelineNode` triggers, `TimelineType`, `FadeType`, `TimelineFlag`, `TimelineRuntimeCallbacks`) orchestrates cutscenes and screen fades.
  - `Tweener` (`1,664` B `Event`) interpolates `256` B `TweenTarget` spatial translations and up to 3 `80` B `TweenShaderParamTarget` shader uniforms (`TweenControlMode`, quintic smoothstep, `TweenerAudioCallbacks`).

## 2. Secondary Rigging & Position-Based `Cloth`

- **`Cloth` (`cloth.h`, `96` B)**: Simulates *Sky*'s signature flowing capes, scarves, and world banners over a `304` B `MeshLod` (`16` B `MeshPos` with mobility weight, `4` B `MeshNorm`) in 4 steps per `Cloth::Update`:
  1. **Broadphase (`FindCollidingObjects`)**: Scans all 59 `Avatar` slots within `4.0f` of the cloth world AABB, generating up to `3,776` (`59 * 64`) collision spheres clamped to `kClothSphereMinRadius` (`0.222f`).
  2. **Integration (`Integrate`)**: Applies `wind * dt * weight` and blends predicted positions toward skinned vertices (`weight = 0` pins vertices to the mesh).
  3. **8-Iteration Solver**: Alternates `SolveCollision` (radial sphere push-out) and `SolveConstraints` (Jakobsen square-root-free distance relaxation over sorted `12` B structural/bending `ClothLink`s).
  4. **Velocity & Normal Writeback**: Updates velocities from displacement/`dt` and recomputes signed 8-bit `MeshNorm` normals.
- **Procedural Rigging & Seam Skirts (`body.h`, `floppy_spine.h`, `followable_joint.h`, `look_at.h`, `skirterator.h`)**:
  - `BodyPoseSolver` (`body.h`) buffers 30 `176` B `BodyPoseKeyFrame`s with 3.0-second modular timestamp unwrapping and world-space interpolation.
  - `FloppySpine` (`80` B solver over `48` B `FloppySpineNode` `"_Sim"` bone chains with 128-entry position/up trail buffers and `FloppySpineCaptureHooks`).
  - `FollowableJoint` (`320` B) enforces `12` B `DistanceConstraint` and `32` B `AngleConstraint` spring tethers for handholding/carrying.
  - `LookAt` (`112` B `Event`) & `ProjectBeam` (`96` B `Event`) drive gaze tracking and beam anchoring via `LookAtTransformCallbacks`.
  - `SkirtBarn` (`skirterator.h`, `48,816` B) computes terrain-to-mesh seam intersection skirts (`144` B `SkirtIntersectionSegment` / `SkirtIntersectionTri`, `3,232` B `SkirtChainsTri`, `32` B `SkirtPolygon`, `1,064` B `SkirtWeldData` spatial hash welding, `52` B `SkirtChunk`, `36` B `SkirtVertex`, `544` B `SkirtVertexRenderSparse`).
