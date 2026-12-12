# System 9: Audio & Sound (FMOD Studio)

`sky_audio` (**30 headers** in `include/audio/` and **28 implementation files** in `src/audio/`, **58 files** total) powers all sound playback, spatial acoustics, interactive music instruments, karaoke tracking, and—due to *Sky*'s original source-tree layout—global atmospheric lighting (`Ambience`).

> **Mental Model:** `sky_audio` separates **game-side intent** from **DSP execution** cleanly:
> * Game events (`PlaySound2D`, `PlayMusic`, `SoundEmitter`, `AnimationSound`, `MusicSequencerBarn`) talk to `SoundManager` (`46,736 B`) using lightweight `SoundSettings` (`128 B`) and `EventParameters` (`248 B`).
> * `SoundManager` delegates to `SoundSystemInterface`, which binds either `FmodStudioSoundSystem` (`'FMST'`, `1,433,472 B`) or a headless `StubSoundSystem` (`'STUB'`) without ever leaking FMOD SDK headers into gameplay code.
> * Acoustic probing (`AmbientSoundSystem` + `SoundProbeJob` + `ReverbSystem`) continuously samples the 3D level geometry around the listener so caves echo and open skies breathe automatically.

All runtime classes and enums live in global namespace `::` (with FMOD glue helpers and `tweaks::*` in `include/audio/audio_tweaks.h`).

---

## 1. Layered Audio Stack & Backend Abstraction

```text
+-----------------------------------------------------------------------------+
|                         SoundManager (46,736 B)                             |
|  - SoundDefs / SoundBank discovery from ResourceBundleBarn                  |
|  - Listener pose/velocity tracking + SoundManagerStats (80B @ +0xB640)      |
|  - Embedded AmbientSoundSystem (45,696B @ +0x0380) & ReverbSystem (+0x9550) |
+------------------------------------+----------------------------------------+
                                     | SoundSystemInterface (FourCC: 'FMST' / 'STUB')
                                     v
+-----------------------------------------------------------------------------+
|                FmodStudioSoundSystem (1,433,472 B / 0x15DF80)               |
|  - 3,100-slot FmodStudioSoundResourcePool (1,016,816 B, O(log N) lookup)    |
|  - 1,024-slot FmodStudioSoundInstanceList (376,832 B, lock-free live/free)  |
|  - 18 MixChannelSettings buses + 5 User VCAs + 16 SoundGroup fade slots     |
|  - FmodStudioFileSystem (.bank I/O via SystemIO) + SoundMemoryTracker (24B) |
+-----------------------------------------------------------------------------+
```

### Core Interface & Settings (`sound_system_interface.h`)
* **`SoundSystem` & `SoundSystemInterface`:** Abstract backend interface identified by FourCC (`'FMST'` = `0x54534D46` for FMOD Studio, `'STUB'` = `0x42555453` for headless tests, legacy `'FMOD'`). Initializes/shuts down cleanly across hot-reloads via a `56 B` `SoundSystemCallbacks` table (log/crash/mem hooks).
* **`SoundSettings` (`128 B`):** Dirty-bitmask configuration object (volume, pitch, 3D position, rolloff curve `SoundRolloff`, min/max attenuation distance, spatial spread, Doppler). Merged cleanly into active voices on change.
* **`EventParameters` (`248 B`) & Global/Local Enums:** Maps `48` fixed slots of `EventParameterEnum` (`0`, `45..203`), `GlobalEventParameterEnum` (`0..44`), `GlobalSoundParameter`, `MixChannel`, and `UserMixChannel`.

---

## 2. FMOD Studio Backend & Voice Pipeline

Every `.bank` load, resource lookup, voice instance, DSP parameter, and timeline callback runs without per-frame heap allocations inside fixed pools:

