# Safe Audio & Headphone Volume Guard (`audio-hardware-volume-preset`)

[![Windhawk Mod](https://img.shields.io/badge/Windhawk-Mod-0078D7?style=flat-square&logo=windows&logoColor=white)](https://windhawk.net/mods/audio-hardware-volume-preset)
[![Windhawk Users](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fmods.windhawk.net%2Fcatalog.json&query=%24.mods%5B'audio-hardware-volume-preset'%5D.details.users&label=Users&style=flat-square&color=0078D7)](https://windhawk.net/mods/audio-hardware-volume-preset)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011%20(x86%20%2F%20x64)-brightgreen.svg?style=flat-square)]()
[![License](https://img.shields.io/badge/License-MIT-green.svg?style=flat-square)](LICENSE)

Never get blasted by surprise 100% Bluetooth volume, blown-out USB-C DAC levels, or monitors stealing your audio output again. **Safe Audio & Headphone Volume Guard** enforces safe min/max limits, per-device presets, live real-time ceiling protection, and optional output switching lock automatically whenever audio hardware connects on Windows 10 and Windows 11.

---

## Works Out of the Box (3-Step Quick Start)

1. **Install and forget:** Newly connected headphones, speakers, USB DACs, and Bluetooth headsets automatically start at a safe **30% Default Volume**.
2. **Protect sensitive IEMs or earbuds (optional):** Lower **Max Volume Safety Limit (%)** to your comfort cap and turn on **Lock Max Volume Ceiling in real time** if you want media keys and scroll wheels blocked from pushing past your limit.
3. **Add per-device rules in one click:** Toggle **Detect and Copy Connected Audio Devices** and click **Save** to copy all connected device keywords directly to your clipboard, then paste them into **Custom Device Presets**.

---

## Quick Problem Solver

| Common Windows Audio Problem | Setting That Fixes It |
| :--- | :--- |
| Bluetooth earbuds connect at 100% ear-blast volume | **Max Volume Safety Limit (%)** (e.g. `40`) |
| Media keys or scroll wheels blast sensitive IEMs / USB DACs | **Lock Max Volume Ceiling in real time** (`ON`) |
| Bluetooth earbuds reconnect muted or barely audible after phone use | **Minimum Volume Safety Limit (%)** (e.g. `15`) |
| Monitor HDMI or Type-C DAC steals default audio output on plug-in | **Prevent auto-switching audio output** (`ON`) |
| Need quick visual confirmation when a preset or lock triggers | **Show Mini-HUD notification pill** (`ON` by default) |

---

## Key Features (`v1.8.31`)

- **Live Max-Volume Ceiling Lock (`IAudioEndpointVolumeCallback`):** Optional real-time guard (`liveCeilingLock`, off by default) that keeps volume capped at **Max Volume Safety Limit (%)** even if keyboard media keys, mouse wheels, or apps attempt to raise it above your safe ceiling while listening.
- **Windows-Native Mini-HUD Notification Pill (Toggleable, On by Default):** Click-through layered Win32/GDI+ toast pill (`miniHud.enabled`, on by default) with **16 distinct themes** (**Dark**, **Light**, **Windows 11 Mica**, **Windows 10 Sharp**, **Windows 7 Aero Glass**, **Dark Acrylic**, **Frosted Ice Glass**, **Smoked Glass**, **Midnight Blue**, **High Contrast**, **Winter Christmas**, **AMOLED Pitch Black**, **Nord Polar Night**, **Cyber Neon**, **Obsidian Crimson**, **Warm Amber Dusk**) across all 4 screen corners. Rapid back-to-back device connects/disconnects crossfade smoothly in place without blinking, bottom corners sit cleanly above shown taskbars or active taskbar animations, and scenario colors adapt automatically (**Green** connected, **Red** disconnected, **Amber** safety limit/ceiling clamp, **Blue** output switch blocked).
- **7 Taskbar Soundwave Animations on Plug-In (`miniHud.taskbarWave` & `miniHud.waveStyle`):** Choose **Liquid Emerald Wave**, **Acoustic Spectrum Bars**, **Winter Christmas Snowfall**, **AMOLED Pulse Beam**, **Sonar Ripple Rings**, **Aurora Northern Ribbon**, or **Stardust Sonic Particles** surging across the taskbar up to the exact preset percentage badge.
- **Full-Screen Connect Animation Overlay (`fullScreenAnim.enabled`, Off by Default):** Optional spatial full-screen volume showcase with radial spotlight lighting and status pill badges across 7 styles (**Sonic Shockwave Halo**, **Aurora Borealis Curtain**, **Winter Christmas Snowstorm**, **AMOLED Minimalist Typography**, **Concert Spectrum Stage**, **Vinyl Studio Hi-Fi**, and **Cyberpunk Neural HUD**) that pauses the Mini-HUD and taskbar wave while enabled to prevent visual overlap.
- **Prevent Auto-Switching Audio Output (Optional):** Keeps your currently active playback device selected when an HDMI monitor, Type-C DAC, 3.5mm AUX jack, or Bluetooth device connects, while recognizing temporarily disconnected preferred headphones so they reconnect smoothly.
- **Minimum & Maximum Volume Safety Limits:** Enforce both a lower floor (for quiet Bluetooth reconnects) and an upper ceiling at connect time. When **Apply to all devices by default** is disabled, devices already inside `[Minimum, Maximum]` are left untouched.
- **One-Click Device Detection & Smart Keyword Matching:** Scan connected playback endpoints in the background, copy ready-to-paste rule keywords (for example `AirPods`, `Sony`, `FiiO`, `DAC`, `Speakers`) to the clipboard, and match rules by direct substring or filtered tokens.
- **Auto-Unmute, Startup Enforcement & Zero Idle CPU:** Event-driven Core Audio architecture (`IMMNotificationClient`) with duplicate-event debouncing (`1.5s`), zero polling, and standalone tray app option in [`standalone/`](./standalone).

![Actual Mini-HUD notification pills in Dark and Light themes](https://raw.githubusercontent.com/Dev-StudioCode/Windows-Hardware-Volume-Preset/master/assets/hud-preview.png)

*Workflow overview (illustration):*

![Illustration of volume guard workflow](https://raw.githubusercontent.com/Dev-StudioCode/Windows-Hardware-Volume-Preset/master/assets/hero-banner.png)

**Note:** Volume presets are also applied when switching the default audio output between already-connected devices. The first matching custom rule wins, so place more specific rules before general ones.

---

## Installation

### Option 1: Windhawk (Recommended)
1. Install [Windhawk](https://windhawk.net/).
2. Open Windhawk and search for **Safe Audio & Headphone Volume Guard** (`audio-hardware-volume-preset`).
3. Click **Install**.
4. *(For bleeding-edge updates before catalog release)* Enable **Developer mode** in Windhawk settings, edit the mod source, paste [`audio-hardware-volume-preset.wh.cpp`](./audio-hardware-volume-preset.wh.cpp), and click **Compile and inject**.

### Option 2: Portable Standalone Tray App (No Windhawk Required)
If you prefer running without Windhawk, a lightweight native Win32 system tray build is available in [`standalone/`](./standalone):
- Configure rules in [`standalone/config.ini`](./standalone/config.ini).
- Toggle **Run at Windows Startup** directly from the tray menu.
- See [`standalone/README.md`](./standalone/README.md) for usage and build instructions.

---

## Configuration Reference (Windhawk Settings)

| Setting | Default | Description |
| :--- | :--- | :--- |
| **Detect and Copy Connected Audio Devices** | `false` | Turn on and click **Save** to silently scan active playback devices and copy their names and suggested keywords to your clipboard (plus log output). Toggle off and save before running again. |
| **Default Volume (%)** | `30` | Fallback volume (`0-100`) applied on connect when no custom rule matches and **Apply to all devices by default** is enabled. |
| **Minimum Volume Safety Limit (%)** | `0` | Minimum volume floor (`0-100`) enforced on connect so quiet or Bluetooth devices are boosted to at least this level (keep below Max Volume Safety Limit; `0` disables). |
| **Max Volume Safety Limit (%)** | `100` | Maximum volume ceiling (`0-100`) enforced on connect. Manual changes afterward are only restricted when **Lock Max Volume Ceiling in real time** is enabled. |
| **Lock Max Volume Ceiling in real time** | `false` | Continuously monitors the active default playback endpoint and blocks volume increases above **Max Volume Safety Limit (%)** via media keys, scroll wheels, or apps. |
| **Apply to all devices by default** | `true` | If enabled, unmatched devices use Default Volume. If disabled, unmatched devices keep their current volume unless outside `[Minimum, Maximum]`. |
| **Unmute on connect** | `true` | Automatically unmutes the playback endpoint when adjusting its volume. |
| **Apply on mod startup** | `true` | Applies matching presets or safety limits to the current default output device when the mod initializes. |
| **Prevent auto-switching audio output** | `false` | Keeps your previously selected default playback device active when Windows tries to switch to a newly plugged-in Type-C DAC, AUX, monitor, or Bluetooth device. |
| **Mini-HUD Notification Pill -> Show Mini-HUD notification pill** | `true` | On by default (`miniHud.enabled`). Displays a notification pill in your chosen theme and corner showing device status, scenario color, and volume `%`. |
| **Mini-HUD Notification Pill -> Theme** | `dark` | Visual theme of the Mini-HUD pill (`miniHud.theme`: 16 options including `dark`, `light`, `win11`, `win10`, `win7Aero`, `acrylic`, `frostedGlass`, `smokedGlass`, `midnight`, `highContrast`, `christmas`, `amoled`, `nord`, `cyberpunk`, `crimsonRuby`, `sunsetGold`). |
| **Mini-HUD Notification Pill -> Cool animations** | `true` | Enables smooth cubic spring slide motion, crossfade morphing across rapid connects, animated volume `%` sweep, and 4-bar acoustic equalizer wave inside the Mini-HUD pill (`miniHud.coolAnimation`). |
| **Mini-HUD Notification Pill -> Taskbar liquid wave** | `true` | Plays an animated taskbar overlay across the taskbar up to the exact preset volume `%` on device plug-in (`miniHud.taskbarWave`). |
| **Mini-HUD Notification Pill -> Taskbar animation style** | `liquidWave` | Style of taskbar connect animation (`miniHud.waveStyle`: `liquidWave`, `equalizer`, `winterSnow`, `pulseBeam`, `rippleDrop`, `auroraRibbon`, or `particles`). |
| **Mini-HUD Notification Pill -> Display duration (ms)** | `1500` | Duration (`miniHud.durationMs`: `500-5000 ms`) the Mini-HUD pill stays visible before fading out. |
| **Mini-HUD Notification Pill -> Corner placement** | `bottomRight` | Primary screen corner (`miniHud.corner`: `bottomRight`, `bottomLeft`, `topRight`, or `topLeft`); bottom corners sit cleanly above shown taskbars or active taskbar animations and align flush when hidden. |
| **Full-Screen Connect Animation -> Enable** | `false` | Optional full-screen volume overlay on device connect (`fullScreenAnim.enabled`); automatically pauses the Mini-HUD and taskbar animations while enabled. |
| **Full-Screen Connect Animation -> Style** | `cinematicRing` | Full-screen showcase theme (`fullScreenAnim.style`: `cinematicRing`, `auroraCurtain`, `winterFrost`, `amoledMinimal`, `spectrumStage`, `vinylTurntable`, or `cyberHud`). |
| **Full-Screen Connect Animation -> Display duration (ms)** | `1800` | Duration (`fullScreenAnim.durationMs`: `800-4000 ms`) the full-screen connect overlay stays visible. |
| **Custom Device Presets** | `[]` | Ordered list of `{ Device Name or Keyword, Volume (%) }` rules. Place more specific rules above general ones; the first match wins. |

---

## Architecture

```
+-----------------------------------------------------------------------+
| Windows Core Audio Service (MMDevice API)                             |
| Fires OnDeviceAdded / OnDeviceStateChanged / OnDefaultDeviceChanged   |
| + IAudioEndpointVolumeCallback (when Lock Max Ceiling is ON)          |
+-----------------------------------+-----------------------------------+
                                    | (Non-blocking QueueAudioEvent)
                                    v
+-----------------------------------------------------------------------+
| Dedicated Tool Process (windhawk.exe -tool-mod)                       |
| Worker Thread (MTA COM) -> Output Switch Lock -> Live Ceiling Guard   |
+-----------------------------------+-----------------------------------+
                                    |
         +--------------------------+--------------------------+
         |                                                     |
         v                                                     v
  Rule Match / Unmatched Fallback                   Mini-HUD, Wave & FullScreen UI
  -> Clamp [Min, Max] -> IAudioEndpointVolume       -> GDI+ Pill, Wave & Overlay
```

- **Target Process:** `windhawk.exe` (dedicated background tool process; does not inject into `explorer.exe` or media apps)
- **Windows APIs:** `IMMDeviceEnumerator`, `IMMNotificationClient`, `IAudioEndpointVolume`, `IAudioEndpointVolumeCallback`, `IPropertyStore`, `Gdiplus`
- **Compiler Flags:** Clang / MinGW-w64 with `-lole32 -lshell32 -luser32 -lgdi32 -lgdiplus`

---

## More Mods by Dev-StudioCode

- [Remove Shortcut Arrow Icons](https://windhawk.net/mods/remove-shortcut-arrows)
- [Edge No Bleed](https://windhawk.net/mods/edge-no-bleed)
- [Bluetooth Auto Toggle](https://windhawk.net/mods/bluetooth-auto-toggle)
- [Bluetooth No Sleep](https://windhawk.net/mods/bluetooth-no-sleep)
- [Virtual Desktop Wallpaper Switch](https://windhawk.net/mods/virtual-desktop-wallpaper-switch)
- [Voicemeeter Auto Output Select](https://windhawk.net/mods/voicemeeter-auto-output-select)
- [ZoneShift - Per-App Timezone Spoofer](https://windhawk.net/mods/zoneshift)

---

## Feedback & Issue Tracking

Found a bug or have a feature request? Open an issue at [GitHub Issues](https://github.com/Dev-StudioCode/Windows-Hardware-Volume-Preset/issues).

---

## License

Distributed under the [MIT License](LICENSE). Copyright (c) 2026 [Dev-StudioCode](https://github.com/Dev-StudioCode).
