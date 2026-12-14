<p align="center">
  <img src="assets/steamling-social.png" alt="Steamling: a little red dragon absorbed in his handheld, beside the steamling wordmark" width="760">
</p>

<p align="center">
  <b>A handheld gaming operating system for the Retroid Pocket 6.</b><br>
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

Steamling is a free, open-source operating system for the Retroid Pocket 6, Retroid's
Snapdragon 8 Gen 2 handheld. Turn it on and you land in Steam's game mode, the same one
the Steam Deck uses. Windows games run too, through Proton (Valve's tool for running Windows games
on Linux) and FEX (which lets the handheld's ARM chip run games made for PC chips). Underneath
there's a complete Linux system (Arch Linux ARM), with a desktop for when you want one. The
Retroid Pocket Nova is supported too, as a test build.

<img src="assets/headers/governor.png" alt="The steamling peeking up at a panel of sliders and switches" width="100%">

## Features

| | |
| --- | --- |
| **Game mode** | Steam's controller-friendly screens and menus, the same as on a Steam Deck |
| **Windows games** | Proton and FEX together, set up for each game automatically |
| **Tuned for the RP6** | Steamling's own system core, graphics drivers, and processor and fan settings, set up for the Retroid Pocket 6's Snapdragon 8 Gen 2 |
| **FSR 4 for DLSS games** | A game's DLSS setting runs FSR 4, FSR 3 or Snapdragon GSR 2 on the handheld's GPU instead, picked per game in Governor |
| **Governor** | Steamling's own menu inside Steam, for per-game settings, performance, controls, screen calibration and updates |
| **Updates over the internet** | Updates install from game mode, and a copy of the system is saved before each one so a bad update can be undone with one button |
| **Steady updates** | A fixed, tested set of Arch Linux ARM packages that only changes with a Steamling release, so a working handheld stays working |
| **More than Steam** | Epic, GOG and Amazon games through Heroic, emulation through ES-DE, Android apps through Waydroid, and a KDE desktop |

<img src="assets/headers/devices.png" alt="The steamling cheering beside his Retroid Pocket 6, docked and playing on a TV" width="100%">

## Supported devices

<table>
  <tr>
    <th align="left">Handheld</th>
    <th align="left">Status</th>
    <th align="center">Download (0.1.2)</th>
  </tr>
  <tr>
    <td><b>Retroid Pocket 6</b><br><sub>and the RP6 TOP-DPAD</sub></td>
    <td>⭐ <b>Reference device</b><br><sub>Game mode and desktop mode both work</sub></td>
    <td align="center"><a href="https://sourceforge.net/projects/steamling/files/0.1.2/steamling-sm8550-0.1.2-20261129-sd.img.xz/download"><img alt="Download from SourceForge" src="https://img.shields.io/badge/Download-SourceForge-FF6600?style=for-the-badge&logo=sourceforge&logoColor=white"></a><br><a href="https://sourceforge.net/projects/steamling/files/0.1.2/"><img alt="All files and mirrors" src="https://img.shields.io/badge/Mirrors_%26_checksum-SourceForge-555?style=flat-square&logo=sourceforge&logoColor=white"></a> <a href="https://github.com/Steamling/steamling/releases/latest"><img alt="Release notes on GitHub" src="https://img.shields.io/badge/Release_notes-GitHub-24292F?style=flat-square&logo=github&logoColor=white"></a></td>
  </tr>
  <tr>
    <td><b>Retroid Pocket Nova</b></td>
    <td>🧪 <b>Test build</b><br><sub>Ready to try, and we'd love your report</sub></td>
    <td align="center"><a href="https://sourceforge.net/projects/steamling/files/0.1.2/steamling-sm8550-0.1.2-20261129-sd.img.xz/download"><img alt="Download from SourceForge" src="https://img.shields.io/badge/Download-SourceForge-FF6600?style=for-the-badge&logo=sourceforge&logoColor=white"></a><br><a href="https://sourceforge.net/projects/steamling/files/0.1.2/"><img alt="All files and mirrors" src="https://img.shields.io/badge/Mirrors_%26_checksum-SourceForge-555?style=flat-square&logo=sourceforge&logoColor=white"></a> <a href="https://github.com/Steamling/steamling/releases/latest"><img alt="Release notes on GitHub" src="https://img.shields.io/badge/Release_notes-GitHub-24292F?style=flat-square&logo=github&logoColor=white"></a></td>
  </tr>
</table>

Each handheld gets its own settings automatically the first time it boots, so just grab the
download for yours. The big orange button downloads the SD card image; **Mirrors & checksum** has
other mirrors and the file's sha256, and **Release notes** says what's new. You can also
[build it yourself](https://github.com/Steamling/steamling/blob/main/docs/building/README.md).

The Nova is a test build: the image is ready and should start, but nobody has told us yet how
Steamling runs on it. [Supported devices](https://github.com/Steamling/steamling/blob/main/docs/devices.md)
explains what to report if you own one.

<img src="assets/headers/updating.png" alt="The steamling reaching up to catch an update parcel floating down on a parachute" width="100%">

## Releases and updates

Each release is an SD card image (one file you write onto a microSD card), with release notes on
[GitHub](https://github.com/Steamling/steamling/releases). Installing Steamling replaces the
handheld's bootloader, the small program that decides what starts when you turn it on, with
[OpenABL](https://github.com/OpenHandheldCollective/OpenABL), which can start Android or
Steamling. Read the [installation guide](https://github.com/Steamling/steamling/blob/main/docs/install.md)
first.

Once installed, Steamling keeps itself up to date: updates install from **Governor → System**, so
you never have to write a new card for a new release. If an update causes a problem, it can be
undone with one button.

<img src="assets/headers/building.png" alt="The steamling in a yellow hard hat holding a wrench, beside gears and packages" width="100%">

## Under the hood

| Layer | Component |
| --- | --- |
| Session | Steam for ARM on [gamescope](https://github.com/ValveSoftware/gamescope) |
| Compatibility | [Proton](https://github.com/ValveSoftware/Proton) and [FEX-Emu](https://github.com/FEX-Emu/FEX) |
| Graphics | [Mesa](https://www.mesa3d.org/): Turnip (Vulkan) and freedreno (OpenGL) |
| Upscaling | [NeuralScale](https://github.com/Steamling/neuralscale), from Winlator-NeuralScale |
| Kernel | Linux, with Steamling's handheld patches built on [ROCKNIX](https://github.com/ROCKNIX/distribution) and [armada](https://github.com/armada-os/armada) |
| Desktop | [KDE Plasma Mobile](https://plasma-mobile.org/) |
| Base system | [Arch Linux ARM](https://archlinuxarm.org/), as a frozen snapshot |
| Bootloader | [OpenABL](https://github.com/OpenHandheldCollective/OpenABL) |

<img src="assets/headers/docs.png" alt="The steamling sitting with an open book in his lap" width="100%">

## Documentation

| Guide | What it covers |
| --- | --- |
| [Supported devices](https://github.com/Steamling/steamling/blob/main/docs/devices.md) | The RP6 and Nova, docking, the gyro, the NPU, and how to help test the Nova |
| [Install guide](https://github.com/Steamling/steamling/blob/main/docs/install.md) | Putting Steamling on an SD card, and the first start |
| [Install to internal storage](https://github.com/Steamling/steamling/blob/main/docs/install-to-internal.md) | Faster loading, uninstalling, and going back to Android |
| [Governor](https://github.com/Steamling/steamling/blob/main/docs/governor.md) | Steamling's menu in Steam |
| [NPU runtime](https://github.com/Steamling/steamling/blob/main/docs/npu.md) | Fetching Qualcomm's NPU runtime, for FSR 4 Lite on the NPU |
| [Emulation](https://github.com/Steamling/steamling/blob/main/docs/emulation-setup.md) | Playing older consoles' games with ES-DE |
| [Heroic Games Launcher](https://github.com/Steamling/steamling/blob/main/docs/heroic.md) | Epic, GOG and Amazon games |
| [Android apps](https://github.com/Steamling/steamling/blob/main/docs/waydroid.md) | Running Android apps with Waydroid |
| [Updating Steamling](https://github.com/Steamling/steamling/blob/main/docs/updating.md) | System updates, and what they cover |
| [Snapshots and rollback](https://github.com/Steamling/steamling/blob/main/docs/snapshots.md) | Undoing an update that broke something |
| [Recovering the bootloader](https://github.com/Steamling/steamling/blob/main/docs/recovering-the-bootloader.md) | Putting OpenABL 1.2 back on a handheld that updated to 1.3 and stopped starting Steamling |
| [Known issues](https://github.com/Steamling/steamling/blob/main/docs/known-issues.md) | What doesn't work yet |
| [Building Steamling](https://github.com/Steamling/steamling/blob/main/docs/building/README.md) | Building the system yourself, from nothing to an SD card image |

<img src="assets/headers/packages.png" alt="The steamling sending parcels down a conveyor to a handheld" width="100%">

## Repositories

| Repository | Purpose |
| --- | --- |
| [steamling](https://github.com/Steamling/steamling) | The operating system: build system, kernel, packages, device support and documentation |
| [packages](https://github.com/Steamling/packages) | The signed package repository installed systems update from |
| [base](https://github.com/Steamling/base) | The frozen Arch Linux ARM snapshot every build and installed system uses |
| [neuralscale](https://github.com/Steamling/neuralscale) | The upscaler behind Governor's NeuralScale tab, Steamling's Linux port of Winlator-NeuralScale |

<img src="assets/headers/troubleshooting.png" alt="The steamling studying a bug through a magnifying glass" width="100%">

## Contributing

Bug reports, device testing and fixes are all welcome. The most useful help right now is trying
Steamling on a Retroid Pocket Nova and reporting what works. See
[CONTRIBUTING.md](https://github.com/Steamling/steamling/blob/main/CONTRIBUTING.md) for how to
build, test on a device and submit a change.

Steamling builds on the work of many projects, among them Pocknix, ROCKNIX, armada, PortareOS,
Valve and Arch Linux ARM; [About Steamling](https://github.com/Steamling/steamling/blob/main/docs/about.md)
credits them in full. Steamling is licensed under
[GPL-2.0-or-later](https://github.com/Steamling/steamling/blob/main/LICENSE.md).

<sub>Steamling is an independent project and is not affiliated with Valve Corporation or with any
handheld manufacturer.</sub>
