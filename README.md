<p align="center">
  <img src="assets/icon_256.png" alt="Zone of the Enders Recompiled for Android" width="160">
</p>

<h1 align="center">Zone of the Enders Recompiled - Android</h1>

<p align="center">
  <b>Zone of the Enders (PS2) as a native Android game - translated and compiled from your own disc on your device.</b>
</p>

<p align="center">
  <a href="https://github.com/almost-drowned-rat/ZOE-Recompiled-Android/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/almost-drowned-rat/ZOE-Recompiled-Android?label=release"></a>
  <a href="https://github.com/almost-drowned-rat/ZoneOfTheEnders-Recompiled/releases/latest"><img alt="PC" src="https://img.shields.io/github/v/release/almost-drowned-rat/ZoneOfTheEnders-Recompiled?label=pc"></a>
  <img alt="Android 10+ arm64" src="https://img.shields.io/badge/platform-Android%2010%2B%20arm64-informational">
  <img alt="Vulkan 1.3" src="https://img.shields.io/badge/renderer-Vulkan%201.3-red">
  <a href="LICENSE"><img alt="GPL-3.0" src="https://img.shields.io/badge/licence-GPL--3.0-green"></a>
</p>

<p align="center">
  <a href="#highlights">Highlights</a> ·
  <a href="#play-in-three-steps">Play in three steps</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#status">Download</a> ·
  <a href="#requirements">Requirements</a> ·
  <a href="#features-in-detail">Features</a> ·
  <a href="#controls">Controls</a> ·
  <a href="#troubleshooting">Troubleshooting</a> ·
  <a href="#building-from-source">Building</a> ·
  <a href="https://github.com/almost-drowned-rat/ZoneOfTheEnders-Recompiled">PC version</a>
</p>

