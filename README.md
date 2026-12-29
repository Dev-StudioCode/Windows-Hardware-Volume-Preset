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

## Key Features (`v1.8.0`)

- **Live Max-Volume Ceiling Lock (`IAudioEndpointVolumeCallback`):** Optional real-time guard (`liveCeilingLock`, off by default) that keeps volume capped at **Max Volume Safety Limit (%)** even if keyboard media keys, mouse wheels, or apps attempt to raise it above your safe ceiling while listening.
- **Windows-Native Mini-HUD Notification Pill (Toggleable, On by Default):** Click-through layered Win32/GDI+ toast pill (`miniHud.enabled`, on by default) with 4 selectable themes (**Dark**, **Light**, **Midnight Blue**, **High Contrast**) across all 4 screen corners. Bottom corners sit right above the taskbar when shown and align flush to the screen corner when the taskbar is hidden, with a prominent volume `%` readout bar and color-coded scenarios (**Green** connected, **Red** disconnected only for actually connected devices, **Amber** safety limit/ceiling clamp, **Blue** output switch blocked).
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
| **Mini-HUD Notification Pill -> Theme** | `dark` | Visual theme of the Mini-HUD pill (`miniHud.theme`: `dark`, `light`, `midnight`, or `highContrast`). |
| **Mini-HUD Notification Pill -> Display duration (ms)** | `1500` | Duration (`miniHud.durationMs`: `500-5000 ms`) the Mini-HUD pill stays visible before fading out. |
| **Mini-HUD Notification Pill -> Corner placement** | `bottomRight` | Primary screen corner (`miniHud.corner`: `bottomRight`, `bottomLeft`, `topRight`, or `topLeft`); bottom corners sit right above the taskbar when shown or flush in the corner when hidden. |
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
  Rule Match / Unmatched Fallback                   Mini-HUD UI Thread
  -> Clamp [Min, Max] -> IAudioEndpointVolume       -> Layered GDI+ Pill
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
