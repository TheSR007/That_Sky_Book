# System 15: Locomotion, Rails & Step Mechanics

`sky_locomotion` (**18 headers** in `include/locomotion/` and **17 implementation files** in `src/locomotion/`, **35 files** total) implements the core player and object movement kernel: Catmull-Rom 3D spline rails, ground step/walk/jump/strafe simulation, wing-flap lift physics, and world traversal regions. All classes reside in global namespace `::`, with tunables centralized in `include/locomotion/locomotion_tweaks.h`.

> **Mental Model:** *Sky*'s movement never feels stiff or robotic because `StepController` (`26,352 B`) runs a **speculative physics + predictive footstep solver** every frame rather than sliding a rigid capsule. Before taking a step or jumping off a ledge, `StepScout` casts lookahead arcs (`JumpSimArc`) over `CollisionGeoBarn`, `StepWalk` / `StepStrafe` blend traction with slope momentum, and `StepMechanics` (`3,552 B`) layers wing-flap lift and cape aerodynamics seamlessly on top. All dependencies on `sky_avatar` and `sky_gameplay` are isolated behind `*ExternalHooks` callback tables so `sky_locomotion` links cleanly in isolation.

## 1. `StepController` & The Step Simulation Pipeline

```text
+---------------+      feeds       +---------------------------------------+
| StepInput /   | ---------------> | StepController (26,352 bytes)         |
| ControlPrefs  |                  | - m_step, m_prevStep (Step states)    |
+---------------+                  | - StepScout (lookahead / slope probe) |
                                   | - StepMechanics (3,552 B @ +0x58C0)   |
                                   +---------------------------------------+
                                              |                 |
                      Ground / Jump / Strafe  |                 | Flight / Hover / Lift
                                              v                 v
                                   +----------------+   +------------------+
                                   | StepWalk /     |   | StepMechanics    |
                                   | StepJump /     |   | Wing Lift, Drag, |
                                   | StepStrafe /   |   | Cooldowns, Glide |
                                   | StepSim        |   +------------------+
                                   +----------------+
                                              |
                                              v
                                   +---------------------------------------+
                                   | StepAnim + UpdateBodyKeyframe         |
                                   +---------------------------------------+
```

- **`StepController` (`step_controller.h`, 26,352 bytes / `0x66F0`)**: Inherits `Object` (`ControllerProcess` interface), embeds `StepAvatarFocus` (`176 B` at `+0x0020`), `StepCameraRef` (`32 B` at `+0x66C0`), and `StepMechanics` (`3,552 B` at `+0x58C0`), and drives each frame via `Update()` -> `UpdateContext()` -> `WalkJumpLiftCtxSetup()`, `UpdateWalk()`, `UpdateJump()`, `UpdatePowerSlide()`, `ApplyFlightPhysicsAndExternalForce()`, and `UpdateBodyKeyframe()` (`StepBodyKeyFrame`, `48 B` `StepCameraInputResult`).
  - Also manages control preferences (`ReadPreferencesFromSystem`, `WritePreferencesToSystem`, `IsProControls`, `IsLeftHanded`) and bridges to `sky_avatar`/`sky_gameplay` through `StepControllerExternalHooks`.
- **`StepMechanics` (`step_mechanics.h`, 3,552 bytes / `0xDE0`)**:
  - Owns wing-flap lift (`StartLift`, `HasEnergyToLift`, `GetLiftCooldownRemaining`, `OnGainedEnergy`), hovering (`IsHovering`), gliding (`UpdateGlide`), aerodynamic drag (`ApplyDrag`), magnet detachment (`m_DetachFromMagnet`), and embedded `192 B` `StepControlButton` + `288 B` `StepControlButtonToggle` states (`ControlButtonAction`).
