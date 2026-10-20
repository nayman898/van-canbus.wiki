# Build documentation

[Project home](https://github.com/nayman898/van-canbus/wiki/Home)

These notes describe the engine-monitoring system as it is being built. A
working bench circuit, a proposed vehicle circuit, and a reserved connector pin
are different stages of the project; each guide identifies which it describes.

**For a first build, follow [Getting started](https://github.com/nayman898/van-canbus/wiki/Getting-Started).** It covers
receiver choice, minimum parts, software downloads, wiring and expected results.

## If you want to see how it is being built

Start with [build progress](https://github.com/nayman898/van-canbus/wiki/Build-Progress), then read the
[hardware guide](https://github.com/nayman898/van-canbus/wiki/Hardware) and [harness plan](https://github.com/nayman898/van-canbus/wiki/Harness-and-Power).
They cover the parts, the first sensor circuit, the two-plug layout, and the
work still needed before installation.

## If you want to reproduce the bench setup

1. Gather the [bench hardware](https://github.com/nayman898/van-canbus/wiki/Hardware#bench-parts).
2. Clone and build the [firmware](https://github.com/nayman898/van-canbus/wiki/Firmware).
3. Follow the [bench wiring and bring-up](https://github.com/nayman898/van-canbus/wiki/Bench-Setup).
4. Install and start the [laptop tools](https://github.com/nayman898/van-canbus/wiki/Laptop-Tools).
5. Compare the readings with the [CAN protocol](https://github.com/nayman898/van-canbus/wiki/CAN-Protocol).

For direct phone viewing without a PC or Pi, use the
[Android app guide](https://github.com/nayman898/van-canbus/wiki/Android-App): APK installation, U2C connection,
coolant and fuel display, CSV logging/export, and troubleshooting. In the wiki,
this is the **Android dashboard** sidebar entry (`Android-App`).

Vehicle-power tests are a later stage in the [harness plan](https://github.com/nayman898/van-canbus/wiki/Harness-and-Power),
not a prerequisite for reproducing the USB-powered bench network.

## Where to find each kind of information

| Information | Maintained in |
| --- | --- |
| First setup and choice of display | [Getting started](https://github.com/nayman898/van-canbus/wiki/Getting-Started) |
| Parts and sensor circuit | [Hardware](https://github.com/nayman898/van-canbus/wiki/Hardware) |
| Ford 400M CoilX RPM input | [RPM circuit](https://github.com/nayman898/van-canbus/wiki/RPM-Input) |
| GlowShift senders and calibration | [GlowShift inputs](https://github.com/nayman898/van-canbus/wiki/GlowShift-Inputs) |
| Three-channel pressure input board | [Circuit and assembly](https://github.com/nayman898/van-canbus/wiki/GlowShift-Circuit) |
| Single fuel sender, isolated bench circuit and calibration | [Fuel level](https://github.com/nayman898/van-canbus/wiki/Fuel-Level) |
| Board-to-board bench wiring | [Bench setup](https://github.com/nayman898/van-canbus/wiki/Bench-Setup) |
| External connector cavity assignments | [Harness plan](https://github.com/nayman898/van-canbus/wiki/Harness-and-Power) |
| Firmware build and source organization | [Firmware](https://github.com/nayman898/van-canbus/wiki/Firmware) |
| CAN IDs and byte layouts | [CAN protocol](https://github.com/nayman898/van-canbus/wiki/CAN-Protocol) |
| Python commands and dashboard behavior | [Laptop tools](https://github.com/nayman898/van-canbus/wiki/Laptop-Tools) |
| Completed work and open design decisions | [Build progress](https://github.com/nayman898/van-canbus/wiki/Build-Progress) |
| Phone dashboard and CSV recording | [Android app](https://github.com/nayman898/van-canbus/wiki/Android-App) |
| ESP32 Wi-Fi viewing, RAM CSV snapshots and optional SD | [ESP32 logger](https://github.com/nayman898/van-canbus/wiki/ESP32-Logger) |
| Current case STLs, fit tests and editable dimensions | [Printed cases](https://github.com/nayman898/van-canbus/wiki/Printed-Cases) |
| Automated tests, build downloads, and maintenance | [Automation](https://github.com/nayman898/van-canbus/wiki/Automation) |
| Generated GitHub wiki | [Wiki publishing](https://github.com/nayman898/van-canbus/wiki/Wiki-Publishing) |

---

Maintained in [docs/README.md](https://github.com/nayman898/van-canbus/blob/main/docs/README.md). Edit the repository documentation and re-export to update this page.
