# Changelog

## [2.1.0] - 2026-12-30

Stable release of the firmware tested in v2.1.0-beta.2. Changes below are
relative to v2.0.0.

### Audio

- Move HTTP music, Assist replies and embedded sounds to ESPHome's
  `speaker_source` and `media_source`. The existing media player keeps separate
  music and announcement pipelines, so replies and chimes can still duck music.
- Add encrypted Sendspin playback to the same player, with a temporary pairing
  code and confirm/cancel controls in Home Assistant. The remembered **Sendspin
  Unpaired Access** switch is on by default. Turn it off after pairing to limit
  playback to paired servers.
- Keep mute active when changing volume. A volume of zero is silent even when
  a minimum playback volume is configured.
- Update to Audio Stack v2026.12.0 with ESP-SR 2.6.0, ESP-DL 3.3.15, GMF AI
  Audio 1.1.2 and Audio Effects 1.4.4. The update includes upstream fixes for
  playback stop and restart, partial writes, DMA completion and writes crossing
  playback sessions. It also brings direct AFE callbacks and asynchronous
  codec and I²S startup.
- Set the onboard microphones to 34.5 dB analog gain after checking headroom
  with loud speech and full-volume playback. The playback reference stays at
  30 dB.

### Controls and tools

- Add **Night mode** with its own ring brightness. It suppresses wake and
  ready chimes and keeps replies, music and timer sounds audible. The
  **Timer countdown on ring** switch hides countdown lighting while leaving
  timers and ringing active. Both controls were inspired by Michał Zaniewicz's
  firmware.
- Document Home Assistant 2026.12 timer lists for viewing and controlling
  satellite timers. Add optional multistage WAV capture, live analog-gain
  controls and memory and CPU diagnostics.
- Give Stable and Beta separate install buttons, downloads and versioned
  guides in the browser installer.

### Upgrading

- If you use Sendspin, update Music Assistant to **2.10.7 or 2.11.0b4 or
  newer** before updating the board.