The Android port of [Zone of the Enders Recompiled](https://github.com/almost-drowned-rat/ZoneOfTheEnders-Recompiled),
the static recompilation of *Zone of the Enders* (PlayStation 2, USA, SLUS-20148). One app: you choose your own disc
image, the game is translated and compiled **on your device** once, and then it plays - with a gamepad, a handheld's
own controls or touch buttons.

> This project contains **no game data, no game code and no keys**. You need your own copy of the game (USA disc
> image). The app never contains any of the game's code: it is built on your device from your own disc.

> **AI disclosure:**  AI assistance yes (Claude Code by Anthropic).

> **Early release, tested on one device.** I have tested this port only on an AYN Odin 2 Portal (Snapdragon 8 Gen 2,
> Adreno 740). Other devices may work, but I could not test them; reports are welcome.

## Highlights

| | | |
|---|---|---|
| ⚙️ | **Native, no emulator** | - the PS2's program translated to C++<br>- its vector units and the sound processor translated too<br>- compiled for arm64<br>- the picture drawn with Vulkan |
| 💿 | **Built from your own disc** | - your USA disc image, `.iso` or `.chd`<br>- translated and compiled on the device<br>- the app carries no game code<br>- the first start about 12 minutes on a Snapdragon 8 Gen 2, once<br>- every later start goes straight into the game<br>- your disc images are only read, never changed or deleted |
| 📱 | **Made for Android** | - always landscape<br>- one setup screen: disc image, Japanese disc, subtitle pack, graphics driver<br>- the screen stays on during the setup<br>- **Quit** asks first, then stops cleanly<br>- updates install over the previous version and keep your saves<br>- automatic updates through Obtainium |
| 🖥️ | **Graphics driver of your choice** | - the system driver<br>- or a Turnip package (`.adpkg.zip`) from a file<br>- up to 5 packages kept<br>- switched in the BACK menu<br>- no driver comes with the app |
| ✨ | **Picture** | - render resolution up to 5x<br>- 4:3, 16:9, 16:10 and 21:9 - widened, never stretched<br>- field of view<br>- antialiasing: FXAA, SMAA, SSAA 2x / 4x<br>- anisotropic filter and bloom<br>- upscaling: bilinear or FSR 1 |
| 🧰 | **RECOMP OPTIONS** | - everything of the PC port, in the game's own OPTIONS menu<br>- POST PROCESSING, DISPLAY, PERFORMANCE, RENDERING, LANGUAGE<br>- V-sync, FPS, frame time, game speed<br>- texture filtering (*auto* is *fast* on Android)<br>- shader compile mode and shader notice |
| 🗣️ | **The Japanese voices** | - with your Japanese disc and the subtitle pack<br>- the original Japanese cast<br>- subtitles in English, French, German, Italian, Spanish or Japanese |
| 👆 | **Touch buttons** | - a full DualShock 2 on the screen<br>- sticks, D-pad, the four face buttons, L1 / L2 / R1 / R2, START / SELECT<br>- move, resize (with snap to grid) or hide single buttons<br>- opacity, a floating or a fixed left stick, stick sensitivity<br>- they hide while a gamepad is used |
| 🎮 | **Gamepads** | - gamepads and a handheld's own controls out of the box<br>- as a DualShock 2<br>- with rumble |
| ⬅️ | **BACK menu** | - slides in from the left<br>- Controls: controllers and touch on / off, edit touch controls (button size, snap to grid, opacity, single buttons, stick position), reset<br>- Graphics driver<br>- About and licences<br>- Import / Export: saves, log, boot animation, subtitles<br>- Exit game |
| 🧱 | **Shaders kept** | - every effect's shaders built once on the device<br>- kept for the next time<br>- the frame rate gets better the longer you play |

## Play in three steps

1. **Download** [`ZOE-Recompiled-Android.apk`](https://github.com/almost-drowned-rat/ZOE-Recompiled-Android/releases/latest/download/ZOE-Recompiled-Android.apk) from the [latest release](https://github.com/almost-drowned-rat/ZOE-Recompiled-Android/releases/latest) and install it.
2. **Start the app and pick your disc image** - *Zone of the Enders* (USA, SLUS-20148) as `.iso` or `.chd` (and, if you like, the Japanese disc, the subtitle pack and a graphics driver).
3. **Tap Install and wait once** - about 12 minutes on a Snapdragon 8 Gen 2 - then tap **Play**. Every later start goes straight into the game.

## How it works

```mermaid
flowchart LR
    A["Your disc image<br/>(USA, .iso or .chd)"] --> B["Translate to C++<br/>program, vector units,<br/>sound processor"]
    B --> C["Compile<br/>for arm64<br/>on your device"]
    C --> D["Unpack the disc<br/>into the app's folder"]
    D --> E["Native ZOE<br/>Vulkan"]
```

The app carries no game code: the game is translated, compiled and unpacked on your device, from your own disc.
Step by step:

1. Install the app and start it. The setup screen opens.
2. **Browse...** your disc image - and, if you like, the Japanese disc and the subtitle pack.
3. **Graphics driver (change...)**: keep the *system driver*, or choose *Turnip driver from a file* and pick the
   `.adpkg.zip`. You can change it any time later in the BACK menu.
4. **Install.** The game's code is translated and compiled on the device, then your discs are unpacked into the app's
   folder - **once**, about 12 minutes on a Snapdragon 8 Gen 2 (and once more after an app update). Keep the app
   open; the screen stays on. **Quit** asks first, then stops cleanly.
5. **Play.** Every later start goes straight into the game. After an app update the setup comes back once and
   builds the game again from the files you chose (one tap).

Your disc images are only read, never changed or deleted.

**Frame rate at first:** every new effect, scene or menu needs its shaders built once on the device. The frame rate
drops now and then at the beginning and gets better the longer you play; the shaders are kept for the next time.

---

## Status

**v0.6.0** - based on
[Zone of the Enders Recompiled v0.8.8](https://github.com/almost-drowned-rat/ZoneOfTheEnders-Recompiled/releases/tag/v0.8.8)
(the Japanese opening with the Japanese voices, antialiasing FXAA / SMAA, sharpening). The Japanese voices can
now be chosen on Android too (VOICES in RECOMP OPTIONS > LANGUAGE). The BACK menu as in the newest Android ports:
Import / Export with a subtitle import, Exit game, snap to grid and a fixed stick for the touch buttons. The game is
built again once after the update.

**v0.5.1** - smoother boss fights: the game's busy threads are no longer tied to fixed processor cores (on an Odin 2
about half the stutters of v0.5.0). The game is **not** built again: v0.5.1 starts straight into the game after the
update.

**v0.5.0** - an app of its own, with its own version numbers. Based on
[Zone of the Enders Recompiled v0.8.6](https://github.com/almost-drowned-rat/ZoneOfTheEnders-Recompiled/releases/tag/v0.8.6)
(Windows / Linux) and the toolkit [ps2recomp-option-p](https://github.com/almost-drowned-rat/ps2recomp-option-p)
`ad3b491`. Download the APK from the [latest release](https://github.com/almost-drowned-rat/ZOE-Recompiled-Android/releases/latest)
and install it (Android 10+, arm64). It is signed with the project's own key - every later update installs over it.

Why the numbers changed: the first APK copied the desktop version (v0.8.5). That was a mistake - Android sometimes
needs fixes of its own, and then the numbers no longer fit. So the app now counts on its own, starting at 0.5.0 while
the desktop port is below 1.0; every release names the desktop version it is based on. The old v0.8.5 release was
removed. The update installs normally over it and keeps your saves.

Updates install over the previous version and keep your saves. To get them automatically, add this repository to
[Obtainium](https://github.com/ImranR98/Obtainium) (`https://github.com/almost-drowned-rat/ZOE-Recompiled-Android`).

| Device | Chip / GPU | Driver | Result |
|---|---|---|---|
| AYN Odin 2 Portal (Android 13) | Snapdragon 8 Gen 2 / Adreno 740 | purple-turnip T30 | runs; first start ~12 min; boss fight ~59 fps |

## Requirements

| | Android |
|---|---|
| System | Android 10+, arm64 |
| Graphics | Vulkan 1.3 (on Snapdragon a Turnip driver is recommended) |
| Game | your *Zone of the Enders* (USA, SLUS-20148) disc image, `.iso` or `.chd` |
| Storage | about 8 GB during the first start, about 4 GB after it |
| First start | about 12 minutes on a Snapdragon 8 Gen 2, once |

- Android 10 or newer, **arm64** (64-bit ARM)
- A GPU with a **Vulkan 1.3** driver. On Snapdragon (Adreno) a **Turnip** driver package (`.adpkg.zip`) is
  recommended - tested with **purple-turnip T30**
  ([`turnip_mrpurple_T30-toasted.adpkg.zip`](https://github.com/MrPurple666/purple-turnip/releases/tag/vturnip_mrpurple_T30-toasted.adpkg),
  Mesa Turnip 26.3.0, by MrPurple666). No driver comes with the app. With the Adreno 740's own driver, FSR upscaling
  drew the picture wrong in my tests.
- Your own **Zone of the Enders (USA, SLUS-20148)** disc image (`.iso` or `.chd`)
- Optional, for the **Japanese voices**: the Japanese disc image (**SLPM-65019**) **and** the subtitle pack
  [`ZOE-subtitles.pak`](https://github.com/almost-drowned-rat/ZOE-Recompiled-Android/releases/latest/download/ZOE-subtitles.pak) from [this app's releases](https://github.com/almost-drowned-rat/ZOE-Recompiled-Android/releases)
- Free storage: about **8 GB** during the first start (each image is copied in and unpacked; the copies are deleted
  again), about **4 GB** after it. The build uses as many processor cores as the memory allows (about 1.4 GB
  each): less RAM only makes the first start slower.

## Features in detail

Click a topic to open it.

<details>
<summary><b>Native port, built on your device</b></summary>

- **The whole game, native on your device** - no emulator: the PS2's program, its vector units and its sound
  processor are translated to C++ and compiled for arm64; the picture is drawn with **Vulkan**.
- **Built from your own disc, on the device** - the app carries no game code; the first start (about 12 minutes on a
  Snapdragon 8 Gen 2) translates, compiles and unpacks once, then every start goes straight into the game.
- **Shaders kept** - every effect's shaders are built once on the device and kept for the next time.

</details>

<details>
<summary><b>Setup and graphics driver</b></summary>

- **One setup screen** - your USA disc image, optionally the Japanese disc and the subtitle pack, and the graphics
  driver; **Quit** asks first, then stops cleanly.
- **Graphics driver of your choice** - the system driver or a **Turnip** package (`.adpkg.zip`) from a file; up to 5
  packages are kept and can be switched in the BACK menu. No driver comes with the app.
- **Always landscape**, the screen stays on during the setup.

</details>

<details>
<summary><b>RECOMP OPTIONS from the PC port</b></summary>

- **Everything of the [PC port](https://github.com/almost-drowned-rat/ZoneOfTheEnders-Recompiled#features)** -
  RECOMP OPTIONS in the game's own OPTIONS menu:
  - POST PROCESSING: antialiasing (FXAA, SMAA, SSAA 2x / 4x), anisotropic filter, bloom, upscaling (bilinear / FSR 1)
  - DISPLAY: render resolution up to 5x, aspect ratio 4:3 / 16:9 / 16:10 / 21:9 (widened, never stretched), field of
    view (Android always runs full screen)
  - PERFORMANCE: V-sync, FPS, frame time, game speed
  - RENDERING: texture filtering (*auto* is *fast* on Android), shader compile mode, shader notice
  - LANGUAGE: subtitles, voices, subtitle language

</details>

<details>
<summary><b>The Japanese voices</b></summary>

- **The Japanese voices** - with your Japanese disc and the subtitle pack: the original Japanese cast, with subtitles
  in English, French, German, Italian, Spanish or Japanese.

</details>

<details>
<summary><b>Controls and BACK menu</b></summary>

- **Gamepads and handheld controls** as a DualShock 2, **with rumble**.
- **Touch buttons** - a full DualShock 2 on the screen; move, resize (with snap to grid) or hide single buttons,
  opacity, a floating or a fixed left stick, stick sensitivity; they hide while a gamepad is used.
- **BACK menu** - controls, graphics driver, licences, import / export (saves, log, boot animation, subtitles), exit.

</details>

## Controls

- **Gamepads** and a handheld's own controls work out of the box, as a DualShock 2.
- **Touch:** DualShock 2 buttons on the screen (sticks, D-pad, the four face buttons, L1 / L2 / R1 / R2, START /
  SELECT). They hide while a gamepad is used (a box in BACK > Controls > Controllers).
- **BACK** opens a menu that slides in from the left:
  - **Back to the game**
  - **Controls** - **Controllers** (the connected ones, touch controls on / off and hidden while a controller is
    used), **Edit touch controls** (button size: move and resize single buttons, snap to grid, grid size, size of all
    buttons; opacity, show or hide single buttons, stick position floating / fixed, stick sensitivity), **Reset touch
    layout**
  - **Graphics driver** - the system driver or up to 5 kept Turnip packages
  - **About and licences**
  - **Import / Export** - **Saves** (export / import), **Export log**, **Boot animation**, **Subtitles** (import
    `ZOE-subtitles.pak`)
  - **Exit game** (asks first)

## Your files

```
/storage/emulated/0/Android/data/io.github.almostdrownedrat.zoe/files/
  memcard/          your saves
  pc_settings.ini   your settings
  game/             your discs, unpacked, and the subtitle pack
  data/logs/        the logs (setup.log: the first start) - please attach them to a bug report
```

**Uninstalling the app deletes this folder too** - back up your saves first (BACK > Import / Export > Saves > Export).

## Troubleshooting

| What you see | What to do |
|---|---|
| "App not installed" | the app needs Android 10+ on arm64 |
| "This is not the Zone of the Enders (USA) disc" | choose the USA image (SLUS-20148); the Japanese one goes in the second line |
| The setup stops with "... failed" | the message names the step; `files/data/logs/setup.log` (see *Your files*) has the details - please open an issue with it |
| Black or broken picture | try the other driver (BACK > Graphics driver), or turn FSR off |

## Building from source

- The app: `packaging/android` (Gradle; `jni/` holds the app's native parts: the Vulkan driver loader shim, the touch
  pad, and the small launchers for the on-device Python, linker and the game's disc unpacker).
- The first-start kit inside the APK (`assets/setup`): made by `packaging/android/make_setup_assets.py` from the PC
  release's payload, the toolkit built for Android with the NDK (`games/zoe_us/port` with the NDK's CMake toolchain),
  an LLVM toolchain that runs on Android, the NDK's sysroot and libc++, and python.org's CPython for Android.

## Credits and licences

- Everything listed in the [PC port's credits](https://github.com/almost-drowned-rat/ZoneOfTheEnders-Recompiled#credits-and-licences).
- On Android also: LLVM / clang / lld (Apache-2.0 with LLVM exception), the Android NDK's sysroot and libc++
  (Apache-2.0 with LLVM exception / BSD), CPython (PSF License), libadrenotools (BSD-2-Clause). The licence texts are
  in the APK (`assets/licenses`) and in the app (BACK > About and licences).

This project is licensed under the GNU General Public License v3.0 (see `LICENSE`).

*Zone of the Enders* is a trademark of its owners. This project is not affiliated with, endorsed by or sponsored by
the game's publisher or developer.
