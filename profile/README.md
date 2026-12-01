<p align="center">
  <img src="assets/steamling-social.png" alt="Steamling OS: a little red dragon absorbed in his handheld, beside the steamling wordmark" width="760">
</p>

<p align="center">
  <b>A handheld gaming operating system for Qualcomm Snapdragon devices.</b><br>
  Steam's gaming mode, Windows games through Proton, and a full Linux desktop, built for ARM.
</p>

<p align="center">
  <a href="https://github.com/Steamling/steamling/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/Steamling/steamling?label=release"></a>
  <img alt="Architecture: arm64" src="https://img.shields.io/badge/arch-arm64-informational">
  <a href="https://github.com/Steamling/steamling/blob/main/LICENSE.md"><img alt="License: GPL-2.0-or-later" src="https://img.shields.io/badge/license-GPL--2.0--or--later-blue"></a>
</p>

<p align="center">
  <a href="https://github.com/Steamling/steamling/releases/latest"><b>Download</b></a> ·
  <a href="https://github.com/Steamling/steamling/blob/main/docs/install.md"><b>Installation</b></a> ·
  <a href="https://github.com/Steamling/steamling/blob/main/docs/README.md"><b>Documentation</b></a> ·
  <a href="https://github.com/Steamling/steamling/releases"><b>Release notes</b></a> ·
  <a href="https://github.com/Steamling/steamling/issues"><b>Report a problem</b></a>
</p>

---

Steamling OS is a free, open-source operating system for handheld gaming devices built on
Qualcomm Snapdragon chips. It starts straight into Steam's gaming mode, runs Windows games through
Proton and the FEX x86 emulator, and keeps a complete Arch Linux ARM system underneath for desktop
use. Release 0.1.2 "Hatchling" is its first full release, with a ready-made image for every chip
it supports: the Retroid Pocket 6 is the reference device, and every other handheld has a test
build to try.

<img src="assets/headers/governor.png" alt="The steamling peeking up at a panel of sliders and switches" width="100%">

## Features

| | |
| --- | --- |
| **Game mode** | Steam's controller-first interface running on gamescope, the same session a Steam Deck uses |
| **Windows games on ARM** | Proton and FEX together, set up for each game automatically |
| **Tuned for each chip** | Steamling's own kernel, the Turnip Vulkan driver, a gaming CPU scheduler and fan control, configured per device family |
| **Governor** | A Quick Access Menu panel for per-game settings, performance, controls, display calibration and system management |
| **Updates over the air** | Signed system updates from Steamling's package repository, installed from game mode, with a snapshot taken before every one |
| **A stable base** | A tested snapshot of Arch Linux ARM that only moves forward with a Steamling release |
| **More than Steam** | Epic, GOG and Amazon games through Heroic, emulation through ES-DE, Android apps through Waydroid, and a KDE desktop |

<img src="assets/headers/devices.png" alt="The steamling pointing excitedly at a shelf of handhelds" width="100%">

## Supported devices

