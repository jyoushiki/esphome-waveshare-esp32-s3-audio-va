# Installation and updates

This guide covers v2.2.0-beta.1 of **this repository's firmware**. It does not
apply to Michał Zaniewicz's stock-ESPHome implementation, whose audio
architecture and package source are different.

For guides that match your firmware, use the documentation link under its
channel in the browser installer. It opens the README for that release, with
links to all its guides. The documentation on `main` covers stable firmware;
`dev` covers the latest beta, including the next beta before publication.

## Choose an installation method

The **precompiled firmware is the recommended installation method**. It gives
every board a unique name, accepts Wi-Fi credentials after flashing and can
install future releases without compiling ESPHome.

| Method | Recommended for | Requirements | Compile-time customization |
|---|---|---|---|
| Precompiled release | Almost every user | Board, USB data cable, compatible browser and Home Assistant | No; use the firmware defaults and its Home Assistant entities |
| Source/YAML build | Developers and users who need different substitutions or firmware code | ESPHome 2026.12.0+, a sufficiently capable build host, YAML and local secrets | Yes |

Both methods expose the normal runtime controls in Home Assistant, including
wake words, sensitivity, post-AFE microphone gain, microphone mute, sounds,
LED brightness and phase effects. A source build is needed only for settings
that must be compiled into the image, such as an exact device name, volume
limits, hidden-SSID behavior, a custom boot-sound source or firmware changes.

## Recommended: install a precompiled release

### 1. Open the browser installer

Open the project's **[browser installer](https://jyoushiki.github.io/esphome-waveshare-esp32-s3-audio-va/)**
in a Chromium-based browser with Web Serial support, such as Chrome or Edge.
Choose **Stable** (recommended) or **Beta** (for testing), check its displayed
version, then connect the board with a USB data cable and select its **Connect**
button:

<img src="connect_v2.png"
     alt="Stable and Beta firmware choices with separate Connect buttons"
     width="700">

Choose the board's serial port when prompted, then select **Install Waveshare
ESP32-S3 Voice Assistant**:

<img src="ewt_install.png"
     alt="Install firmware option in the ESP Web Tools device dialog"
     width="520">

Confirm the installation and wait for flashing and reboot to complete. The page
displays the exact release version it will flash.

The installer uses ESP Web Tools and the same credential-free universal image
attached to the corresponding GitHub release.
No firmware compilation or ESPHome Device Builder is required.

Each channel has its own version, install button, factory-image download,
release notes and source YAML. Publishing a beta leaves Stable on the latest
stable release. Both channels show the same version when no newer beta is
available.

The documentation link opens that release's README, with guides for
installation, usage, troubleshooting, hardware, diagnostics and beta testing.
After installation, you can select a managed Stable or Beta update channel.

### 2. Provision Wi-Fi

ESP Web Tools may open Wi-Fi provisioning automatically after the first reboot.
If it does not, select **Connect** again, choose the same serial port and then
select **Connect to Wi-Fi**:

<img src="ewt_wifi.png"
     alt="Connect to Wi-Fi option after installing the firmware"
     width="520">

Enter the network credentials and wait for the device to connect.

The firmware accepts the credentials through **Improv Serial** and stores them
on the board; no Wi-Fi password is embedded in the downloadable image.

The universal image appends the board's MAC suffix to its hostname, producing
a name similar to `waveshare-voice-b2b31c`. This allows the same binary to be
installed on multiple boards without hostname or entity collisions.

Close serial monitors and other applications using the port first. If the
installer remains at `Connecting` or reports that the device was lost,
disconnect and reconnect the board and try again. Browser privacy protections
can interfere with Web Serial; retry in Chrome or Edge before diagnosing the
firmware.

### 3. Add it to Home Assistant

After the board joins Wi-Fi:

1. Select **Add to Home Assistant** when the installer offers it:

   <img src="ewt_add.png"
        alt="Add to Home Assistant button after Wi-Fi provisioning"
        width="340">

   If the dialog was closed or the step was skipped, add or accept the
   discovered ESPHome integration from Home Assistant instead.
