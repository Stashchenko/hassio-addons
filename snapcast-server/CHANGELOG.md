## 0.0.10

- Added primary_sink option to pin the main audio path to a specific PulseAudio sink. When set, the EQ tunnel and
  the non-EQ main snapcast client both route to that sink explicitly, so a Bluetooth device becoming the HA default
  sink cannot hijack the main output. Leave empty to keep the previous behaviour (use the host default sink).

## 0.0.9

- Pinned explicitly installed Alpine package versions in the Dockerfile to avoid unexpected dependency upgrades during
  rebuilds.
- Updated Snapcast client startup to route the main client through the local PulseAudio equalizer when EQ is enabled,
  while keeping EQ-disabled playback on the host PulseAudio server.
- Updated extra client routing to use the host PulseAudio server and configured `PULSE_SINK`, bypassing the equalizer so
  additional outputs remain independent of the local EQ.
- Improved sink handling in the run script to distinguish the host PulseAudio server from the local equalizer server.

## 0.0.8

- New equalizer web tuner for local client: a 10-band equalizer. The equalizer is applied to the local snapcast client
  only, so it can be used to tune the local DAC output without affecting other
  clients.

## 0.0.7

- Fized the DAC-runaway watchdog rest sink in case of pulse audio stuck.

## 0.0.6

- New `extra_clients` option to run additional snapcast clients on the same host. (ex. Bluetooth A2DP sink).
  Scan via `pactl list sinks short`
  ```
  alsa_output.usb-CSCTEK_USB_Audio_and_HID_A34004801402-00.analog-stereo  module-alsa-card.c       s16le 2ch 48000Hz       IDLE
  bluez_sink.D1_37_3B_5A_C6_41.a2dp_sink  module-bluez5-device.c  s16le 2ch 44100Hz       IDLE
  ```
  Thees's what we may add to extra_clients `bluez_sink.D1_37_3B_5A_C6_41.a2dp_sink`

## 0.0.5

- Default buffer 1500 ms

## 0.0.4

- Local snapcast client now waits for the PulseAudio socket before starting, instead of a fixed delay.
- Added a watchdog that detects the outputBufferDacTime runaway (seen on some VM/USB-audio setups where the DAC clock
  wedges,
  spiking CPU with no audio). On detection it resets the PulseAudio sink (suspend/resume, which reopens the ALSA/USB
  device) and restarts the client, so a reboot is no longer needed.
- Added the pulseaudio-utils package to the image to provide pactl for the sink reset above.

## 0.0.2

- Fix avahi advertisement for Snapcast server, no longer publishes bundled to ssh.service/sftp.service
- New `advertise_interfaces` option to restrict the network interfaces to advertise on. If empty, all interfaces will be
  advertised.

## 0.0.1

- Initial version based on the Home Assistant App example. Supports Snapcast v0.35.0 server.
  