| Platform | Devices | Status | Image |
| --- | --- | --- | --- |
| Snapdragon 8 Gen 2 (SM8550) | **Retroid Pocket 6** (and TOP-DPAD), Retroid Pocket Nova, AYN Odin 2, Odin 2 Mini, Odin 2 Portal, AYN Thor, AYANEO Pocket ACE, DMG, DS, EVO and S | ⭐ **Reference device:** the Retroid Pocket 6. 🧪 The rest are test builds | **[Download](https://sourceforge.net/projects/steamling/files/0.1.2/steamling-sm8550-0.1.2-20261129-sd.img.xz/download)** |
| Snapdragon 865 (SM8250) | Retroid Pocket 5, Flip 2, Mini and Mini V2, AYN Thor Lite, MANGMI Air Y Pro and Pocket Max, AYANEO Pocket MICRO 2 | 🧪 Test builds | **[Download](https://sourceforge.net/projects/steamling/files/0.1.2/steamling-sm8250-0.1.2-20261130-sd.img.xz/download)** |
| Snapdragon 8 Gen 3 (SM8650) | AYANEO Pocket S2, KONKR Pocket FIT | 🧪 Test builds | **[Download](https://sourceforge.net/projects/steamling/files/0.1.2/steamling-sm8650-0.1.2-20261201-sd.img.xz/download)** |
| Snapdragon 8 Elite (SM8750) | AYN Odin 3, Odin 3 Portal, KONKR Pocket FIT Elite | 🧪 Test builds | **[Download](https://sourceforge.net/projects/steamling/files/0.1.2/steamling-sm8750-0.1.2-20261201-sd.img.xz/download)** |

One image covers every handheld on its chip and picks the right settings for yours when it
boots. Checksums and release notes are on the [latest release](https://github.com/Steamling/steamling/releases/latest), and every family can
also be [built from source](https://github.com/Steamling/steamling/blob/main/docs/building/README.md).
A test build has full device support and a published image, but nobody has reported back on it
yet. [Supported devices](https://github.com/Steamling/steamling/blob/main/docs/devices.md) has the
details, and how to help test one.

<img src="assets/headers/updating.png" alt="The steamling reaching up to catch an update parcel floating down on a parachute" width="100%">

## Releases and updates

Each release is published as an SD card image, with release notes on
[GitHub](https://github.com/Steamling/steamling/releases). Installing Steamling replaces the
handheld's bootloader with [OpenABL](https://github.com/OpenHandheldCollective/OpenABL), so read
the [installation guide](https://github.com/Steamling/steamling/blob/main/docs/install.md) first.

Once installed, Steamling keeps itself current: updates arrive from the package repository and
install from **Governor → System**, so a new release never needs a reflash. If an update causes
a problem, it can be rolled back with one button.

<img src="assets/headers/building.png" alt="The steamling in a yellow hard hat holding a wrench, beside gears and packages" width="100%">

## Under the hood

| Layer | Component |
| --- | --- |
| Session | Steam for ARM on [gamescope](https://github.com/ValveSoftware/gamescope) |
| Compatibility | [Proton](https://github.com/ValveSoftware/Proton) and [FEX-Emu](https://github.com/FEX-Emu/FEX) |
| Graphics | [Mesa](https://www.mesa3d.org/): Turnip (Vulkan) and freedreno (OpenGL) |
| Kernel | Linux, with Steamling's handheld patches built on [ROCKNIX](https://github.com/ROCKNIX/distribution) and [armada](https://github.com/armada-os/armada) |
| Desktop | [KDE Plasma Mobile](https://plasma-mobile.org/) |
| Base system | [Arch Linux ARM](https://archlinuxarm.org/), as a frozen snapshot |
| Bootloader | [OpenABL](https://github.com/OpenHandheldCollective/OpenABL) |

<img src="assets/headers/packages.png" alt="The steamling sending parcels down a conveyor to a handheld" width="100%">

## Repositories

| Repository | Purpose |
| --- | --- |
| [steamling](https://github.com/Steamling/steamling) | The operating system: build system, kernel, packages, device support and documentation |
| [packages](https://github.com/Steamling/packages) | The signed package repository installed systems update from |
| [base](https://github.com/Steamling/base) | The frozen Arch Linux ARM snapshot every build and installed system uses |

<img src="assets/headers/troubleshooting.png" alt="The steamling studying a bug through a magnifying glass" width="100%">

## Contributing

Bug reports, device testing and fixes are all welcome. The most useful help right now is trying
one of the test builds and reporting what works. See
[CONTRIBUTING.md](https://github.com/Steamling/steamling/blob/main/CONTRIBUTING.md) for how to
build, test on a device and submit a change.

Steamling builds on the work of many projects, among them Pocknix, ROCKNIX, armada, PortareOS,
Valve and Arch Linux ARM; [About Steamling](https://github.com/Steamling/steamling/blob/main/docs/about.md)
credits them in full. Steamling is licensed under
[GPL-2.0-or-later](https://github.com/Steamling/steamling/blob/main/LICENSE.md).

<sub>Steamling is an independent project and is not affiliated with Valve Corporation or with any
handheld manufacturer.</sub>
