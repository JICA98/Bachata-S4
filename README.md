<!--
SPDX-FileCopyrightText: 2026 shadPS4 Emulator Project
SPDX-License-Identifier: GPL-2.0-or-later
-->

<p align="center">
  <img src="https://raw.githubusercontent.com/JICA98/Bachata-S4/250a96557a5b29ee80bd3b62b151811d19884420/assets/bachata-s4-logo.png" alt="Bachata S4 logo" width="176">
</p>

<h1 align="center">Bachata S4</h1>
<p align="center">
  <strong>Experimental PlayStation 4 and PlayStation 5 emulation for ARM64 devices.</strong>
  <br>
  PS4 on Android and iOS · PS5 on Android (early)
  <br>
  Powered by <a href="https://github.com/shadps4-emu/shadPS4">shadPS4</a> for PS4,
  the <a href="https://github.com/JICA98/bachata-s5-core">Bachata S5 core</a>
  (based on <a href="https://github.com/KytyPS5/KytyPS5">KytyPS5</a>) for PS5,
  FEX, a managed Linux runtime, and Vulkan.
</p>

> [!IMPORTANT]
> **This is the Bachata S4 release repository.** It hosts releases, compatibility
> information, documentation, and community coordination; it is not the maintained
> emulator core source repository.
>
> The maintained emulator core fork has moved to
> **[`zenithblue-oss/shadps4-arm64`](https://github.com/zenithblue-oss/shadps4-arm64)**.
> Core source development and contributions belong in that repository.

<p align="center">
  <a href="https://play.google.com/store/apps/details?id=com.bachatas4.android">
  <img
    alt="Bachata S4 Google Play version"
    src="https://img.shields.io/endpoint?url=https%3A%2F%2Fplay.rajkumaar.co.in%2Fversion%3Fid%3Dcom.bachatas4.android&style=for-the-badge&label=Google%20Play"
  >
</a>
  <a href="https://apps.apple.com/in/app/bachatas4-emulator/id6822708927">
  <img
    alt="Download on the App Store"
    src="https://img.shields.io/badge/App_Store-Download-0D96F6?style=for-the-badge&logo=apple&logoColor=white"
  >
</a>
  <a href="https://github.com/JICA98/Bachata-S4/releases">
  <img
    alt="Latest Android GitHub release"
    src="https://img.shields.io/github/v/release/JICA98/Bachata-S4?include_prereleases&sort=date&filter=%21jit-%2A&style=for-the-badge&logo=android&logoColor=white&label=GitHub%20Android&color=3DDC84"
  >
</a>
  <a href="https://github.com/JICA98/Bachata-S4/releases?q=jit&expanded=true">
  <img
    alt="Latest iOS GitHub release"
    src="https://img.shields.io/github/v/release/JICA98/Bachata-S4?include_prereleases&sort=date&filter=jit-%2A&style=for-the-badge&logo=apple&logoColor=white&label=GitHub%20iOS&color=0D96F6"
  >
</a>
  <a href="https://github.com/JICA98/Bachata-S4/releases">
  <img
    alt="GitHub release downloads"
    src="https://img.shields.io/github/downloads/JICA98/Bachata-S4/total?style=for-the-badge&logo=github&logoColor=white&label=Downloads"
  >
</a>
  <a href="https://t.me/bachatas4emulator">
    <img alt="Join Bachata S4 on Telegram" src="https://img.shields.io/badge/Telegram-Join_chat-26A5E4?style=for-the-badge&logo=telegram&logoColor=white">
  </a>
</p>

<p align="center">
  <a href="https://bachatas4.games/">
    <img alt="Live compatibility database" src="https://img.shields.io/badge/Compatibility-Live_database-6f42c1?style=flat-square">
  </a>
  <img alt="Android 12 or newer" src="https://img.shields.io/badge/Android-12%2B-3DDC84?style=flat-square&logo=android&logoColor=white">
  <img alt="ARM64" src="https://img.shields.io/badge/ABI-arm64--v8a-0f172a?style=flat-square">
  <a href="LICENSE">
    <img alt="GPL-2.0-or-later" src="https://img.shields.io/github/license/JICA98/Bachata-S4?style=flat-square">
  </a>
</p>

<p align="center">
  <a href="https://bachatas4.games/">Compatibility</a>
  ·
  <a href="https://github.com/JICA98/Bachata-S4-Compatibility/issues">Game compatibility discussions</a>
  ·
  <a href="https://github.com/JICA98/Bachata-S4/issues">App issues</a>
  ·
  <a href="https://github.com/JICA98/Bachata-S4/releases">Releases</a>
  ·
  <a href="#build-from-source">Build guide</a>
  ·
  <a href="https://github.com/JICA98/Bachata-S4-Compatibility">Compatibility data</a>
  ·
  <a href="#support--donate">Support / Donate</a>
</p>

> [!IMPORTANT]
> **Bachata S4 is experimental software.**
>
> Compatibility and performance can vary significantly by game, emulator release, device,
> Android version, thermal state, and selected graphics driver. A game reaching gameplay
> on one configuration does **not** guarantee that it will work on another.
>
> Bachata S4 does **not** distribute games, firmware, decryption keys, licenses, or other
> copyrighted console files. You must provide and use only software and content that you
> legally own or are otherwise legally entitled to use.

---

## 📰 Latest news

- **PlayStation 5 games on Android (early).** Since 0.2.8, Bachata S4 also runs PS5 games
  through the [Bachata S5 core](https://github.com/JICA98/bachata-s5-core), our fork of
  [KytyPS5 Plus](https://github.com/erickmendes22/KytyPS5Plus-Android). PS5 support is at a
  very early stage: *Demon's Souls* (`PPSA01341`) reaches its first area at single-digit
  frame rates on a Snapdragon 8 Gen 3 device. Expect crashes, wrong pictures and low
  performance.
- **Bachata S4 is on iOS.** Get it from the App Store:
  **[Download Bachata S4 Emulator for iOS](https://apps.apple.com/in/app/bachatas4-emulator/id6822708927)**.
  iOS builds are also published on [GitHub Releases](https://github.com/JICA98/Bachata-S4/releases)
  under `jit-*` tags.
- **Android builds** ship on Google Play and GitHub Releases. The badges above always show
  the current Android and iOS versions.
- **Compatibility reports are submitted from inside the app.** After playing, open the
  session menu (PS button) to review and submit a community report with screenshots and logs.

---

## What is Bachata S4?

Bachata S4 is a PlayStation 4 and PlayStation 5 emulator for modern ARM64 devices. It
adapts the [shadPS4](https://github.com/shadps4-emu/shadPS4) emulator for PS4 games and
the [Bachata S5 core](https://github.com/JICA98/bachata-s5-core), a fork of
[KytyPS5 Plus](https://github.com/erickmendes22/KytyPS5Plus-Android), for PS5 games. PS4
games run on Android and iOS (App Store); PS5 games currently run on Android only. On
Android it combines:

- the **shadPS4 emulator core** for PS4 titles;
- the **Bachata S5 core** for PS5 titles (early, experimental);
- **FEX-based x86-64 guest execution** on ARM64 hardware;
- a reproducibly built, managed **Debian/glibc runtime**;
- Android display, audio, input, and lifecycle integration;
- Vulkan rendering through a compatible **system driver**, **Mesa Turnip**, or another
  explicitly selected custom driver;
- a mobile game library, per-game settings, touch controls, and physical-controller
  support.

Emulator core source, runtime inputs and pinned upstream revisions are maintained in
[`zenithblue-oss/shadps4-arm64`](https://github.com/zenithblue-oss/shadps4-arm64)
(see [`runtime/locks`](https://github.com/zenithblue-oss/shadps4-arm64/tree/main/runtime/locks)).

---

## 🎮 Game compatibility

Compatibility is evidence-based and specific to the exact emulator release, device, GPU,
Android version, guest backend, and graphics driver used by the tester.

The live source of truth is the
**[Bachata S4 compatibility website](https://bachatas4.games/)**.
Structured report data, screenshots, and compressed logs are maintained separately in
**[`JICA98/Bachata-S4-Compatibility`](https://github.com/JICA98/Bachata-S4-Compatibility)**.

**Snapshot (30 Nov 2026): 126 tested games — 5 Playable · 76 In-game · 9 Menus · 13 Boots · 23 Nothing**
<br>
335 reports from 133 devices. Regional releases of one game (separate CUSA serials) count
as one game. Live numbers are always on the [website](https://bachatas4.games/).
The database lists PS4 titles (CUSA serials); PS5 titles are not tracked there yet.

<!-- compatibility-games-start -->
A selection of well-known titles that reach gameplay. Open a game for every report,
device, driver and FPS measurement behind its status.

| Screenshot | Game | Serial(s) | Status |
|---|---|---|---|
| <a href="https://bachatas4.games/games/CUSA01022/"><img src="https://bachatas4.games/evidence/assets/CUSA01022/s_6764b3ac60a4467499f2b065ba0250a9/screenshots/03.webp" alt="DmC Devil May Cry: Definitive Edition screenshot" width="160"></a> | **[DmC Devil May Cry™: Definitive Edition](https://bachatas4.games/games/CUSA01022/)** | `CUSA01022` | 🟢 **Playable** |
| <a href="https://bachatas4.games/games/CUSA01410/"><img src="https://bachatas4.games/evidence/assets/CUSA01410/s_cb5dd3e87a2e4f12a39d2647ca073c36/screenshots/03.webp" alt="Transformers: Devastation screenshot" width="160"></a> | **[Transformers: Devastation](https://bachatas4.games/games/CUSA01410/)** | `CUSA01410` | 🟢 **Playable** |
| <a href="https://bachatas4.games/games/CUSA00038/"><img src="https://bachatas4.games/evidence/assets/CUSA00038/20260906T092838Z-v0-2-1-oneplus-13-snapdragon-8-elite-turnip-gen8-v4-26-3-0-devel/screenshots/03.webp" alt="RESOGUN screenshot" width="160"></a> | **[RESOGUN™](https://bachatas4.games/games/CUSA00038/)** | `CUSA00038` | 🟢 **Playable** |
| <a href="https://bachatas4.games/games/CUSA01073/"><img src="https://bachatas4.games/evidence/assets/CUSA01073/s_49afea01fe6a4cbc920ed4a273e01c43/screenshots/03.webp" alt="Ratchet & Clank: The Bouncer Weapon screenshot" width="160"></a> | **[Ratchet & Clank™: The Bouncer Weapon](https://bachatas4.games/games/CUSA01073/)** | `CUSA01073` | 🟢 **Playable** |
| <a href="https://bachatas4.games/games/CUSA12781/"><img src="https://bachatas4.games/evidence/assets/CUSA12781/s_4e49dd5279b54e6191189c5e8d6f236e/screenshots/03.webp" alt="Fist of the North Star: Lost Paradise screenshot" width="160"></a> | **[Fist of the North Star: Lost Paradise](https://bachatas4.games/games/CUSA12781/)** | `CUSA12781` | 🟢 **Playable** |
| <a href="https://bachatas4.games/games/CUSA00900/"><img src="https://bachatas4.games/evidence/assets/CUSA00900/s_09a69b9f35ff4bd28ec4d37c5cfc06ab/screenshots/03.webp" alt="Bloodborne screenshot" width="160"></a> | **[Bloodborne](https://bachatas4.games/games/CUSA00900/)** | `CUSA00900` · `CUSA03173` | 🔵 **In-game** |
| <a href="https://bachatas4.games/games/CUSA01715/"><img src="https://bachatas4.games/evidence/assets/CUSA01715/s_add2bd7e57984e1c9dcac149e13f6978/screenshots/03.webp" alt="God of War III Remastered screenshot" width="160"></a> | **[God of War III Remastered](https://bachatas4.games/games/CUSA01715/)** | `CUSA01715` · `CUSA01716` · `CUSA01740` · `CUSA01623` | 🔵 **In-game** |
| <a href="https://bachatas4.games/games/CUSA00552/"><img src="https://bachatas4.games/evidence/assets/CUSA00552/s_ade799b029e24abda28bc677afe6620f/screenshots/03.webp" alt="The Last of Us Remastered screenshot" width="160"></a> | **[The Last of Us Remastered](https://bachatas4.games/games/CUSA00552/)** | `CUSA00552` · `CUSA00556` | 🔵 **In-game** |
| <a href="https://bachatas4.games/games/CUSA02320/"><img src="https://bachatas4.games/evidence/assets/CUSA02320/s_04609e75b10c4d989421c22af474d221/screenshots/03.webp" alt="Uncharted: The Nathan Drake Collection screenshot" width="160"></a> | **[Uncharted: The Nathan Drake Collection™](https://bachatas4.games/games/CUSA02320/)** | `CUSA02320` | 🔵 **In-game** |
| <a href="https://bachatas4.games/games/CUSA00076/"><img src="https://bachatas4.games/evidence/assets/CUSA00076/s_e25db1385c974a9390ee08f115fc9b62/screenshots/03.webp" alt="The Order: 1886 screenshot" width="160"></a> | **[The Order: 1886](https://bachatas4.games/games/CUSA00076/)** | `CUSA00076` | 🔵 **In-game** |
| <a href="https://bachatas4.games/games/CUSA00223/"><img src="https://bachatas4.games/evidence/assets/CUSA00223/20260906T111720Z-v0-2-1-oneplus-13-snapdragon-8-elite-turnip-gen8-v4-26-3-0-devel/screenshots/03.webp" alt="inFAMOUS Second Son screenshot" width="160"></a> | **[inFAMOUS Second Son™](https://bachatas4.games/games/CUSA00223/)** | `CUSA00223` · `CUSA00004` | 🔵 **In-game** |
| <a href="https://bachatas4.games/games/CUSA08692/"><img src="https://bachatas4.games/evidence/assets/CUSA08692/20260802T043608Z-v0-1-6-oneplus-13-snapdragon-8-elite-mesa-turnip-26-3-0-devel/screenshots/02.webp" alt="Dark Souls: Remastered screenshot" width="160"></a> | **[Dark Souls: Remastered](https://bachatas4.games/games/CUSA08692/)** | `CUSA08692` | 🔵 **In-game** |
| <a href="https://bachatas4.games/games/CUSA00003/"><img src="https://bachatas4.games/evidence/assets/CUSA00003/s_2809b2f4da3e4eb88046bdb34a92e309/screenshots/03.webp" alt="DRIVECLUB screenshot" width="160"></a> | **[DRIVECLUB](https://bachatas4.games/games/CUSA00003/)** | `CUSA00003` · `CUSA00093` | 🔵 **In-game** |
| <a href="https://bachatas4.games/games/CUSA01130/"><img src="https://bachatas4.games/evidence/assets/CUSA01130/s_efc6b427f26e440f9858fddf7b480ce2/screenshots/03.webp" alt="Gravity Rush Remastered screenshot" width="160"></a> | **[Gravity Rush Remastered](https://bachatas4.games/games/CUSA01130/)** | `CUSA01130` · `CUSA01113` | 🔵 **In-game** |
| <a href="https://bachatas4.games/games/CUSA06638/"><img src="https://bachatas4.games/evidence/assets/CUSA06638/s_2a859d6c1bf14544a504aaf49643e6ab/screenshots/03.webp" alt="Persona 5 screenshot" width="160"></a> | **[Persona 5](https://bachatas4.games/games/CUSA06638/)** | `CUSA06638` | 🔵 **In-game** |
| <a href="https://bachatas4.games/games/CUSA07010/"><img src="https://bachatas4.games/evidence/assets/CUSA07010/s_cc962fa9f76248ea80806202a4b1b3e5/screenshots/03.webp" alt="Sonic Mania screenshot" width="160"></a> | **[Sonic Mania](https://bachatas4.games/games/CUSA07010/)** | `CUSA07010` · `CUSA07023` | 🔵 **In-game** |
<!-- compatibility-games-end -->

> [!NOTE]
> **In-game does not mean fully playable.** It means controllable gameplay was reached in
> at least one recorded configuration. Completion, long-session stability, correct
> rendering, audio, input, and performance may still have major problems. A status describes
> specific recorded tests and is not a guarantee for other devices.
>
> Click any thumbnail or title to open the game's compatibility page.

<!-- compatibility-status-table-start -->
| Status | Games (30 Nov 2026) |
|---|---:|
| `playable` | 5 |
| `ingame` | 76 |
| `menus` | 9 |
| `boots` | 13 |
| `nothing` | 23 |
<!-- compatibility-status-table-end -->

### Status meanings

| Status | Meaning |
|---|---|
| **Playable** | Suitable for normal play in the tested configuration, with no major blocker found. |
| **In-game** | Reaches controllable gameplay, but completion and full stability are not verified. |
| **Menus** | Reaches menus or title screens but not controllable gameplay. |
| **Boots** | Starts and produces meaningful output before an early blocker. |
| **Nothing** | Crashes, hangs, or fails to produce useful output in the tested configuration. |

---

## How the Android runtime works

```mermaid
flowchart LR
    A["User-owned PS4/PS5 homebrew or legal dump"] --> B["Bachata S4 Android frontend"]
    B --> C["shadPS4 emulator core (PS4)"]
    B --> L["Bachata S5 core (PS5, early)"]
    L --> D
    L --> F
    C --> D["FEX x86-64 → ARM64 guest execution"]
    C --> E["Managed Debian / glibc runtime"]
    C --> F["Vulkan rendering"]
    F --> G["Android system Vulkan driver"]
    F --> H["Selected Mesa Turnip or custom driver"]
    F --> K["Vortek transport over the system Vulkan driver"]
    B --> I["Touch controls / physical controller"]
    B --> J["Android display, audio and lifecycle integration"]
```

Every compatibility report records the active backend and driver. Performance from one
phone or driver must not be generalized to every Android device.

---

## Features

- PS4 and PS5 emulation frontend designed for **ARM64 Android**
- shadPS4 core integrated with an Android-focused runtime
- Early PS5 game support through the Bachata S5 core (KytyPS5-based)
- FEX guest execution for x86-64 workloads
- Vulkan rendering through system, Turnip, or selected custom drivers
- Vortek-based Vulkan integration paths
- Game library with cover artwork and metadata
- Per-game settings and graphics-driver selection
- Configurable touch controls
- Physical-controller mapping
- Session logs and diagnostic export
- Release-, device-, and driver-specific compatibility reports
- Screenshot- and log-backed public testing workflow
- Google Play and source-built distribution paths
- Open-source code under GPL-2.0-or-later

---

## Requirements (Android)

| Item | Requirement |
|---|---|
| Operating system | Android 12 or newer — API 31+ |
| CPU architecture | `arm64-v8a` |
| Graphics | Vulkan-capable GPU and compatible driver |
| Recommended hardware | Recent high-end Snapdragon/Adreno device |
| Storage | Sufficient space for the app, runtime, shaders, and user-provided content |
| Content | User-owned PS4/PS5 homebrew or legally dumped software only |

Compatibility can differ substantially between devices that appear similar. Check reports
from the same SoC, GPU generation, Android version, and driver family whenever possible.

For iOS requirements, see the
[App Store listing](https://apps.apple.com/in/app/bachatas4-emulator/id6822708927) and the
notes of the latest `jit-*` release on GitHub.

---

## Download

### Google Play — recommended

The supported Google Play build is the easiest installation path and directly supports
continued development, device testing, and compatibility work.

**[Install Bachata S4 from Google Play](https://play.google.com/store/apps/details?id=com.bachatas4.android)**

### App Store (iOS)

Bachata S4 is also available on iOS.

**[Install Bachata S4 Emulator from the App Store](https://apps.apple.com/in/app/bachatas4-emulator/id6822708927)**

### GitHub

Source-linked project builds, release notes, checksums, and downloadable artifacts are
available under **[GitHub Releases](https://github.com/JICA98/Bachata-S4/releases)**.
Android releases use `v*` tags; iOS releases use `jit-*` tags.

> [!NOTE]
> The GitHub download badge counts GitHub release assets only. It does not include Google
> Play installations.

---

## Quick start

1. Install Bachata S4 from Google Play or a trusted project release.
2. Open the app and complete the initial runtime setup.
3. Select the graphics driver appropriate for the device.
4. Import user-owned homebrew or a legally dumped title.
5. Launch the title and allow initial shader or pipeline compilation to complete.
6. Compare the result with the [live compatibility database](https://bachatas4.games/).
7. Share your result: open the session menu (PS button) to submit a compatibility report.
   For app bugs, include the Bachata S4 release, phone, Android version, selected driver,
   reproduction steps, and sanitized session log.

Bachata S4 does not provide PS4 or PS5 games, firmware, licenses, decryption keys, or
copyrighted system files.

---

## Graphics-driver policy

Turnip drivers are **not bundled inside the APK**. They are installed after application
setup from the project’s trusted driver feed or imported from a local compatible ZIP.

The exact driver name, version, build, and source must be recorded in compatibility
reports. A filename, Vulkan API version, Android version, or GPU model is not a substitute
for the actual Turnip version.

Runtime and packaging rules live with the source in
[`zenithblue-oss/shadps4-arm64`](https://github.com/zenithblue-oss/shadps4-arm64).

---

## Compatibility data architecture

The website and its compatibility evidence live in two places:

```text
JICA98/Bachata-S4 (gh-pages branch)
├── compatibility-site/                  # Static frontend (pages, CSS, JS)
├── scripts/
│   ├── build_site.py                    # Builds the static site and data index
│   └── site_audit.py                    # Checks the built site before deploy
└── .github/workflows/deploy-site.yml    # Builds and deploys bachatas4.games

JICA98/Bachata-S4-Compatibility
├── games/
│   └── CUSAxxxxx/
│       ├── game.json                    # Stable title metadata
│       └── reports/
│           └── <immutable-report>.json  # One file per test
└── assets/
    └── CUSAxxxxx/<report-id>/
        ├── screenshots/
        └── logs/
```

Every CUSA serial gets its own page at `bachatas4.games/games/CUSAxxxxx/`. The home page
shows regional releases of the same game as a single entry. The site is rebuilt on every
change to the `gh-pages` branch and on a schedule, so new reports appear without manual
deploys.

---

## Submit a compatibility report

The easiest way is from inside the app:

1. Install an official Bachata S4 build (Google Play or GitHub Releases).
2. Play the game as far as it goes.
3. Open the session menu (PS button) and choose **Submit compatibility report**.
4. Review the status, notes, screenshots, and logs, then submit.

Submitted reports are moderated into
[`JICA98/Bachata-S4-Compatibility`](https://github.com/JICA98/Bachata-S4-Compatibility) and
appear on the website after the next rebuild. Manual, pull-request-based submissions are
described in that repository's
[contributing guide](https://github.com/JICA98/Bachata-S4-Compatibility/blob/main/CONTRIBUTING.md).

A useful report includes:

- official Bachata S4 release tag and exact commit;
- CUSA serial and game/update version;
- exact phone model, SoC, GPU, RAM, and Android version;
- guest backend;
- graphics-driver type, exact version, build, and source;
- the furthest status actually observed;
- clear reproduction notes and known problems;
- representative screenshots;
- sanitized compressed session logs;
- FPS measurements only when the sampling method is recorded.

---

## Build from source

The open-source emulator core and runtime are in
[`zenithblue-oss/shadps4-arm64`](https://github.com/zenithblue-oss/shadps4-arm64).
Build instructions and requirements are maintained there; this repository only publishes
releases and compatibility information.

The managed Linux runtime can be built and checked from that repository with:

```bash
git submodule update --init --recursive --jobs 8
runtime/scripts/build-runtime-debian.sh
node runtime/tests/verify-runtime.mjs runtime/locks/components.lock.json
node runtime/tests/verify-no-bundled-turnip.mjs runtime/build/rootfs
```

Do not copy commands from old releases or third-party guides without checking the
current instructions in the source repository.

---

## Project status

Bachata S4 is not a finished or universal PS4 or PS5 emulator. PS5 support in particular is
at an early stage. A title may:

- fail before rendering;
- reach only menus or partial gameplay;
- have missing graphics, audio, or input;
- run slowly on current mobile hardware;
- behave differently across Android versions or drivers;
- regress or improve between emulator releases;
- require game-specific emulator work.

Public compatibility testing helps determine whether a blocker belongs to guest execution,
kernel/HLE behavior, graphics, audio, input, runtime packaging, or Android integration.

---

## Issues and contributions

- **App bugs and feature requests:**
  [github.com/JICA98/Bachata-S4/issues](https://github.com/JICA98/Bachata-S4/issues)
- **Game compatibility discussions, data, and report pull requests:**
  [github.com/JICA98/Bachata-S4-Compatibility](https://github.com/JICA98/Bachata-S4-Compatibility)
- **Emulator core and runtime source:**
  [zenithblue-oss/shadps4-arm64](https://github.com/zenithblue-oss/shadps4-arm64)
- **Contributing guide:**
  [`CONTRIBUTING.md`](CONTRIBUTING.md)
- **PS5 core source:**
  [JICA98/bachata-s5-core](https://github.com/JICA98/bachata-s5-core)
- **Upstream emulators:**
  [shadps4-emu/shadPS4](https://github.com/shadps4-emu/shadPS4) (PS4) ·
  [KytyPS5/KytyPS5](https://github.com/KytyPS5/KytyPS5) (PS5)

Before opening a new game discussion in the compatibility repository, search for its exact CUSA ID. One canonical issue is
used per game so that reports from different releases, phones, and drivers remain in one
conversation.

---

## FAQ

### Does Bachata S4 include PS4 or PS5 games?

No. Bachata S4 includes no games or copyrighted console content. Users must provide
software they legally own or open-source homebrew.

### Does “In-game” mean a title is fully playable?

No. It means controllable gameplay was reached in a specific recorded environment. Check
the report’s notes, screenshots, device, driver, and emulator release.

### Why can the same title behave differently on two phones?

CPU generation, GPU, Android version, available memory, graphics driver, thermal limits,
and emulator release can all affect behavior.

### Which devices are recommended?

Recent flagship Snapdragon devices with Adreno GPUs are currently the most practical
testing targets, but no device guarantees compatibility.

### Where should Bachata S4 be downloaded?

On Android, Google Play is the recommended supported installation; GitHub Releases provide
source-linked project builds and checksums. On iOS, use the App Store.

---

## Legal

Bachata S4 is an independent open-source project and is not affiliated with, endorsed by,
or sponsored by Sony Interactive Entertainment.

“PlayStation” and related marks are trademarks of their respective owners. Bachata S4 does
not distribute games, firmware, keys, licenses, or copyrighted system components.

Use only software and content you have the legal right to run.

---

## Credits

- [shadPS4](https://github.com/shadps4-emu/shadPS4) developers and contributors —
  emulator core
- [KytyPS5](https://github.com/KytyPS5/KytyPS5) and its
  [contributors](https://github.com/KytyPS5/KytyPS5/graphs/contributors) — PS5 emulator core,
  built on the original [Kyty](https://github.com/InoriRus/Kyty) by InoriRus
- [KytyPS5-Android](https://github.com/tarek369/KytyPS5-Android) by tarek369 — Android port of
  KytyPS5
- [KytyPS5 Plus](https://github.com/erickmendes22/KytyPS5Plus-Android) by erickmendes22 — the
  fork that our [Bachata S5 core](https://github.com/JICA98/bachata-s5-core) follows
- [FEX-Emu](https://github.com/FEX-Emu/FEX) developers and contributors — x86-64 guest
  execution
- Winlator, Vortek, Box64, Mesa, Vulkan, GNU, and other runtime projects listed in
  [`NOTICE.android-runtime.md`](https://github.com/zenithblue-oss/shadps4-arm64/blob/main/NOTICE.android-runtime.md)
- Everyone submitting reproducible reports, screenshots, logs, fixes, and testing feedback

---

## License

Bachata S4 is licensed under
[GPL-2.0-or-later](LICENSE). The PS5 core, [Bachata S5 core](https://github.com/JICA98/bachata-s5-core),
is licensed under GPL-2.0-only. Third-party runtime components retain their respective
licenses; see [`NOTICE.android-runtime.md`](https://github.com/zenithblue-oss/shadps4-arm64/blob/main/NOTICE.android-runtime.md).

---

## Support / Donate

If you find Bachata S4 useful and would like to support ongoing development, donations are welcome:

<p align="center">
  <a href="bitcoin:bc1q9zc0nxypk0lugjrst7hrqmlarvvk848rpxjepy">
    <img alt="Donate Bitcoin" src="https://img.shields.io/badge/Donate-Bitcoin-F7931A?style=for-the-badge&logo=bitcoin&logoColor=white">
  </a>
</p>

| Method | Address / Identifier |
|---|---|
| **Bitcoin (BTC)** | [`bc1q9zc0nxypk0lugjrst7hrqmlarvvk848rpxjepy`](bitcoin:bc1q9zc0nxypk0lugjrst7hrqmlarvvk848rpxjepy) |
| **Tether (USDT)** | `jicaetzc81@tether.me` |

---

<p align="center">
  <strong>Help push PlayStation 4 and PlayStation 5 emulation on mobile forward.</strong>
  <br>
  Install responsibly. Test carefully. Share evidence. Improve compatibility.
</p>

