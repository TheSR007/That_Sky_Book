# System 18: Input, Controllers & Touch

`sky_input` (**9 headers** in `include/input/` and **7 implementation files** in `src/input/`, **16 files** total) abstracts multi-platform user input across touchscreens, gamepads, keyboard/mouse, gyro/accelerometer sensors, haptics, and mobile-companion web keyboards. All runtime classes reside in global namespace `::`, with tunables centralized in `include/input/input_tweaks.h`.

> **Mental Model:** *Sky* processes input in four sequential stages:
> 1. **Hardware Capture & Region Tagging (`Input`, `113,376 B` impl):** Buffers up to `16` simultaneous `Touch` points (`1,216 B` each) and runs hit-testing across up to `256` priority-sorted `TouchRegion` shapes (`240 B`) before any menu or character sees them.
> 2. **Gesture Recognition & World Picking (`TouchInput`, `12,752 B`):** Turns raw touches into high-level `Flick`, `Slide`, `Squiggle`, `Hold`, and `Tap` packets and casts 3D screen-space picking rays (`PickResult`) onto avatars, critters, and props.
> 3. **Logical Action Remapping (`ButtonMapping`, `14,648 B` impl):** Decouples physical `TGCButton` inputs from `95` logical `GameButtonId` actions (Supporting 2-frame transient overrides and user JSON bindings).
> 4. **Process Multiplexing (`Controller`, `44,192 B`):** Feeds the shaped input into whichever `ControllerProcess` mode (`StepController` or `DebugController`) owns the frame.

## 1. Raw Input, Touch Capture & Gesture Recognition

```text
+-------------------------------------------------------------------+
|  Input (24B Pimpl -> 113,376B InputImpl)                          |
|  - 16 live Touch slots (1,216 B, 880 B Catmull-Rom History)       |
|  - CaptureRegions (69,648 B, 256 priority-sorted TouchRegions)      |
+-------------------------------------------------------------------+
         |                                      |
         v                                      v
+-------------------------------+   +-------------------------------+
| TouchInput (12,752 bytes)     |   | ButtonMapping (24B ->         |
| Recognizes Flick, Slide,      |   | 14,648B ButtonMappingImpl)    |
| Squiggle, Hold, Tap + Picking |   | 95 GameButtonIds ->           |
+-------------------------------+   | 117 TGCButtons (JSON v2)      |
         |                          +-------------------------------+
         |                                      |
         +------------------+-------------------+
                            |
                            v
+-------------------------------------------------------------------+
|  Controller (44,192 bytes)                                        |
|  16 ControllerData slots multiplexing ControllerProcess modes     |
|  (StepController, DebugController)                                |
+-------------------------------------------------------------------+
```

- **`Input` (`input.h`, 24B Pimpl -> `113,376`-byte `InputImpl`, `ImplStorage`)**:
  - Tracks up to 16 simultaneous `Touch` instances (1,216B each), each maintaining an 880-byte `Touch::History` ring buffer with linear and Catmull-Rom velocity sampling (`Derived`, `GetVel`), ownership tags (`AddTag`, `RemoveTag`, `Disown`), `TGCInputMode`, and `TouchArray` filters.
  - `Input::CaptureRegions` (69,648B) maintains up to 256 priority-sorted `TouchRegion` shapes (240B: screen/world rectangles, circles, OBBs, avatar/limb tight-fit bounds via `LimbFilter`, and collision instances via `CollisionRecord`).
- **`TouchInput` (`touch_input.h`, 12,752 bytes / `0x31D0`)**:
  - Consumes raw touches (`TouchInputTouchSample` / `TouchInputFrameContext`) into up to 16 parallel `m_Gesture` recognizers producing `BaseInput`-headed (`24`B) typed gesture arrays: `Flick` (112B), `Slide` (128B), `Squiggle` (40B), `Hold` (64B), and `Tap` (64B).
  - Performs 3D world-space picking (`GetPickableFromScreenPos` / `PickFromFrame` with `PickOptions`, `PickableType`, `TouchInputPickScene`) returning a `128`B `PickResult`.
- **`TouchVisualizer` (`touch_visualizer.h`, `3,536` bytes)**: Renders active touch trails (`TrailViz` `2,976`B holding `30` x `96`B `TrailSegmentViz` + `80`B `TrailHeadViz` + `48`B `TouchVizParams` / `64`B `TouchVizSprite`) and camera-pinch magnifying glass indicators (`MagnifyingGlassViz` `400`B, `MagnifyingGlassArrowViz` `112`B, `MagnifyingGlassZoomViz` `80`B), with headless `TouchVizRenderOutput` capture.

## 2. `ButtonMapping`, `Controller`, Haptics & `WebRemote`

- **`ButtonMapping` (`button_mapping.h`, 24B Pimpl -> `0x3938` / `14,648`B `ButtonMappingImpl`)**:
  - Maps `95` logical `GameButtonId` actions across 9 groups to `117` hardware `TGCButton` inputs (filtered by `TgcButtonDeviceMask`, decoupled via `ButtonInputState`), supporting user remapping (`MappingEntry`), conflict checks, FNV-1a button schemes, JSON v2 persistence, and `GameInputConfig` (`128` x `20`B `GamepadTutorialAction` descriptors via `FillGamepadTutorialActions`).
- **`Controller` (`controller.h`, 44,192 bytes / `0xACA0`)**: Embeds a 42 KiB (`0xA800`) inline arena, multiplexes up to `kMaxControllers = 16` `ControllerData` slots (48B), and switches active `ControllerProcess` instances (16B virtual base for `StepController` and `DebugController`).
- **`HapticFile` (`haptic_file.h`, 184 bytes)**: `Resource` + `HapticFileRef` loading `.bnvib` / platform haptic patterns from `HapticDefs.lua` via `Vfs` and `Heap`, dispatching playback (`HapticPlaybackRecord`) through `IHapticSink` / `HapticFileRegistry`.
- **`WebRemote` (`web_remote.h`, 24B Pimpl -> `35,464`B `WebRemoteImpl`)**: Pairs a mobile phone browser keyboard to console/PC clients via one-time passcode (OTP) HTTP requests (`/otp/create`, `/otp/revoke`), QR codes, and MQTT (`MqttClient`) incoming `remote/submit` queues (`WebRemoteQueuedMessage`, `4,356`B stride).
