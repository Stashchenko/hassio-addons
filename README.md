# Stashchenko's Home Assistant Apps Repository

[![GitHub License](https://img.shields.io/github/license/stashchenko/hassio-addons?style=flat-square)](LICENSE)

Welcome to **Stashchenko's Home Assistant Apps Repository**. This repository provides custom, high-performance add-ons for Home Assistant, focused on network infrastructure, multi-room synchronized audio, and smart device integration.

---

## 🚀 Quick Installation

### Method 1: Automatic (Recommended)

Click the **Add Repository** button below to automatically add this repository to your Home Assistant instance:

[![Open your Home Assistant instance and show the add add-on repository dialog with a specific repository URL pre-filled.](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fstashchenko%2Fhassio-addons)

---

### Method 2: Manual

1. In Home Assistant, go to **Settings** -> **Add-ons** -> **Add-on Store**.
2. Click the **three dots (⋮)** in the top right corner and select **Repositories**.
3. Paste the following URL into the repository field: `https://github.com/stashchenko/hassio-addons`
4. Click **Add**, close the dialog, and refresh the store page.

---

## 📦 Available Add-ons

| Add-on                                                                                        | Description                                                                                                                  | Supported Architectures |
|:----------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------| :--- |
| **[Snapcast Server](https://github.com/Stashchenko/hassio-addons/tree/main/snapcast-server)** | Synchronized multi-room audio server and **Snapweb UI**.                                                                     | ![aarch64][aarch64-shield] ![amd64][amd64-shield] |
| **[HA Access Point](https://github.com/Stashchenko/hassio-addons/tree/main/ha-access-point)** | Create a dedicated Wi-Fi access point on Home Assistant with built-in DHCP, client routing, and an Ingress status dashboard. | ![aarch64][aarch64-shield] ![amd64][amd64-shield] |

---

## 🛠️ Add-on Highlights

### [HA Access Point](https://github.com/Stashchenko/hassio-addons/tree/main/ha-access-point)

A robust Wi-Fi access point add-on designed to connect wireless IoT devices and clients directly to your Home Assistant hardware. *(Originally based on the [Hassio-Access-Point](https://github.com/ex-ml/Hassio-Access-Point) project by Matt Longman, enhanced with a custom status web server and Ingress support)*.

* **Built-in Status Dashboard & Ingress:** Real-time monitoring of connected wireless clients, active IP leases, MAC addresses, and hostnames directly inside the Home Assistant UI via Ingress.
* **Advanced Networking & DHCP:** Integrated `hostapd` and `dnsmasq` stack with optional internet sharing (`MASQUERADE`), custom DNS routing, and mDNS reflection (`Avahi`) for seamless local discovery.
* **Granular Security Controls:** Built-in support for MAC address filtering (`allow_mac_addresses` / `deny_mac_addresses`) and flexible custom configuration overrides.

---

<img src="images/hass-ap/web.png" alt="WebUI" width="100%">

### [Snapcast Server](https://github.com/Stashchenko/hassio-addons/tree/main/snapcast-server)

A feature-packed Snapserver setup designed for seamless Home Assistant and Music Assistant integration.

* **Integrated Web Dashboard:** Includes the built-in [Snapweb](https://github.com/badaix/snapweb) web client directly accessible from your browser or Home Assistant Ingress/Sidebar.

    <img src="images/snapweb.png" alt="Snapweb Dashboard" width="100%">

* **Music Assistant Ready:** Fully compatible with Music Assistant dynamic audio streams (including default TCP stream auto-discovery).

    <img src="images/ma.png" alt="Music Assistant Integration" width="100%">

* **mDNS / Avahi Auto-Discovery:** Instant client discovery across your local network (ESP32 `libsnapcast`, Android, Linux, Snapclient).

* Equalizer for pulse audio is included, allowing you to tune the local DAC output without affecting other clients.

    <img src="images/eq.png" alt="EQ Dashboard" width="100%">

---

## 🐛 Issues & Support

If you encounter any bugs, have feature requests, or run into configuration issues:

* Open an issue in the **[GitHub Issue Tracker](https://github.com/stashchenko/hassio-addons/issues)**.
* Include relevant add-on logs from **Settings -> Add-ons -> [Add-on Name] -> Logs**.

---

## 📄 License

This repository is licensed under the Apache License 2.0.

[aarch64-shield]: https://img.shields.io/badge/aarch64-yes-brightgreen.svg?style=flat-square
[amd64-shield]: https://img.shields.io/badge/amd64-yes-brightgreen.svg?style=flat-square

pactl list short sinks          
0       alsa_output.usb-CSCTEK_USB_Audio_and_HID_A34004801402-00.analog-stereo  module-alsa-card.c      s16le 2ch 48000Hz       RUNNING
2       bluez_sink.D8_37_3B_5A_C6_41.a2dp_sink  module-bluez5-device.c  s16le 2ch 44100Hz       RUNNING
➜  ~

~ pactl info | grep "Default Sink"
Default Sink: alsa_output.usb-CSCTEK_USB_Audio_and_HID_A34004801402-00.analog-stereo

pactl set-default-sink alsa_output.usb-CSCTEK_USB_Audio_and_HID_A34004801402-00.analog-stereo
