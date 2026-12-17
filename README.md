<div align="center">

<img src="./logo/favicon.svg" alt="Ruger Flores Logo" width="76">

# Ruger Flores — Personal Portfolio

**Interactive Three.js WebGL portfolio with a 3D Project Coverflow Deck, Intro Cinema, Black Hole Player showcase, interactive tech arcade, and 13 live visual themes.**

[![Live Site](https://img.shields.io/badge/Live_Site-webnirugerto.netlify.app-00f5c3?style=for-the-badge&labelColor=07070b)](https://webnirugerto.netlify.app/)
[![Themes](https://img.shields.io/badge/13_Themes-Three.js_%2B_WebGL-c084fc?style=for-the-badge&labelColor=07070b)](#features)
[![Zero Build](https://img.shields.io/badge/Static_HTML-No_Build_Step-34d399?style=for-the-badge&labelColor=07070b)](#run-locally)

<br>

<img src="./docs/images/hero-desktop.png" alt="Ruger Flores Portfolio Hero" width="100%">

</div>

---

## 3D Coverflow & Shipped Studios

<img src="./docs/images/projects-grid.png" alt="3D Coverflow Deck featuring Black Hole Player, File Converter Studio, and FileSqueeze Studio" width="100%">

| Project | Stack | Live Link |
| :--- | :--- | :--- |
| **[Black Hole Player](https://blackholeplayer.netlify.app/)** | Rust, Tauri, Android NDK, Swift, Cloudflare Workers | [blackholeplayer.netlify.app](https://blackholeplayer.netlify.app/) |
| **File Converter Studio** | JS, WASM, PDF.js, FFmpeg | [file-converter-free.netlify.app](https://file-converter-free.netlify.app/) |
| **[FileSqueeze Studio](https://github.com/RugerDiv/filesqueeze-studio)** | PDF.js, pdf-lib, JSZip, OpenXML | [file-squeezer-studio.netlify.app](https://file-squeezer-studio.netlify.app/) |
| **Qraft** | Canvas / SVG QR Studio | [qraft1.netlify.app](https://qraft1.netlify.app/) |
| **[WebPeek Studio](https://github.com/RugerDiv/webpeek)** | IndexedDB, Microlink, Thum.io | [webpeek.netlify.app](https://webpeek.netlify.app/) |
| **Gesture Recognition Beta** | JavaScript ML Hand Landmarks | [gesturermbeta.netlify.app](https://gesturermbeta.netlify.app/) |
| **Dynamic STEM Dashboard** | React, CSS | [stem-11-b-dashboard.netlify.app](https://stem-11-b-dashboard.netlify.app/) |
| **PVMIS Campus Portal** | HTML5, Tailwind CSS | [pvmisproject.netlify.app](https://pvmisproject.netlify.app/) |

---

## Features

- **3D Project Coverflow Deck + Filterable Grid**: Hover edges for continuous Coverflow glide, pull cards to focus, or switch cleanly to the Grid view.
- **Intro Cinema & Dual Portrait Stage**: Animated intro overlay, interactive portrait look toggles, unfold card (`#theme-unfold-card`), and live studio drawer.
- **13 Live WebGL & Canvas Scenes**: Dark, Cosmic Rift, Firestone, Moon, Forest, Solaris, Crimson, Retro, Synthwave, Cyberpunk, Underwater, Ghost, and Matrix themes paired with matching cursor trail effects.
- **Interactive Tech Ticker Arcade & Audio Player**: Click ticker stack pills to launch the interactive lab modal (`#arcade-modal`), inspect GitHub repos (`#github`), and play music with `Tone.js` audio cues.

---

## Run Locally

No Node build step or bundler required:

```powershell
git clone https://github.com/RugerDiv/portfolio.git
cd portfolio
py -m http.server 8000
```

Open `http://localhost:8000`. (On Termux/Linux/macOS, run `python3 -m http.server 8000`.)

## Assets & License

Original code is licensed under [MIT](./LICENSE). Local portraits, logos, and promo media are documented in [ASSETS-LICENSE.md](./ASSETS-LICENSE.md).