- **Modular Step Solvers**:
  - `StepInclude` (`step_include.h`): Shared `Step` (`2,896 B`, embedding `272 B` `LocoState`, `496 B` `MoveState`, `64`-slot swing history, and `StepState`), `StepContext` (`1,632 B` packing `WalkSettings` `28 B`, `JumpSettings` `44 B`, `LiftSettings` `24 B`, and `32` x `32 B` `StepPoi` candidates), `StepEvents` (`144 B`), `StepInput` (`288 B`), `StepAutoInput` (`96 B`), `FC_Input` (`64 B`), `ControlPrefs` (`8 B`), `JumpIntention` (`128 B`), `JumpSim` (`176 B`), `JumpSimResult` (`112 B`), `DebugRepeatJump` (`32 B`), `CollisionResult`, and `ScoringMode`.
  - `StepInput` (`step_input.h`): Translates touch/gamepad/screen layout (`StepDeviceDisplayMetrics`, `ControlUIElement`, `ControlUIElementSide`, `StepInputTracker`, `StepDPadRuntime`, `StepFlightInput` `64 B`, `StepDPadOutput` `48 B`, `StepAutoTargetState`) into desired movement velocity and jump intentions.
  - `StepScout` (`step_scout.h`, `13,904 B` / `0x3650`): Embeds `9,488 B` `StepScoutSearch` (`144 B` `ScoutParams`, `64 B` `ScoutSpot` candidates) and `4,384 B` `JumpSimArc` (up to `91` sampled arc points at `0.033333s` steps) to predict ledges, slopes, and safe landings (`ScoutDrawParams` `64 B`).
  - `StepWalk`, `StepJump`, `StepStrafe`, `StepSim`, `StepAnim`, `StepHelpers`: Dedicated modules for footstep placement (`12 B` `SnapOptions`, `StepWalkOtherAvatar`, `StepWalkBonePositions`), jump classification (`20 B` `JumpAnimResult`, `JumpAnimType`, `JumpAnimCategory`, `JumpSpeedType`, `StepLandAnimType`), swimming/carried-frame strafe (`32 B` `StepStrafeCarriedFrame`, `48 B` `StepStrafeSwimState`, `32 B` `StepStrafeParams`), bump recovery (`BumpMoveResult`), audio state (`208 B` `SoundState`, `StepSoundPlayRequest`), and animation cue emission (`StepAnimAvatarState` `64 B`, `StepAnimPlayRequest` `32 B`), decoupled via `*ExternalHooks`.

## 2. Catmull-Rom Spline `Rail`s, Streams, Swings & Traversal

- **`Rail` (`256 B` / `0x100`) & `RailBarn` (`160` max rails, `rail.h`)**:
  - Evaluates 3D Catmull-Rom splines (`evalCatmulRom`) with per-control-point width, height, Z-speed scale, and roll curves (`Evaluate`, `EvaluateTangent`, `EvaluateScale`, `EvaluateRoll`, `GetObbAtPoint`) using SIMD-aligned `16 B` `Vector3` and `ColorPod`.
  - Precomputes a piecewise-linear arc-length table (`8 B` `ArcParamEntry`, 16 sub-steps per point) for constant-speed traversal (`TFromArcLen`, `ClosestTtoPoint`).
- **Rail Consumers & Traversal (`attach_guide_rail.h`, `move_object_along_rail.h`, `stream_rail.h`, `swing.h`, `traversal_data.h`)**:
  - `AttachGuideRail` (`224 B` `Event`) & `AttachGuide` (`1,088 B` `Event`, up to `128` beacons): Bind splines to `GuideRail` pools, jetstream `Wind`s, and `CameraGuide`s.
  - `MoveObjectAlongRail` (`816 B` `Event`, `80 B` `MoveObjectState`, `32 B` `MoveSwayState`, `64`-sample `8 B` `MoveObjectSpeedCurveSample` curve, `MoveObjectRailStepContext`): Moves world platforms, boats, mantas, and puzzle objects along `Rail`s with banking, random sway, and network sync.
  - `StreamRail` (`4,240 B`) & `StreamRailBarn` (`203,552 B`, `48` slots, `stream_rail.h`): Procedural wind/cloud/water ribbon streams (`StreamNoise`, `NoiseMode`, `StreamRibbonPosVertex` `16 B`, `StreamRibbonNormVertex` `4 B`, `StreamRibbonUvVertex` `16 B`, `StreamRailEvalContext`).
  - `Swing` (`1,184 B` `Placeable`, `swing.h`): Interactive two-seat pendulum swing (`SwingSeatModel`, `SwingHeartController` `656 B`, `80 B` `SwingHeartSeat` emitting hearts after `30s` occupancy).
  - `TraversalDataBarn` (`49,792 B` / `0xC280`, `traversal_data.h`): Manages `SlipRegion` (`24 B`), `PlatformingRegion` (`80 B`), `BoostTarget` (`80 B`), `ShowBoostHeight` (`96 B`), `GlideRegion` (`80 B`, `RegionType`), and `24 B` `TraversalData` ground `Material` / `MajorMaterial` surface friction queries.