2. Assign the desired Assist pipeline when Home Assistant prompts for it.
3. Wait for the one-shot startup sound.
4. Say **OK Nabu**. It is the first configured model and therefore the only one
   enabled on a new installation by default.
5. Enable `Hey Jarvis`, `Alexa` or `Hey Mycroft` from Home Assistant if desired.
   Their enabled states are saved in flash.

> [!NOTE]
> ESPHome Device Builder may also offer **Take control** after discovering the
> device. This is not required for ordinary precompiled use or managed updates.
> Use it only if you intend to edit, compile and install the YAML yourself; the
> build has substantially higher host-memory requirements than normal ESPHome
> configurations.

### Alternative: manual release download

Use this route if the project installer is unavailable or you deliberately want
to install a different published version.

#### Choose stable or beta

- A normal GitHub release is the **stable** channel.
- A GitHub pre-release is the public **beta** channel. Anyone may test it.
- The moving `dev` branch is development source, not a firmware channel for
  ordinary users or beta testers.

Precompiled assets begin with `v2.0.0-beta.1`. The historical `v1.1.0` release
predates this distribution method and does not contain the factory or
managed-OTA images described here.

Download `waveshare-voice-esp32s3.factory.bin` from the selected entry on the
[GitHub Releases page](https://github.com/jyoushiki/esphome-waveshare-esp32-s3-audio-va/releases).
Use the `.factory.bin` file for a USB installation. The `.ota.bin` asset is for
the firmware's managed updater and must not be selected for the first flash.

#### Flash it over USB

1. Open [ESPHome Web](https://web.esphome.io/) in a Chromium-based browser with
   Web Serial support, such as Chrome or Edge.
2. Connect the board with a USB data cable and select **Connect**:

   <img src="connect.png"
        alt="ESPHome Web Connect button"
        width="560">

3. Once ESPHome Web reports `Connected`, select the small **Install** button
   with the upward-arrow icon:

   <img src="install.png"
        alt="ESPHome Web Install button beside Prepare for first use"
        width="580">

> [!IMPORTANT]
> Use the small **Install** button highlighted above, **not** the large blue
> **Prepare for first use** button. Prepare for first use installs ESPHome's
> generic preparation image rather than this project's downloaded firmware.

4. Select the downloaded `.factory.bin` file and wait for the installation and
   reboot to complete.

Close serial monitors and other applications using the port first. If Improv
remains at `Connecting` or the browser reports that the device was lost,
disconnect and reconnect the board and try again. Browser privacy protections
can interfere with Web Serial; retry in Chrome or Edge before diagnosing the
firmware.

#### Provision Wi-Fi

Reconnect to the board if necessary, then use ESPHome Web's **Configure Wi-Fi**
button:

<img src="wifi.png"
     alt="ESPHome Web Configure Wi-Fi button"
     width="500">

The firmware accepts the credentials through **Improv Serial** and stores them
on the board; no Wi-Fi password is embedded in the downloadable image.

The universal image appends the board's MAC suffix to its hostname, producing
a name similar to `waveshare-voice-b2b31c`. This allows the same binary to be
installed on multiple boards without hostname or entity collisions.

#### Add it to Home Assistant

After the board joins Wi-Fi:

1. Add or accept the discovered ESPHome integration.
2. Assign the desired Assist pipeline when Home Assistant prompts for it.
3. Wait for the one-shot startup sound.
4. Say **OK Nabu**. It is the first configured model and therefore the only one
   enabled on a new installation by default.
5. Enable `Hey Jarvis`, `Alexa` or `Hey Mycroft` from Home Assistant if desired.
   Their enabled states are saved in flash.

### Managed precompiled updates

Precompiled installations expose two diagnostic update entities:

- **Stable firmware** is enabled by default.
- **Beta firmware** is disabled by default.

For normal use, leave Stable firmware enabled and Beta firmware disabled. To
join the public beta channel, disable the Stable firmware entity in Home
Assistant's entity settings and enable Beta firmware. Keep **exactly one** of
the two entities enabled.

The updater currently compares firmware versions for equality rather than
ordering them semantically. If both channels are enabled, an older stable
version can therefore be presented as an available update while the device is
running a newer beta. Selecting only one channel avoids that ambiguity.

Beta pre-releases update the beta manifest only. A normal release updates both
manifests, so beta users also receive the new stable firmware. The
device downloads the appropriate `.ota.bin`, verifies its published hash,
installs it and reboots. Wi-Fi credentials, wake-word selections and other
saved preferences are retained.

The board must be able to reach
`jyoushiki.github.io` over HTTPS for update checks and downloads. It does not
need a build host or ESPHome Device Builder for managed updates.

## Advanced: build from the YAML source

Use this method only when you explicitly want to compile the firmware, modify
its substitutions, add diagnostic packages or develop its code.

### Optional: take control of a precompiled device

An already provisioned precompiled device advertises its complete source
configuration to ESPHome Device Builder. Selecting **Take control** creates a
local, editable copy of `waveshare-va.yaml`, applies the chosen node and
friendly names, and disables the automatic MAC suffix in that copy. It does not
change the firmware currently running on the board until a build is successfully
installed.

The imported file retains `improv_serial`, so it validates without embedding a
Wi-Fi network and can reuse the credentials already stored on the board. The
first successful source-built installation replaces the universal factory
profile; from that point the Stable/Beta managed-update entities are no longer
included and updates are performed through Device Builder or the ESPHome CLI.

Device Builder fetches the custom wake-word loader as an external component
when building. If you adopted the device using an earlier source revision,
update the local YAML to get the loader. On firmware with the loader, enable its
entities in Home Assistant to load models. [Custom wake word setup](USAGE.md#load-a-custom-wake-word)

In ESPHome 2026.9.0, the **Enable API encryption** checkbox in the Take control
dialog is not applied to a `full_config` import. This firmware therefore remains
unencrypted unless you add the documented `api.encryption` block and a unique
key to your local configuration. Inspect the generated `api:` section instead
of assuming the checkbox changed it.

### Requirements

You need:

- A Waveshare ESP32-S3-AUDIO-Board with its onboard 8 MB octal PSRAM.
- Home Assistant with an Assist pipeline.
- ESPHome 2026.12.0 or newer, using the ESP-IDF framework.
- A USB data cable for the first installation.
- A build host with enough memory for ESP-IDF, ESP-SR and the wake-word models.
- `waveshare-va.yaml` in the ESPHome configuration directory, plus
  `secrets.yaml` only if credentials or an API key are referenced from it.

The build host needs internet access to fetch this repository, the external
audio component, sound assets and wake-word models.

### 1. Optionally embed Wi-Fi credentials

When flashing an unprovisioned board from source, you may copy
`secrets.example.yaml` to `secrets.yaml` and enter the Wi-Fi credentials:

```yaml
wifi_ssid: "YOUR_WIFI_SSID"
wifi_password: "YOUR_WIFI_PASSWORD"
```

Do not commit this file. If the credentials change, update this local copy
before rebuilding or flashing.

Skip this step when taking control of an already provisioned board and leave
the existing `wifi:` block without `ssid` or `password`. Its Improv credentials
remain stored across an ordinary OTA installation. A newly flashed source build
can also be provisioned over USB through ESPHome Web because the complete YAML
includes Improv Serial.

### 2. Prepare the editable device file

For v2.2.0-beta.1, use the YAML attached to the pre-release, including after
Take control. The device's source-import URL points to `main` and imports the
stable configuration. Replace it with the beta attachment before compiling,
keeping your personal settings and secrets.

If you did not use Take control, download the attached `waveshare-va.yaml` from
the GitHub release or pre-release you intend to build. The attachment is the
exact configuration from that release tag. Unlike the precompiled image, it
contains the complete firmware, so you can inspect or modify any component
directly.

Edit its existing `substitutions:` values as needed:

```yaml
substitutions:
  name: waveshare-voice
  friendly_name: "Waveshare Voice"
  volume_min: '0.4'
  volume_max: '0.8'
  hidden_ssid: 'false'
```

`name` must be a valid ESPHome hostname. Changing it after Home Assistant has
discovered the device may create new entity identifiers. To use the exact name
instead of appending the board MAC address, also set:

```yaml
esphome:
  name_add_mac_suffix: false
```

If using local Wi-Fi secrets, add them to the existing `wifi:` block:

```yaml
wifi:
  id: wifi_id
  ssid: !secret wifi_ssid
  password: !secret wifi_password
  fast_connect: ${hidden_ssid}
```

Keep personal names and credentials only in your local copy. The file at a tag
is immutable and therefore provides the reproducible starting point that the
old remote-package reference provided. `dev` remains appropriate only when
intentionally testing current development. There is no separate `beta` branch:
public betas are frozen by pre-release tags.

### 3. Build and install

From a workstation with ESPHome installed:

```bash
esphome run waveshare-va.yaml
```

In Home Assistant's ESPHome Device Builder, place `waveshare-va.yaml` and, when
referenced, `secrets.yaml` in its configuration directory, open the device and
select **Install**. A device created through Take control is already present in
that directory. Use USB for the first flash; later source builds can use
ESPHome's normal OTA service.

A clean first build is large and can take several minutes. If the compiler ends
with this message:

```text
xtensa-esp-elf-g++: fatal error: Killed signal terminated program cc1plus
```

the operating system killed the compiler because the build host ran out of
memory. It is not a board failure. Use the recommended precompiled firmware or
build on a machine with more available RAM or swap.

After replacing the YAML with another release or changing an
external-component revision, clean the build files once:

```bash
esphome clean waveshare-va.yaml
esphome run waveshare-va.yaml
```

Source-built installations do not include the precompiled wrapper's Stable
firmware and Beta firmware entities. Update them by rebuilding and installing
the selected revision through ESPHome.

### Compile a custom wake word in Device Builder

For precompiled or source-built firmware, you can load models through the
device's optional Home Assistant entities without rebuilding.
[Custom wake word setup](USAGE.md#load-a-custom-wake-word)

To bundle a model in your own firmware, add it at build time.
Put the microWakeWord v2 JSON manifest and its `.tflite` file in a directory
accessible to Device Builder, such as a `models/` subdirectory alongside the
device YAML. For a local model, the manifest's `model` field should point to the
`.tflite` file relative to the manifest. Append an entry to the existing
`micro_wake_word.models` list:

```yaml
    - model: models/my_wake_word.json
```

Install the updated YAML from Device Builder, then choose the compiled model
in the device's **Wake word** selector in Home Assistant. Installing a new
model this way requires rebuilding the firmware. [ESPHome microWakeWord model options](https://esphome.io/components/micro_wake_word/#configuration-variables)

### Test local changes to the wake-word loader

To test changes to the external wake-word loader, clone the public repository
and point ESPHome at your checkout's `components` directory.
[Runtime Wake Words for ESPHome](https://github.com/jyoushiki/esphome_voice_components)

```bash
esphome -s wake_word_components_source ../esphome_voice_components/components run waveshare-va.yaml
```

The YAML pins a commit of the component repository for both release and Device
Builder builds.

## Network access

For a normal Home Assistant installation, allow at least:

- Home Assistant/ESPHome to reach the device's native API on TCP 6053.
- The board to reach the HTTP or HTTPS URLs supplied for TTS, announcements and
  Music Assistant media.
- For custom wake words, the board to reach the manifest and `.tflite` URLs
  when loading a model or restoring it after a restart.
- Precompiled installations to reach `jyoushiki.github.io` over HTTPS for
  managed updates.
- For source builds, the build host to reach GitHub over HTTPS and the ESPHome
  host to reach the device's OTA service.

Media ports are installation-dependent. Ports such as 8095 or 8097 may appear
in Music Assistant URLs, but they are not universal defaults: allow the actual
destination and port shown in the failed URL or logs.

If the IoT network can reach Home Assistant's API but not its media URLs, wake
word and speech recognition may work while replies or music fail with messages
such as:

```text
Failed to open URL
ESP_ERR_HTTP_CONNECT
Media reader encountered an error
```

That is normally a routing, DNS, TLS or firewall problem rather than an audio
codec failure.

## Temporarily record the audio received by Assist

Home Assistant can save the audio received by its Assist pipeline as WAV files.
This is useful for checking input level, clipping, residual echo, metallic audio
or a command whose beginning or end was lost. For this firmware, it lets you
hear the signal after the board's AFE processing rather than the unprocessed TDM
channels.

> **Enable this only while diagnosing a problem.** Recordings accumulate without
> automatic retention, contain speech and background audio, and may consume a
> significant amount of storage. A 16 kHz, 16-bit mono WAV requires about 1.9 MB
> per minute of audio; repeated Assist runs and multiple recording stages add up.

Add this block to Home Assistant's `configuration.yaml`, not to the ESPHome
device YAML:

```yaml
assist_pipeline:
  debug_recording_dir: /config/assist_pipeline_debug
```

If an `assist_pipeline:` section already exists, add only
`debug_recording_dir:` beneath it instead of creating a second section. Check
the Home Assistant configuration and restart Home Assistant to apply the
change. The destination directory and its subdirectories are created
automatically.

Run the voice-assistant tests you want to capture, then inspect:

```text
/config/assist_pipeline_debug/<device_id>/<pipeline_name>/<run_id>/
```

Depending on where the pipeline starts, a run may contain:

- `00_wake-<wake_word_entity>.wav`: audio used for server-side wake-word
  detection.
- `01_stt-<speech_to_text_engine>.wav`: audio sent through the speech-to-text
  stage. With the wake word detected locally on this board, this is normally
  the relevant file.

The files are 16 kHz, 16-bit mono WAVs. They can be downloaded using a Home
Assistant file-management add-on, Samba or SSH and opened in an audio editor.
Before sharing one, listen for private speech and background audio and redact or
trim it as appropriate.

When testing is complete, remove `debug_recording_dir` (or the complete
`assist_pipeline` block if it contains nothing else), restart Home Assistant,
and delete the accumulated directory after verifying that it contains only the
diagnostic recordings you no longer need.

## Validation checklist

Before declaring an installation healthy, verify:

- The startup sound has the correct speed and pitch.
- The wake word is detected at a normal speaking distance.
- Capture ends naturally after the command rather than timing out.
- Assist plays a complete response and returns to idle.
- Music plays at the expected speed and can be paused with the center button.
- A wake word during music ducks playback and the Assist response completes.
- Key 1 raises volume, Key 3 lowers it, and the LED ring shows the level.
- A voice timer counts down, rings and can be stopped.
- Rebooting preserves microphone mute and wake-word selections.

For a precompiled installation, also verify that the selected update entity
reports the installed version as up to date. After a managed update, confirm
that the device returns online with its Wi-Fi and saved settings intact.

## Rolling back or recovering

For a precompiled installation, download the previous known-good
`waveshare-voice-esp32s3.factory.bin` from its GitHub release and install it over
USB with ESPHome Web. An ordinary flash does not require erasing the device;
avoid **Erase device** unless you intentionally want to remove Wi-Fi credentials
and saved preferences.

For a source build:

1. Restore the complete YAML from the previous known-good release or commit,
   carrying over your local names, credentials and other custom settings.
2. Run `esphome clean waveshare-va.yaml`.
3. Build and install again over OTA or USB.

## Reporting an issue

Include:

- Release or pre-release tag and installed firmware version.
- Installation method: precompiled or source build.
- ESPHome version for a source build, and Home Assistant version.
- Board revision, if known.
- Whether it followed a cold power-on, reboot, OTA update or runtime setting
  change.
- The exact sequence that reproduces it.
- Relevant logs from boot through the failure.
- Whether music was playing and whether AEC/AFE processing was enabled.
- A short recording when the problem concerns gain, echo or audio artifacts.

Remove Wi-Fi credentials, API keys, private URLs and tokens before sharing logs
or configuration files.
