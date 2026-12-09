# Wizarding-World-by-meem
The Chrome Extension In Harry Potter Theme.

# Wizarding World — Enchanted Chrome New Tab

![Manifest V3](https://img.shields.io/badge/Chrome%20Extension-Manifest%20V3-4285F4?style=flat-square&logo=googlechrome&logoColor=white)
![Zero Dependencies](https://img.shields.io/badge/Dependencies-Zero-2ea043?style=flat-square)
![Permissions](https://img.shields.io/badge/Permissions-storage%20only-d4af5f?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)

A lightweight, cinematic Google Chrome New Tab extension (Manifest V3) featuring **eight original wizarding-inspired themes**, **independent house color accents**, **subtle 3D mouse parallax**, glassmorphic search and shortcuts, procedural offline ambient soundscapes, and zero external runtime dependencies.

---
<img width="300" height="200" alt="image" src="https://github.com/user-attachments/assets/54a02142-bcfc-4b85-8a2a-2de93df84f7b" />

<img width="300" height="200" alt="image" src="https://github.com/user-attachments/assets/42762761-1b88-4da1-899e-405ce6ba5ae0" />



The step-by-step procedure for installing is extension provided below.

1. **Download & unzip the file**
Download `wizarding-world-chrome-extension.zip`, right-click it, and choose **Extract All** (Windows) or double-click it (Mac) so you get a regular `wizarding-world-newtab` folder. Move that folder somewhere permanent (such as `Documents`)—Chrome needs to keep reading it from that location.
2. **Open Chrome's Extensions page**
Open Google Chrome, type `chrome://extensions/` in the address bar, and press **Enter**.
3. **Turn on Developer mode**
Toggle the **Developer mode** switch on in the top-right corner of the page.
4. **Load the extension**
Click **Load unpacked** in the top-left toolbar, then select the extracted `wizarding-world-newtab` folder (the folder that contains `manifest.json`).
5. **Confirm your New Tab page**
Open a new tab (`Ctrl + T` on Windows/Linux or `Cmd + T` on Mac). If Chrome shows a confirmation banner asking whether to keep the new tab page, click **Keep it**.

Whenever you download a newer version, replace the files in that same folder and click the **Reload (↻)** icon on the extension card in `chrome://extensions/`.

## Themes

| Theme | Atmosphere | Particle Effect |
| :--- | :--- | :--- |
| **Hogwarts Castle** | Moonlit gothic spires above a reflective lake | Drifting moonlight fireflies |
| **Gryffindor** | Burgundy velvet, antique gold & hearth candlelight | Rising warm hearth embers |
| **Hufflepuff** | Sunlit subterranean botanical common room & warm oak | Floating golden dust motes |
| **Ravenclaw** | High-tower circular observatory library & starry dome | Sapphire & bronze starlight |
| **Slytherin** | Subterranean emerald lake dungeon & silver filigree | Luminous emerald shimmer |
| **Hogwarts Express** | Vintage crimson steam locomotive crossing a viaduct | Twilight sparks & wisps |
| **Marauder's Map** | Aged sepia parchment floorplan with ink typography | Animated walking ink footsteps |
| **Wizarding Night Sky** | Deep midnight navy constellations & aurora | Twinkling stars & shooting stars |

---

## Features

- **Independent House Color Accents** — Pair any wallpaper (or custom uploaded background) with **Gryffindor** (Crimson & Gold), **Hufflepuff** (Amber & Charcoal), **Ravenclaw** (Sapphire & Bronze), **Slytherin** (Emerald & Silver), or **Match Theme**.
- **Subtle 3D Mouse Parallax** — Smooth 60fps cursor-tracking depth motion on the background artwork (toggleable in Settings).
- **Compact Upper HUD** — Minimal weather pill, 8-theme vector icon switcher, GitHub link, ambient audio toggle, and Settings drawer trigger.
- **Google Search & Direct URL Bar** — Supports `/` keyboard shortcut to focus instantly and detects direct URLs automatically.
- **Customizable Drag-and-Drop Shortcuts** — Crisp monochrome SVG icons for built-in shortcuts (including GitHub), automatic favicons for custom links, and drag-and-drop reordering.
- **Offline Procedural Soundscapes** — Built-in Web Audio API ambient sound engine per theme with mute/unmute and volume controls.
- **Privacy-First Architecture** — Requests only the `storage` permission. Weather queries use Open-Meteo only when you configure a location.

---

## Quick Start (Load Unpacked in Chrome)

1. Clone this repository or unzip `wizarding-world-chrome-extension.zip`:
   ```bash
   git clone https://github.com/<Meempol>/wizarding-world-newtab.git
   ```
2. Open Chrome and navigate to `chrome://extensions/`.
3. Toggle **Developer mode** on (top-right corner).
4. Click **Load unpacked** and select the `wizarding-world-newtab` folder (containing `manifest.json`).
5. Open a new tab (`Ctrl+T` / `Cmd+T`) and click **Keep it** to confirm.

> **Tip:** To point the built-in GitHub button directly to your own repository, update `githubUrl` at the top of `scripts/data.js`.

---

## Project Structure

```text
wizarding-world-newtab/
├── manifest.json              # Chrome Extension Manifest V3 configuration
├── newtab.html                # New Tab override markup
├── LICENSE                    # MIT License
├── README.md                  # Documentation
├── styles/
│   └── main.css               # Glassmorphism, 8 themes, house accents & parallax
├── scripts/
│   ├── data.js                # Themes, house accents, quotes, GitHub URL & defaults
│   ├── storage.js             # chrome.storage.local wrapper (+ localStorage fallback)
│   ├── particles.js           # Per-theme HTML5 canvas particles & wand trail
│   ├── audio.js               # Procedural Web Audio API soundscapes
│   └── app.js                 # UI controller, parallax engine & settings state
└── assets/
    ├── backgrounds/           # 8 optimized 1920x1080 WebP original artworks
    └── icons/                 # Extension icons (16, 32, 48, 128 px)
```

---

## Publishing to the Chrome Web Store

1. **Trademark Notice**: All bundled artwork and icons are original wizarding-inspired creations. For public Chrome Web Store distribution, rename trademarked franchise names in `manifest.json` and `scripts/data.js` to original fantasy titles unless licensed.
2. **Package**: Compress the contents of `wizarding-world-newtab/` into a `.zip` with `manifest.json` at the archive root.
3. **Submit**: Upload in the [Chrome Web Store Developer Dashboard](https://chrome.google.com/webstore/devconsole) with `assets/icons/icon128.png` and `1280x800` screenshots. Only the `storage` permission needs justification (saving local preferences and shortcuts).

---

## Creator

Created by **[@meem_m_2005](https://www.instagram.com/meem_m_2005?evlk=emt5aDRtcTI0M3p3&utm_source=qr)** on Instagram.

---

## License

Released under the [MIT License](LICENSE).