- Release builds use ESPHome 2026.11.3. This includes the upstream ESP-IDF
  [TLS handshake watchdog fix](https://github.com/esphome/esphome/pull/23047)
  and the Device Builder security update. Source builds require ESPHome
  2026.11.0 or newer.
- To move from a v2.1.0 beta to stable, enable **Stable firmware** and disable
  **Beta firmware**. The Beta channel offers v2.2.0-beta.1.

## [2.1.0-beta.2] - 2026-12-14

- Require ESPHome 2026.11.0 and build releases with 2026.11.3, which includes
  the Device Builder security update.
- Update Audio Stack to v2026.12.0. It uses ESP-SR 2.6.0, ESP-DL 3.3.15,
  official GMF AI Audio 1.1.2 and Audio Effects 1.4.4. Remove our older
  ESP-SR override.
- Adopt encrypted Sendspin 0.9.3 connections. Music Assistant must be updated
  to 2.10.7 or 2.11.0b4 or newer before upgrading the board.
- Add a temporary Sendspin Pairing Code sensor and confirm/cancel buttons.
- Add a remembered Sendspin Unpaired Access switch, enabled by default.
  Turning it off restricts playback to paired servers while allowing new
  servers to pair.
- Keep media-player mute active when volume changes. A requested volume of
  zero is silent, including when a minimum playback volume is configured.
- Include upstream audio stop/restart and partial-write fixes, direct AFE
  manager callbacks, asynchronous codec/I²S startup and fixes for DMA
  completion and writes crossing playback sessions.
- Document Home Assistant 2026.12 timer lists for viewing and controlling
  satellite timers from dashboards and automations.
- Add optional diagnostic packages for bounded multistage WAV capture and
  live microphone/reference analog gain controls. Normal firmware keeps its
  fixed gains and separate dual-microphone AFE/BSS inputs.
- Raise the default ES7210 microphone gain to 34.5 dB after measuring raw
  microphone headroom during loud speech and full-volume playback. The
  playback reference stays at 30 dB.

## [2.1.0-beta.1] - 2026-10-16

This beta tests the audio-source migration, Sendspin playback and new LED
controls. v2.0.0 remains the stable release.

- Add a remembered **Night mode** switch and separate night ring brightness.
  Dim status, volume and privacy feedback; suppress wake and ready chimes
  without changing their saved switches. Replies and ringing remain audible.
- Add a remembered **Timer countdown on ring** switch, enabled by default.
  Turning it off hides the countdown while retaining ringing, Assist,
  connectivity and microphone-privacy feedback.
- Add separate Stable and Beta choices to the browser installer. Each has its
  own version, factory image, release notes, editable source YAML and
  documentation for that release tag. Update the installer screenshot.
- Require ESPHome 2026.9.1 and use it for release builds.
- Migrate HTTP music, Assist replies and embedded sounds to `speaker_source`
  with separate `media_source` instances. Preserve player identity, mono FLAC
  preferences, volume mapping, ducking, sound priority and timer repeat delay.
- Use default HTTP source buffers and ESPHome-selected Wi-Fi driver tuning.
- Add experimental Sendspin music playback to the existing media player,
  alongside HTTP playback and local/HTTP announcements. Allow Sendspin to
  select ESPHome's high-performance lwIP and Wi-Fi defaults.
- Add opt-in memory and CPU/task diagnostics plus a serial-log resource
  summary tool and a repeatable baseline/comparison procedure.

Night mode and timer-countdown visibility were inspired by
[Michał Zaniewicz's firmware](https://github.com/MichalZaniewicz/esphome-waveshare-esp32-s3-audio-va)
and adapted to this project's LED state machine.

Sendspin remains experimental. The ESPHome 2026.9.1 client uses legacy,
unencrypted transport and requires Music Assistant's **Allow legacy clients**
compatibility setting. It does not support encrypted pairing. When Music
Assistant combines Home Assistant and Sendspin into one player, select
**Sendspin** as its preferred output protocol and verify it in Audio Pipeline.

## [2.0.0] - 2026-10-12

First stable release of the 48 kHz firmware for the
Waveshare ESP32-S3-AUDIO-Board. This entry summarizes the changes since v1.1.0
across the v2 beta series. The individual beta entries follow below.

The firmware runs as a Home Assistant Assist satellite with on-device wake
words and dual-microphone echo cancellation. It also supports music,
announcements and voice timers, with physical controls and a configurable
seven-LED status ring. Home Assistant handles the Assist pipeline, including
speech recognition and spoken replies.

### Added

- Precompiled browser installation, USB Wi-Fi provisioning and managed Stable
  and Beta OTA update channels. The universal image uses MAC-suffixed names
  for multiple devices.
- The complete editable `waveshare-va.yaml` as a release attachment and through
  ESPHome Device Builder's Take control flow. Users can build from source
  to customize the configuration or add diagnostics.
- Hey Mycroft as a fourth wake-word option alongside OK Nabu, Hey Jarvis and
  Alexa. All four models are available; OK Nabu is enabled by default on a
  fresh installation.
- A Least sensitive wake-word preset and optional per-model custom cutoffs.
  Each model has its own preset thresholds. Reproducible negative and synthetic
  positive benchmarks document the tradeoff between false activations and recall.
  Custom cutoffs are limited to `1/255` through `254/255`.
- A microphone privacy control on the Boot button. Mute survives reboot,
  supplies silence to every microphone consumer and shows a dim red reminder.
- A blue volume-level display and a violet countdown showing the closest
  active voice timer on the seven-LED ring.
- Home Assistant `start_ringing` and `stop_ringing` actions so scheduled
  automations can use the local timer sound, ducking and ring feedback.
- Separate diagnostic controls for echo cancellation and full AFE bypass,
  plus opt-in raw TDM and AFE runtime diagnostic packages.
- Versioned installation, usage, troubleshooting, hardware and wake-word
  validation guides, issue forms and automated release-packaging checks.

### Changed

- Physical bus and speaker playback increase from 16 kHz to 48 kHz, using
  four 16-bit TDM slots. Both microphones and the synchronized analog playback
  reference are converted to 16 kHz for Espressif's speech front end,
  Micro Wake Word and Home Assistant.
- Sparse RX/TX DMA transfers only the required slots while preserving the
  physical four-slot frame. Non-DMA audio-stack buffers, AFE feed/fetch buffers
  and media-decoder task stacks use PSRAM. Audio-stack, mixer, resampler and
  wake-word task stacks use their default internal-RAM placement.
- The dual-microphone speech path uses local AEC and Speech Enhancement/BSS,
  followed by post-AFE AGC. The microphones and playback reference use
  the same hardware gain. The live microphone-gain control applies after
  processing.
- Key 2 now stops ringing, an active Assist session or an announcement before
  falling back to music play/pause or manual Assist start. Key 1 and Key 3
  change volume in 5% steps.
- Capture timing follows actual wake-chime playback, allowing capture to start
  during the chime's quiet tail.
- Pin Audio Stack v2026.10.2 and ESP-SR 2.5.5. Sound assets and wake-word/VAD
  models also use pinned revisions. The release build uses ESPHome 2026.9.0.

### Fixed

- Restore microphone privacy mute reliably across reboot.
- Keep timer entities synchronized when timers finish, change or are cancelled,
  including promotion of the next active timer.
- Avoid rebooting solely because Home Assistant's API is unavailable.

### Compatibility and upgrades

- Source builds require ESPHome 2026.9.0 or newer and the ESP-IDF framework.
  Precompiled installations need no local ESPHome build host.
- The old `base/core.yaml` package layout is replaced by the complete
  `waveshare-va.yaml`. Users with v1.x source configurations need to migrate
  to the new file; changing the package tag alone will not work.
- Remove the local daily-alarm scheduler, timezone configuration and related
  actions. Use Home Assistant scheduling with `start_ringing` and
  `stop_ringing` instead. Voice timers remain supported.
- Remove the manual amplifier switch, diagnostic microphone-stop switch and
  always-on TDM level sensors from normal use. The firmware controls amplifier
  power automatically. Diagnostic packages provide detailed audio instrumentation.
- Precompiled beta installations can receive v2.0.0 through their existing Beta
  firmware entity. This release updates both the Stable and Beta manifests;
  use only one update channel at a time.

---

## [2.0.0-beta.5] - 2026-10-09

Fifth public beta of the 48 kHz dual-microphone firmware. This release adds a
stricter wake-word preset for noisy rooms, per-model manual tuning and the
benchmarks used to choose and document those thresholds.

### Added

- A **Least sensitive** preset for Okay Nabu, Hey Jarvis, Alexa and Hey
  Mycroft. Each model uses its own cutoff.
- Disabled-by-default probability-cutoff entities for manual per-device tuning.
  Changing one selects the new **Custom** sensitivity mode; selecting a normal
  preset restores all four measured values.
- Reproducible wake-word benchmarks covering all 35 DiPCo far-field channels
  and a speaker-disjoint synthetic positive corpus. The repository includes the
  scripts, pinned manifests, machine-readable results and a guide explaining
  how the cutoffs were selected.
- The complete editable `waveshare-va.yaml` as a release attachment for users
  who prefer to build or modify the firmware themselves.

### Changed

- Update the pinned dependency to
  [ESPHome Audio Stack v2026.10.2](https://github.com/n-IA-hane/esphome-audio-stack/releases/tag/v2026.10.2),
  replacing the development revision used by beta.4. The upstream 10.1 and
  10.2 updates send processed AFE samples directly from the fetch task to the
  output FIFO, removing an extra handoff before wake-word and Assist consumers,
  add on-demand runtime diagnostics, test failure cleanup and retries, and
  prevent a failed reopen from exposing a stale codec layout.
  Audio Stack is authored and maintained by
  [n-IA-hane](https://github.com/n-IA-hane). Its 2026.10.0 release also credits
  my earlier sparse-TDM proposal, measurements and hardware testing.
- Add measured VAD-gated false-accept rates to every built-in sensitivity
  preset. The existing Slightly, Moderately and Very sensitive cutoffs are
  unchanged.

---

## [2.0.0-beta.4] - 2026-09-24

Fourth public beta of the 48 kHz dual-microphone firmware. This release fixes
the ESP-SR dependency regression that could make a fresh source build exhaust
internal RAM, and pins the validated dependency set for reproducible builds.

### Added

- Dedicated GitHub issue forms for bug reports, beta results and feature
  requests.
- Repository validation for YAML structure and release-channel packaging.

### Changed

- Pin ESP-SR 2.5.5. Espressif withdrew 2.5.4 after fixing its NSNet3 memory
  handling and reducing the linked binary size in 2.5.5.
- Update the pinned Audio Stack development revision to
  `5608d01b2161deeb11ad9295569e4c1efc946f86`. Its WebRTC-only model-selection
  adapter prevents unused neural noise-suppression archives from being retained
  and remains compatible with ESP-SR 2.5.5.

### Fixed

- Fresh source builds made after beta.3 could resolve ESP-SR 2.5.4 and retain
  about 117 KiB of unused NSNet3 weights in internal RAM. On the target board
  this left too little memory for an audio-effects buffer, followed by I2S and
  Wi-Fi failures. The precompiled beta.3 image was not affected because it had
  been built earlier with ESP-SR 2.5.3.
- Make browser-installer channel preparation consume the normalized, verified
  factory artifact and cover the packaging path with automated tests.

---

## [2.0.0-beta.3] - 2026-09-17

Third public beta of the 48 kHz dual-microphone firmware. This release moves
the sparse-TDM implementation to the Audio Stack maintainer's development
revision, requires ESPHome 2026.9.0, adds the project browser installer and
makes the complete firmware configuration available through Device Builder's
Take control flow.

### Added

- A release-generated GitHub Pages installer powered by ESPHome `ewt-gen` and
  ESP Web Tools. It flashes the same credential-free universal factory image
  attached to the release directly from a compatible browser.

### Changed

- `waveshare-va.yaml` is now the complete, editable firmware configuration
  instead of a thin package wrapper. Device Builder adoption materializes that
  full configuration, while the precompiled factory YAML remains a small
  provisioning and OTA wrapper. The former `base/core.yaml` split has been
  removed.
- Require ESPHome 2026.9.0 for source and release builds and move the Audio
  Stack dependency from the project fork to the maintainer's validated
  development revision.
  The upstream implementation queries the effective codec layout, packs only
  the selected TDM slots and services playback in bounded 256-sample AFE
  transport slices. On this board it selects 384-frame, 6-descriptor DMA while
  preserving 48 kHz, 16-bit, four-slot physical TDM operation.
- Key 2 is now a contextual action button. In priority order it stops ringing,
  cancels an active Assist interaction, stops an announcement, toggles music
  playback, or starts Assist manually when idle and the microphone is unmuted.
- The LED ring now displays the remaining fraction of the closest active voice
  timer as a seven-segment violet countdown instead of a generic pulse.
- The volume-level display now uses a deep blue instead of cyan, keeping it
  distinct from violet Assist/timer states and red mute/error states.

### Fixed

- Keep Improv Serial in the complete public YAML so a Device Builder
  `full_config` import validates without embedding an SSID or creating a
  fallback access point. This allows Take control to materialize the editable
  configuration while reusing credentials already provisioned on the board.

---

## [2.0.0-beta.2] - 2026-09-15

### Fixed

- Periodic playback clicks observed with the initial sparse-DMA geometry,
  especially on boot and local chimes. The audio-stack dependency is now pinned
  to `373be4d5de7ad6c3f6282a64e5487751571d9a1d`, which preserves the validated
  automatic 384-frame, 10-descriptor geometry while retaining compact RX/TX
  slot storage. The precise hardware-level cause remains unconfirmed; this
  operating point has been tested on the Waveshare S3 board.

### Changed

- Use resampler complexity 3 with the speed-oriented implementation, rather
  than complexity 1 with the memory-oriented implementation. Listening tests
  found no regression, but did not establish a clear audible improvement.
- Build with performance-oriented compiler optimization (`PERF`).
- Disable the high-performance lwIP networking preset to reduce TCP window and
  mailbox buffering during concurrent music and Assist playback. ESPHome's
  separately selected Wi-Fi buffers are unchanged.

---

## [2.0.0-beta.1] - 2026-09-14

First public beta of the 48 kHz dual-microphone firmware. It requires ESPHome
2026.8.0 or newer for source builds. The firmware uses the audio-stack fork's
sparse-DMA contribution, pinned to the hardware-tested commit
`b365e91a7930181b000f0849677243e4b1ad1dc0` while upstream PR #14 is pending.

### Added

- Direction-specific sparse TDM DMA: RX transfers the two microphone slots and
  analog playback reference, while TX transfers only the speaker slot without
  changing the codecs' four-slot physical frame.
- Optional post-AFE AGC for the dual-microphone profile, configured with 15 dB
  compression gain and a -3 dBFS target.
- Separate, disabled-by-default controls for live echo cancellation and complete
  AFE bypass, allowing meaningful A/B recordings without conflating the two.
- Optional TDM-level and AFE-runtime diagnostic packages. The latter exposes
  processor levels plus output misses, ring drops, feed rejections and fetch
  timeouts.
- `Hey Mycroft` as a fourth wake-word alternative. `OK Nabu` is now first and
  therefore the only model enabled on a fresh installation by default.
- A seven-LED cyan volume display that follows the physical ring from one side
  of the USB-C connector to the other.
- A physical privacy control: pressing Boot during normal operation toggles the
  persisted microphone mute. A bright acknowledgement fades to a dim red
  reminder while muted; holding Boot during reset retains the ESP32-S3
  download-mode behavior.
- `start_ringing` and `stop_ringing` API actions, allowing Home Assistant
  automations to reuse the local timer sound, ducking and LED behaviour.
- Project-owned installation, usage, troubleshooting and hardware guides,
  including a labelled button image, an illustrated ESPHome Web installation
  path and temporary Home Assistant WAV-capture instructions.
- A credential-free universal factory image with MAC-suffixed device names and
  Improv Serial Wi-Fi provisioning. It makes precompiled installation the
  recommended path instead of requiring every user to build ESP-IDF locally.
- Managed Stable firmware and Beta firmware update entities for precompiled
  installations, backed by release manifests on GitHub Pages. Normal releases
  publish both channels; pre-releases advance only the public beta channel.
- A release workflow that builds factory and OTA images, publishes checksums,
  attaches the artifacts to GitHub Releases and deploys self-contained channel
  manifests.

### Changed

- The physical TDM bus and speaker output now run at 48 kHz while the
  synchronized dual-microphone/reference input is converted to 16 kHz for AFE,
  wake-word and Assist processing.
- The physical TDM format now uses four 16-bit slots and 16-bit samples. Earlier
  16-bit testing had left the hardware speaker declared at 16 kHz while the bus
  ran at 48 kHz; the resulting three-times-fast playback was a sample-rate
  mismatch, not evidence that the codecs required 32-bit framing.
- The audio-stack base is updated to v2026.9.2, including serialized runtime VAD
  changes and dual-mic post-AFE AGC support. The fork adds sparse DMA on top.
- DMA descriptor sizing is automatic again. With sparse 16-bit RX/TX transfers,
  the stack selects eight 512-frame descriptors, retains its normal processor
  margin and leaves substantial internal DMA-capable memory available.
- Large buffers, AFE rings and media-decoder stacks use PSRAM. Latency-sensitive
  audio-stack, mixer, resampler and wake-word tasks retain their default
  internal-RAM placement; this split was validated under concurrent
  music/Assist workloads after 16-bit sparse DMA recovered sufficient SRAM.
- Both physical microphones and the analog playback reference now use 30 dB
  ES7210 gain. Keeping their relationship aligned improves AEC without using
  analog gain as a user-facing volume control.
- The effective dual-mic AFE graph is stated explicitly: AEC and Speech
  Enhancement/BSS enabled, separate NS and AFE VAD disabled, followed by the
  post-AFE AGC adapter.
- The bundled wake-word, VAD, Voice PE sound and startup-sound sources are pinned
  to immutable revisions.
- Wake capture is anchored to actual announcement playback and starts 600 ms
  after the chime becomes active, retaining fast speech while suppressing most
  of the prompt through AEC.
- Volume buttons use 5% steps. Key 1 raises volume, Key 2 toggles play/pause and
  Key 3 lowers volume; while ringing, Key 2 stops the ring instead. The GPIO
  entities themselves are internal.
- Normal logging starts at INFO while DEBUG remains compiled for temporary
  runtime selection. Production I2C scanning and idle text-sensor polling are
  disabled.
- This repository is documented as an independent firmware project rather than
  a drop-in variant of the original stock-ESPHome implementation.
- Public beta snapshots are distributed as GitHub pre-releases rather than a
  long-lived beta branch. Source/YAML builds remain available as an advanced
  option for compile-time substitutions, diagnostics and firmware development.

### Fixed

- Microphone mute is now restored reliably after reboot without stopping the
  shared I2S clock or allowing setup actions to overwrite the saved state.
- Timer entities are updated through one state-refresh path, select the nearest
  active timer, preserve the next timer when another completes, and avoid stale
  state after updates or cancellation.
- Home Assistant API disconnection no longer reboots an otherwise healthy
  device.
- The announcement resampler uses its default internal stack; moving it to
  PSRAM caused intermittent first-announcement crackle in hardware tests.
- Physical buttons use 20 ms press/release debounce filters.
- The amplifier follows actual speaker ownership and is no longer exposed as a
  manual Home Assistant switch.

### Removed

- Inactive Improv BLE scaffolding.
- Always-on per-slot TDM level sampling from the normal firmware; it now lives
  in an opt-in diagnostic package.
- The redundant diagnostic microphone-stop switch and unused periodic entity
  updates.
- The obsolete Claude Code skill, whose duplicated hardware and configuration
  notes had diverged from the firmware. Project documentation now lives only in
  the normal, versioned guides.
- The dormant single-time daily-alarm scheduler, its hidden entities, persisted
  state, device clock and timezone setting. Home Assistant now owns scheduling
  and can start or stop the existing local ring behaviour through API actions.

### Hardware validation

- Startup and wake chimes play at the correct speed and pitch.
- Wake-word detection, VAD-completed capture, Assist intent processing and TTS
  playback complete successfully with the 48 kHz physical bus.
- Post-AFE AGC produced a clearly higher recorded speech level on the target S3
  without the previous dual-mic initialization failure.
- Raising the playback-reference input to the same 30 dB gain as the microphones
  improved wake-chime suppression while preserving spoken-command level.
- Music Assistant playback, announcement ducking, wake detection during music,
  Assist replies, timers, persisted mute/wake-word state and all three physical
  buttons have been exercised on hardware.
- AFE runtime error counters remained stable during normal voice-assistant
  testing after their initial startup values.
- With the final task placement, the instrumented build left approximately
  38 KiB of DMA-capable memory after I2S enable and a 31 KiB largest internal
  block. During exercised concurrent workloads, sampled minima remained around
  15 KiB DMA-capable and 13 KiB for the largest internal block.
- A universal image was installed onto an erased second board, provisioned over
  Improv Serial, discovered by Home Assistant and upgraded through the managed
  HTTP OTA channel. Wi-Fi credentials and saved state survived the update; wake
  word, Assist, media playback and reboot behavior remained correct afterwards.

---

## [1.1.0] - 2026-08-19

Hardware-validated dual-microphone AFE/AEC release for this fork. Tagged
`v1.1.0`; the thin Device Builder configuration pins this immutable tag.

### Added

- **Local echo cancellation using the board's real analog playback reference.**
  The ES7210 exposes the two physical microphones on TDM slots 0 and 2 and the
  attenuated ES8311 playback loopback on slot 1. The pinned `esp_audio_stack`
  feeds them to Espressif's full-duplex AFE as `MMR` for AEC, noise suppression,
  and dual-mic Speech Enhancement/BSS before Micro Wake Word or Home Assistant
  receives the processed mono stream.
- **Hardware AEC controls and diagnostics.** Home Assistant gains an Echo
  cancellation switch, post-AFE microphone gain, and disabled-by-default level
  sensors for all four TDM slots. These make A/B testing and future board
  bring-up possible without changing codec gain or reflashing diagnostics.
- **`Hey Jarvis` wake-word model**, integrated with all three sensitivity
  profiles. Saved sensitivity is reapplied after setup.
- Documentation of the verified TDM map, DMA geometry, 48 kHz experiments, and
  the distinction between the board's hardware analog reference and the
  software AEC performed by Espressif's AFE.

### Changed

- **Audio ownership moved from two native `i2s_audio` buses to one full-duplex
  TDM owner.** `esp_audio_stack` now owns RX and TX together and configures the
  ES7210 and ES8311 through `esp_codec_dev`, keeping microphones, playback, and
  the echo reference sample-aligned.
- **Speaker output is intentionally reduced from 48 kHz to a 16 kHz physical
  bus.** Incoming 48 kHz announcements and media are resampled to 16 kHz. This
  release used a four-slot, 32-bit dual-mic/reference stream, which was believed
  at the time to be required by the codecs, and let the AFE operate at its native
  16 kHz rate. On hardware, the verified geometry is 10 DMA descriptors of 128
  frames. Later development established that the codecs also work with 16-bit
  samples and slots.
- The ES7210 hardware gain is fixed at 24 dB so runtime changes cannot disturb
  the microphone/reference balance used by AEC. User gain is applied after the
  AFE instead.
- Amplifier power now follows actual speaker ownership through audio-stack
  lifecycle hooks, avoiding boot hiss without relying on media-player state.

### Hardware validation

- A 48 kHz four-slot/32-bit experiment was rejected before startup because its
  1024-sample AFE quantum computed as 20 descriptors of 192 frames, beyond the
  component safety ceiling and measured DMA-capable memory budget.
- The apparent failure of the 48 kHz 16-bit experiment was later traced to the
  speaker still being declared at 16 kHz. It therefore did not establish a
  32-bit codec requirement; current development validates 48 kHz with 16-bit
  samples and slots when the hardware speaker rate matches the bus.
- The final v1.1.0 16 kHz/32-bit configuration played the startup chime, detected
  `Hey Jarvis`, ended capture through VAD, recognized the spoken command,
  completed the intent, played the response, and returned to wake-word mode.
  This validated that release's configuration, not the necessity of its 32-bit
  framing.
- During playback, reference slot 1 rose from roughly -87 dBFS to -38 dBFS while
  unused slot 3 remained near the noise floor, confirming the electrical
  playback-reference path.

## [1.0.0] - 2026-07-18

First stable release. The full voice assistant is confirmed on hardware, the
regressions found during bring-up testing are fixed, and the project ships with
complete documentation and a wiki. Tagged `v1.0.0`; the example config pins this
tag so a build is reproducible instead of tracking a moving `main`.

### Fixed
- **Boot loop into safe mode after selecting a ring effect.** The three
  effect selects restore their saved option during `setup()` (at HARDWARE
  priority), which fired `on_value` and ran the LED state machine before the
  light/RMT and voice_assistant were initialised, painting an effect on an
  uninitialised strip and crashing the boot. The `on_value` is now gated on
  `init_in_progress` (cleared by `on_boot` at priority -100), so it only runs
  once setup is complete; a live effect change from HA still repaints the ring.

### Changed
- **Boot chime is now a bundled sound, not the wake-word beep.**
  `base/sounds/startup.mp3` (16 kHz mono, ~11 KB) plays on connect to HA and is
  swappable through the `boot_sound_file` substitution (any URL or local
  MP3/FLAC/WAV; the media player decodes all three).

### Removed
- **The Flicker ring effect** (weak visually); 15 effects remain.

## [0.2.0] - 2026-07-18

First on-hardware bring-up. The full voice assistant works: on-device wake word,
STT/intent/TTS, clean playback, no boot hiss - all on stock ESPHome components.

### Changed
- **Audio reworked to two I2S buses with the mic as master; the patched es8311
  and `force_master` are gone.** The board shares BCLK/LRCLK between the DAC and
  ADC, and ESPHome can't run one bus full-duplex (the speaker hits "Parent bus
  is busy"). Two buses over the shared pins, with the always-capturing mic
  mastering the clock and the speaker slaving to it, gives simultaneous capture
  and playback on stock components. The mic is pinned to 16-bit so its master
  frame matches the DAC (a 32-bit frame played back as noise).
- **The amplifier is gated on playback** (`ALWAYS_OFF` at boot, turned on by the
  media_player `on_state`) to remove the idle hiss the always-on amp produced
  before the first playback.
- **API encryption dropped** (LAN-only device); `secrets.yaml` is now just Wi-Fi.
  Re-enable it via the commented block in `base/core.yaml` if you want it.
- **Timers are visible in HA** (the "Next timer" / "Next timer name" sensors are
  no longer `disabled_by_default`).
- **Boot chime**: a short "ready" sound plays once the device connects to HA,
  played after the mic (I2S master) is clocking so the slave speaker can output
  it. New `boot_sound` switch toggles it. The sound ships with the repo
  (`base/sounds/startup.mp3`, 16 kHz mono) and is swappable via the
  `boot_sound_file` substitution (any URL or local MP3/FLAC/WAV).

### Added
- **Per-phase ring animation, pickable from HA.** New "Listening effect",
  "Thinking effect" and "Replying effect" selects choose the animation for those
  voice-assistant phases (the phase colour stays fixed). 15 effects to choose
  from: solid, three pulses, Breathe, Wipe, Scan, Spinner, Comet, Twinkle,
  Random Twinkle, Fireworks, Fire, and two rainbows. Breathe / Spinner /
  Comet / Fire are custom `addressable_lambda` effects.

### Fixed
- **The Pulse LED effects showed a solid colour instead of pulsing.** Their
  `update_interval` (16 ms) was shorter than the transition (300-1000 ms);
  `update_interval` is how often the pulse flips its brightness target, so it
  flipped faster than the brightness could move. Now ~2x the transition, with
  30-100% min/max brightness.
- Compile-time issues found during bring-up: a quoted `mclk_multiple`
  substitution (string vs the int a `cv.one_of` wants), a `template select`
  missing its `options:`, `select` `.state` -> `current_option()`, the dead
  microWakeWord model URLs (404), and a `/` in a switch name.

### Removed
- **The `stop` wake word.** This board has no usable hardware AEC, so the mic
  hears the device's own TTS far louder than the user; "stop" is detected only
  weakly and too late to be useful.
- **The daily-alarm entities** (Alarm time / Alarm on / Alarm action), the
  device-clock text sensor, and the diagnostic mic-disable switch are now
  `internal:` (hidden from HA). The logic stays; the clutter is gone.
- The dead "Mute and unmute sound" switch and its unused sound files.
- `components/es8311/` and the `external_components:` block - no longer needed.

## [0.1.0] - 2026-07-17

First cut. A working single-file config for the Waveshare ESP32-S3-AUDIO-Board,
restructured into a core package + a thin user config, with the patched
`es8311` component brought in-tree so nothing depends on an upstream repo that
has gone quiet.

### Added
- `base/core.yaml`: the always-on core with ES8311 speaker, ES7210 dual mic,
  on-device wake word (`alexa` + `okay_nabu`), the HA Assist pipeline,
  music/announcement mixing with ducking, the 7x WS2812 status ring state
  machine, the three onboard buttons, voice timers and an alarm clock.
- `waveshare-va.yaml`: thin user config. Pulls the core from GitHub at compile
  time, so it is the only file you keep.
- `components/es8311/`: vendored fork of ESPHome's `es8311` adding
  `force_master` + `mclk_multiple`. Origin, credits and the licensing situation
  are in the README.
- `docs/HARDWARE.md`: board pinout and the I2C device map.
- `skill/waveshare-esp32-s3-audio/`: Claude Code skill with pinout + gotchas.
- `scripts/validate.py`: offline YAML check (syntax, substitutions, duplicate
  ids) so a typo does not cost a dashboard round trip.
- `scripts/esplog.py`: stream device logs over the native API.

### Fixed
Bugs carried over from the config this started as:

- **The mic was stopped on every boot.** The `diag_disable_mic` check was
  inverted: with the switch in its default OFF position `on_boot` ran
  `micro_wake_word.stop` + `microphone.stop_capture`. It only ever recovered
  because `on_client_connected` restarted the wake word, so the switch also did
  not actually work, in either direction.
- **"Microphone Mute" did not mute.** It dropped the ES7210 gain to `0.0f`,
  but 0 dB is *unity* gain, not silence. The mic kept hearing the room and only
  the wake-word handler ignored it. It now uses ESPHome's own `microphone.mute`,
  which hands every consumer a zero-filled buffer, so the wake word hears actual
  silence with no I2S restart.
- **A test sound fired on every LED repaint during boot.** A leftover
  `id(play_sound).execute(1, id(wake_word_triggered_sound)); //TEST` sat in the
  `init_in_progress` branch of `control_leds`.
- **Wake word sensitivity did nothing.** The select only set cutoffs on
  `okay_nabu`, while the primary wake word is `alexa`. It now sets both.
- **Mic gain slider promised 42 dB.** The ES7210 caps at 37.5 dB and the driver
  silently clamps, so the top third of the slider was a lie. Range is now
  0 to 37.5 dB in 1.5 dB steps (the chip's real granularity), and the boot value
  in `audio_adc` matches the number entity instead of contradicting it (24 dB vs
  a 32 dB global).
- **The API encryption key was hard-coded in the config.** It now comes from
  `!secret api_encryption_key`.
- **The `time:` block was half-commented-out**, leaving `id: rtc` dangling under
  `platform: homeassistant`. Cleaned up. PCF85063 support is not in this build.
- **Two `on_boot: priority: -100` blocks** ran in an order nobody had chosen.
  Merged into one.

### Changed
- All pins, audio format and the HA-facing values are `substitutions:` with
  documented defaults, instead of literals scattered through the file.
- `${mic_channel_${which_mic}}` nested-substitution trickery replaced with two
  plainly named knobs: `mic_channel` (the I2S slot) and `mic_va_channel` (the
  index handed to Assist). The old names implied these were the same channel.
- Dropped dead substitutions (`i2s_bits_per_sample`, `i2s_mode_speaker`,
  `rtc_int`, `mic_channel_2`) and the now-unused `mic_gain_saved` global.
- Timezone is a `posix_timezone` substitution rather than a hard-coded `UTC0`.
