# Firmware projects for this board

This guide compares the projects linked from the [README](../README.md).
Use the documentation and issue tracker for the firmware installed on your
board.

## Michał Zaniewicz's firmware

Both projects target the same board and share the same origin. Both use the
board's analog speaker loopback for local echo cancellation, so wake-word
detection can continue during playback. Michał introduced this audio path in
[v1.3.0](https://github.com/MichalZaniewicz/esphome-waveshare-esp32-s3-audio-va/releases/tag/v1.3.0).

| | This project (v2.1.0-beta.2) | Michał's firmware (v1.3.0) |
|---|---|---|
| Audio path | One full-duplex TDM bus at 48 kHz, with speech processing at 16 kHz | One full-duplex TDM bus at 16 kHz for capture and playback, using ESPHome's ES7210 TDM driver |
| Microphone path | Both physical microphones plus the analog playback reference | One selectable physical microphone plus the analog playback reference |
| Processing | Espressif AFE with echo cancellation, dual-mic speech enhancement and source separation, followed by automatic gain control | SpeexDSP echo cancellation |
| Audio dependency | `esphome-audio-stack` v2026.12.0 | A pinned fork of `aec_speexdsp` |
| Media playback | HTTP and embedded sounds through `speaker_source`, plus Sendspin music playback | ESPHome `speaker` media player |
| Voice interruption | The configured wake word cancels an active Assist session, stops an announcement or silences a ringing timer | The wake word can interrupt a reply and start a new request. A local “Stop” model ends replies, announcements and ringing timers. |
| Ring controls | Per-phase effects, timer progress, countdown visibility and night brightness | Per-phase effects, a configurable accent colour, countdown visibility and night mode |

The projects use different audio components and configuration options. For
Michał's slot assignments and audio settings, see the
[v1.3.0 firmware configuration](https://github.com/MichalZaniewicz/esphome-waveshare-esp32-s3-audio-va/blob/v1.3.0/base/core.yaml).

## `esphome-intercom`

[`esphome-intercom`](https://github.com/n-IA-hane/esphome-intercom) also provides
a full-experience profile for this board. Both projects use
`esphome-audio-stack`. This firmware is a Home Assistant voice satellite;
`esphome-intercom` also provides SIP/VoIP calling. Its
[Waveshare profile](https://github.com/n-IA-hane/esphome-intercom/blob/main/yamls/full-experience/single-bus/waveshare-s3-full-afe.yaml)
shows how the shared audio stack is used for voice, media and calls.

| | This project | `esphome-intercom` full experience |
|---|---|---|
| Primary purpose | Dedicated Assist satellite and media player | Voice assistant plus a complete SIP/VoIP endpoint |
| Physical buttons | Volume up, contextual Assist/media action and volume down | Calling, contact selection, answering and declining |
| Wake words | Four bundled alternatives with selectable sensitivity | Wake-word configuration from shared runtime packages |
| LED experience | Selectable per-phase effects and a physical volume-level display | Call, assistant and media state coordinated by a generic runtime controller |
| Voice tuning | Board-specific speech-recognition AFE, post-AFE AGC and calibrated mic/reference gain | Full-duplex profile tuned for simultaneous Voice Assistant, media and calls |
| Extra infrastructure | No PBX, SIP account or custom VoIP integration required | Optional HA phone system, softphones, routing, phonebook, groups and trunks |
| Configuration scope | One board and one focused interaction model | Reusable packages and profiles spanning several devices and use cases |

For room-to-room calls, SIP equipment, a door station or Home Assistant phone
routing, see `esphome-intercom`. Calling is outside this firmware's scope.
This project provides Assist and media playback, with physical volume controls,
four wake-word choices and configurable LED animations.

Both designs can use the board at 48 kHz with its two microphones, synchronized
playback reference and local AEC.
