<div align="center">

<img src="./logo/favicon.svg" alt="Ruger Flores Logo" width="76">

# Ruger Flores — Personal Portfolio

**Three.js WebGL interactive portfolio styled in Black Hole Liquid Glass, showcasing shipped web studios, native Rust/Android tools, and infrastructure notes.**

[![Live Site](https://img.shields.io/badge/Live_Site-webnirugerto.netlify.app-ff453a?style=for-the-badge&labelColor=09070a)](https://webnirugerto.netlify.app/)
[![Themes](https://img.shields.io/badge/14_Themes-WebGL_%2B_Liquid_Glass-f5f5f7?style=for-the-badge&labelColor=09070a)](#features)
[![Zero Build](https://img.shields.io/badge/Static_HTML-No_Build_Step-34d399?style=for-the-badge&labelColor=09070a)](#run-locally)

<br>

<img src="./docs/images/hero-desktop.png" alt="Ruger Flores Portfolio Hero in Black Hole Liquid Glass" width="100%">

</div>

---

## Shipped Work Gallery

<img src="./docs/images/projects-grid.png" alt="Shipped Web Studios Showcase Grid featuring Black Hole Player and FileSqueeze Studio" width="100%">

| Project | Stack | Live Link |
| :--- | :--- | :--- |
| **[Black Hole Player](https://blackholeplayer.netlify.app/)** | Rust, Tauri, Android NDK, Swift, Cloudflare Workers | [blackholeplayer.netlify.app](https://blackholeplayer.netlify.app/) |
| **[FileSqueeze Studio](https://github.com/RugerDiv/filesqueeze-studio)** | PDF.js, pdf-lib, JSZip, OpenXML | [file-squeezer-studio.netlify.app](https://file-squeezer-studio.netlify.app/) |
| **[WebPeek Studio](https://github.com/RugerDiv/webpeek)** | IndexedDB, Microlink, Thum.io | [webpeek.netlify.app](https://webpeek.netlify.app/) |
| **Qraft** | Canvas / SVG QR Studio | [qraft1.netlify.app](https://qraft1.netlify.app/) |
| **Gesture Recognition Beta** | JavaScript ML Hand Landmarks | [gesturermbeta.netlify.app](https://gesturermbeta.netlify.app/) |
| **Dynamic STEM Dashboard** | React, CSS | [stem-11-b-dashboard.netlify.app](https://stem-11-b-dashboard.netlify.app/) |
| **PVMIS Campus Portal** | HTML5, Tailwind CSS | [pvmisproject.netlify.app](https://pvmisproject.netlify.app/) |

---

## Features

- **14 Live WebGL & Canvas Scenes**: Default *Black Hole* crimson accretion shader (`#ff453a`), plus Cosmic Rift, Firestone, Moon, Forest, Solaris, Crimson, Retro, Synthwave, Cyberpunk, Underwater, Ghost, and Matrix modes in the studio drawer.
- **Liquid Glass Pill Chrome & Dual Portrait Look**: Switch portrait framing (`LOOK 01/02`), cycle fonts (`Plus Jakarta Sans`, `IBM Plex Sans`, `Space Grotesk`, `Roboto Mono`, `Lexend`), adjust cursor spark trails, brightness, and UI visibility.
- **Built-In Audio & Location**: Integrated playlist bar (`playlist.json`) with iTunes Search preview audio, WebAudio effects (`Tone.js`), and interactive Alaminos, Laguna OpenStreetMap modal.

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