| Component | Size / Capacity | Purpose |
| :--- | :---: | :--- |
| **`FmodStudioFile`** (`fmod_studio_file.h`) & `FmodStudioFileRef` | `184 B` | Asset descriptor for `.bank` files across `FmodStudioPlatform` targets; `FmodFile` (`152 B`, `fmod_file.h`) preserves legacy `.fsb`/`.fev` metadata. |
| **`FmodStudioFileSystem`** (`fmod_studio_file_system.h`) | `224 B` UserData | Implements FMOD open/close/read/seek callbacks over `SystemIO` (`FmodStudioAsyncLoadingBank`, `72 B`, up to `128` async banks). |
| **`FmodStudioSoundResource` & Pool** (`fmod_studio_sound_resource*.h`) | `320 B` x `3,100` (`1,016,816 B`) | Wraps `FMOD::Studio::EventDescription*`, RequiredState preloading, spatial/oneshot flags, `0..15` parameter slots, and binary-search lookup by lowercase name. |
| **`FmodStudioSoundInstance` & List** (`fmod_studio_sound_instance*.h`) | `368 B` x `1,024` (`376,832 B`) | Lock-free intrusive live/free pool (`SoundInstance` interface) with 7-state atomic lifecycle (`0..6`), `72 B` `FmodStudioEventParameters` cache, and `708 B` `EventParameterInfo` snapshot. |
| **`FmodStudioDSPSpatializer`** (`fmod_studio_dsp_spatializer.h`) | Inline helper | Caches per-voice `FMOD::ChannelGroup*` and `FMOD_DSP_TYPE_PAN` DSP to override 3D pan blend (`set3DLevel`), stereo spread, and attenuation curves at runtime. |
| **`FmodStudioMixChannelSettings`** (`fmod_studio_mix_channel_settings.h`) | 18 buses + 5 VCAs (`96 B`) | Smooth volume fades, `FMOD_DSP_TYPE_MULTIBAND_EQ` low-pass filter sweeps, mute ramping, lock-free `16 B` `MixChannelMeterData`, `56 B` 8-channel `AudioOutBiquadFilter`, and `1,128 B` `AudioOutPluginState` RMS metering. |
| **`FmodStudioSimpleVirtualUtils`** (`fmod_studio_simple_virtual_utils.h`) | Stateless | Evaluates `tgc_only_play_in_range` & `tgc_retry_play_on_stolen` FMOD user properties for virtual voice culling. |
| **Timeline Synchronization Trio** | `64 B` / `32 B` / `720 B` | `FmodStudioAccurateSeeker` (`64 B`, smoothed playback error tracking), `FmodStudioBeatTracker` (`32 B`, `24 B` beat properties), and `FmodStudioMarkerTracker` (`720 B`, `324 B` 8-slot `FmodStudioSyncPointBuffer`, `MarkerHapticEmote`). |
| **`SoundMemoryTracker` & Report** (`sound_memory_tracker.h`, `sound_mem_report.h`) | `24 B` | Periodic FMOD memory budget watchdog and rate-limited `Analytics::DebugTrace` reporter (`SoundMemReportHooks`). |

---

## 3. World Emitters, Acoustics (`AmbientSound` & `Reverb`) & Script Events

* **`SoundManager` (`sound.h`, `46,736 B`) & `SystemSound` (`system_sound.h`, `184 B`):**
  * Discovers and loads all `.bank` files inside loaded resource bundles (`SoundBank`), tracks active listener pose/velocity, translates sound parameters, and records `80 B` `SoundManagerStats`.
  * `SystemSound` loads boot and UI feedback cues (`Data/Audio/System/` via `SystemSoundDefs.lua`).
* **`SoundEmitterBarn` (`122,912 B`) & `SoundEmitter` (`480 B`, `sound_emitter.h`):** Pre-allocates `256` level-placed emitters supporting point sources, oriented bounding boxes (`obbs` clump), and `Rail` splines sampled at `64` arc-length points (`kRailSampleCount = 64`), driving up to two live FMOD parameters and firing an `onFinish` trigger when done.
* **`AnimationSound` (`animation_sound.h`, `608 B`):** Embedded inside `AnimationInstance` (`+0x04B0`), tracking up to `4` simultaneous animation-notified one-shots with bone attachment and per-voice parameter smoothing.
* **`AmbientSoundSystem` (`ambient_sound.h`, `45,696 B`):**
  * Embedded at `SoundManager + 0x0380`. Dispatches `SoundProbeJob` (`20,544 B`) onto `JobBarn`, casting `16` Hammersley-sphere acoustic rays per tick into a `256`-sample ring buffer to inspect surrounding `SoundMaterial` / `MajorMaterial` surfaces and fade automated ambient loops.
* **`ReverbSystem` (`8,328 B`) & `ReverbRegion` (`128 B`, `reverb.h`):**
  * Embedded inside `AmbientSoundSystem + 0x91D0` (`SoundManager + 0x9550`).
  * Blends dynamic geometry acoustics from `ReverbDetectorJob` (`16,496 B`) with designer-placed `ReverbRegion` volumes (`52 B` `ReverbProperties` with 13 overrideable fields and `fadeTime`) and headphone device compensation (`DeviceBasedMixing`).
