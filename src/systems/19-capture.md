# System 19: Media, Capture & Replay

`sky_capture` (**6 headers** in `include/capture/` and **5 implementation files** in `src/capture/`, **11 files** total) powers deterministic gameplay capture and replay, social "Shared Memory" performance recording/playback, automated `.replay` camera/sequence drivers, screenshot encoding pipelines, and the in-game screen-video recorder HUD. All classes reside in global namespace `::`, with tunables centralized in `include/capture/capture_tweaks.h`.

> **Mental Model:** `sky_capture` covers **four distinct ways the engine records and exports what happens in *Sky***:
> 1. **Deterministic Input/Frame Tape (`GameCaptureBarn`, `93,848 B`):** Records exact per-frame `dt`, RNG seeds, level switches, debug camera tracks, and 18 named binary subsystem channels so bugs or automated runs can be replayed deterministically down to the frame.
> 2. **NPC / Shared Memory Performance (`RecorderPlayer`, `345,984 B`):** Captures human actions semantically (transforms + 11 typed streams like notes, emotes, props, shouts, chat) into JSON for spirit replays and player Shared Memories.
> 3. **Level-Scripted Replays (`Replay`, `96 B` `Event`):** Drives `ReplayBarn` cutscenes and NPC visibility from level scripts.
> 4. **Still Image & Video Export (`Screenshot` / `TextureSaver`, `UIVideoRecorder` `96 B`):** Saves PNG/JPEG screenshots off-thread via `JobBarn` and manages native OS screen-video recording UI.

---

## 1. Architecture Overview

```text
+-----------------------------------------------------------------------------+
|                         System 19: sky_capture                              |
|                                                                             |
|  +---------------------------------+   +----------------------------------+ |
|  | GameCaptureBarn (93,848 B)      |   | RecorderPlayer (345,984 B)       | |
|  | - Deterministic v3 tape stream  |   | - 350 x 240B RecordedAvatarState | |
|  | - GameCaptureHeader (v3), RNG   |   | - 11 JSON event streams (shts,   | |
|  | - 18 CustomData channels (40B)  |   |   nts, anms, ofts, chat, emo,    | |
|  | - DebugCam & frame callbacks    |   |   plac, flam, placs, placa, photo| |
|  +---------------------------------+   +----------------------------------+ |
|                                                                             |
|  +---------------------------------+   +----------------------------------+ |
|  | Replay (96 B, Event)            |   | Screenshot & UIVideoRecorder     | |
|  | - Preloads/plays .replay assets |   | - TextureSaver + 216B SaveTexJob | |
|  | - Loops, startTime, hideNpc0..7 |   | - 24B StbWriteContext PNG/JPEG   | |
|  | - Syncs via ReplayPlaybackSync  |   | - UIVideoRecorder (96B, 100MiB+) | |
|  +---------------------------------+   +----------------------------------+ |
+-----------------------------------------------------------------------------+
```

---

## 2. Deterministic Engine Capture & `Replay`

* **`GameCaptureBarn` (`game_capture.h`, `93,848 B`, `alignof == 8`):**
  * Records and replays deterministic engine sessions (`GameCaptureHeader` `v3`), synchronizing frame delta times, RNG states, level transitions, camera overrides, `FrameCallbackEntry` hooks, `CaptureCmd` (`CmdType`) commands, and up to **18 named subsystem custom data channels** (`GameCaptureCustomDataSetting` `40 B`, `GameCaptureCustomWriteMode`, `CustomDataEntry`) so subsystems can inject and replay arbitrary per-frame state.
* **`Replay` (`replay.h`, `96 B`, inheriting `48 B` `Event`):**
  * Level-scripted event driving `.replay` asset playback on `ReplayBarn`. On `Initialize()`, preloads `replayName` (skipping if not main client or if `replayName == "RetailDemoSunsetDownhill"`); supports looping, custom `startTime`, hiding up to 8 NPCs (`hideNpc0`..`hideNpc7`), tweak abort (`tweaks::Replay`), and decoupled test execution via `ReplayPlaybackSync`.

---

## 3. Social Performance Capture (`RecorderPlayer`)

* **`RecorderPlayer` (`recorder_player.h`, `345,984 B`, `alignof == 16`):**
  * Powers Shared Memories and scripted NPC performance recordings by capturing both continuous motion (up to `350` `RecordedAvatarState` `240 B` snapshots containing transform, velocity, and animation blend state under key `"sts"`) and **11 discrete timestamped event streams** (`RecordedEventStreamBase` `48 B` header + `24 B` `RecordedEventBase` items) serialized via `RecorderJsonValue`:
    * `"shts"` — `RecordedShoutEvent` (`32 B`)
    * `"nts"` — `RecordedNoteEvent` (`32 B`, instrument notes)
    * `"anms"` — `RecordedAnimTriggerEvent` (`40 B`)
    * `"ofts"` — `RecordedOutfitEvent` (`112 B`, packing `84 B` `RecordedOutfitPayload`)
    * `"chat"` — `RecordedChatEvent` (`408 B`)
    * `"emo"` — `RecordedEmoteEvent` (`40 B`)
    * `"plac"` / `"placs"` / `"placa"` — `RecordedPlaceableEvent` (`176 B`), `RecordedPlaceableStateEvent` (`32 B`), `RecordedPlaceableActionEvent` (`112 B`)
    * `"flam"` — `RecordedFlameEvent` (`32 B`)
    * `"photo"` — `RecordedPhotoEvent` (`80 B`)

---

## 4. Screenshots (`TextureSaver`) & Video Recording (`UIVideoRecorder`)

* **`Screenshot` & `TextureSaver` (`screenshot.h`):**
  * `Screenshot` computes shareable and multi-tile `"production"` screenshot dimensions (`GetShareableResolution`, `GetShareableHeapMemRequired`, `GetProductionResolutions`) against `ScreenshotDeviceInfo` memory budgets.
  * `TextureSaver::SaveTexture` accepts uncompressed `ScreenshotTexelFormat` buffers (compressed block formats assert), encodes PNG or JPEG (`TextureSaverImageFormat`) via `stb_image_write` into a growable `24 B` `StbWriteContext` on an asynchronous `216 B` `SaveTextureJob` (`JobBarn`), and dispatches the encoded bytes according to `TextureSaveFlags` through `TextureSaveCallbacks` (`SystemUI` / `Vfs`).
* **`UIVideoRecorder` (`ui_video_recorder.h`, `96 B`, `alignof == 8`):**
  * Drives the in-game screen-video capture HUD button: manages opacity fading, tap-to-start/stop handling, minimum free storage checks (`100 MiB` / `0x6400000` bytes), maximum recording duration (`kMaxVideoRecordSeconds`), `0.9s` post-stop gold completion flash, and asynchronous export of `screenrecording.mp4`.