* **Level Audio `Event` Nodes (`play_sound.h`, `play_music_stinger.h`):**
  * `play_sound.h` provides **14 scriptable `Event` classes** routed through `PlaySoundServices`: `PlayMusic` (`128 B`), `PlaySound2D` (`120 B`), `PlaySound3D` (`152 B`, modeling `343.2 m/s` speed-of-sound propagation delay), `PlaySoundOnBeat` (`448 B`), `ShuffleSounds2D` (`304 B`, 5-cue non-repeating shuffle), `OnMusicOutro` (`64 B`), `AvatarAirtimeEffectFloat` (`72 B`), `SetGlobalEventParameter` (`104 B`), `SetMixChannelLowpassFreq` (`64 B`), `SetMixChannelVolume` (`64 B`), `SetMixChannelVolumeFloat` (`64 B`), `SetMusicVolume` (`56 B`), `SetSoundParameter` (`120 B`), and `SetSoundParameterVelocity` (`96 B`).
  * `PlayMusicStinger` (`136 B`, `play_music_stinger.h`) fires beat/bar-aligned stingers (`QuantizationType`: note/bar subdivisions) and enables an `OnTriggered` `Clump` on the exact quantized boundary.

---

## 4. Musical Gameplay: `Arpeggiator`, `MusicSequencer` & `SheetMusicKaraoke`

*Sky* turns audio synchronization directly into cooperative gameplay:

1. **`MusicGen` & `Arpeggiator` (`music_gen.h`, `160 B`):** Parses symbolic note names (`NoteNameToSemitone`) and chord formulas (`ChordSymbolToNotes`) across `InstrumentId` families (`0` = plucked/keys, `1` = bowed/bass, `2` = percussion, `3` = wind/brass), stepping `ArpPattern` (`kUp`/`kDown`) subdivisions synced to active FMOD beat callbacks.
2. **`MusicSequencerBarn` (`music_sequencer.h`, `131,632 B`):** Runs up to `8` cached collaborative loop stations (`MusicSequencerTable`, `16,424 B` each = `+0x28` header + `4` tracks x `16` beats x `8` pitch rows x `32 B` `MusicSequencerBlock`). Handles beat-locked note triggering, polyphony note-budget throttling, distance attenuation, conflict resolution (`m_beatsUntilUnlock <= 16`), and three wire RPCs:
   * `MusicSequencerRequestRpc` (`48 B`) — request full grid sync
   * `MusicSequencerRpc` (`64 B`) — single note toggle
   * `MusicSequencerBulkRpc` (`256 B`) — 8-beat half-bar bitmask + packed player ownership nibbles
3. **`SheetMusicKaraokeAudio` (`sheet_music_karaoke.h`):** Powers Sky's rhythm-game sheet music & concert karaoke mode (4 instrument tracks x 256-slot SPSC `KaraokeTrackRing` `3,080 B` packed with `12 B` `KaraokeTrackEntry` notes, plus a 128-entry `KaraokeHistoryRing` `1,544 B`). Consumes `FmodStudioMarkerTracker` `'s'`/`'r'` sync points with `3000ms` lookahead, supports slow-motion practice speed (`playbackSpeed < 1.0f`), optional `SocialRecorder` playback sync (`KaraokeSocialRecorderState`), extended octave remaps, and timing-window scoring (`Great`/`Good`/`Bad`).

---

## 5. `Ambience` — Global Sky, Fog & SH Probe Baking (`ambience.h`)

For historical codebase reasons, `Ambience` (`498,816 B` / `0x79C80`, `alignof == 64`) lives inside `audio/` alongside `AmbientSoundSystem`. Rather than audio, it computes *Sky*'s signature atmospheric visuals in worker jobs on `JobBarn`:
* Interpolates world `Environment` sky/fog LUT gradients and `Ocean`/`PointLightBarn` scattering parameters.
* Bakes real-time **Spherical Harmonic (SH) irradiance probes** via `ProbeWorkspace` (`InitializationJob`, `RayCastJob` against `CollisionGeoBarn`, `FinalizationJob`, `AverageProbeLuminance`, `CubeToRay`).
* Updates multi-threaded volumetric cloud puff lighting via `PuffWorkspace` (`PuffJob`).
