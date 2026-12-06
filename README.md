# Ruger Flores | Portfolio

A static portfolio for my web projects, experiments, and contact links. The site is built with HTML, CSS, and JavaScript and runs without a build step or application backend.

**Visit:** [webnirugerto.netlify.app](https://webnirugerto.netlify.app/)

## Featured projects

- [FileSqueeze Studio](https://github.com/RugerDiv/filesqueeze-studio) — browser-based compression for PDFs, Office documents, and images. [Open the demo](https://file-squeezer-studio.netlify.app/).
- [MediaSqueeze Studio](https://github.com/RugerDiv/mediasqueeze-studio) — audio and video tools powered by FFmpeg WebAssembly.
- [Proxy Checker Suite](https://github.com/RugerDiv/proxy-checker) — an educational proxy-list interface; its displayed checks do not route traffic through the submitted proxies.
- [SMS Sender Demo](https://github.com/RugerDiv/sms-sender) — a static messaging interface with sending and scheduling disabled.
- [WebPeek Studio](https://github.com/RugerDiv/webpeek) — remote website screenshot previews. [Open the demo](https://webpeek.netlify.app/).
- [Website Screenshot Tool](https://github.com/RugerDiv/website-screenshot-tool) — a second lightweight interface for remote website screenshots.

## Run locally

From the repository root, start Python's built-in static server:

```powershell
python -m http.server 8000
```

Open <http://localhost:8000> in a modern browser. Stop the server with `Ctrl+C`.

## What the site uses

The page uses HTML, CSS, and JavaScript. Google Fonts, Three.js, Tone.js, Lucide, and Devicon assets load from public CDNs. The site embeds an OpenStreetMap map and uses the iTunes Search API and remote audio previews for its music controls. Those features and the external project demos need an internet connection. The portfolio itself has no server-side requirements.

## Assets and licensing

The repository includes local logos, photos, playlist metadata, and promotional assets used by the page. Original code and prompt text are MIT-licensed. Photography, logos, promotional artwork, and videos are not covered by that license; see [ASSETS-LICENSE.md](./ASSETS-LICENSE.md).

## Prompts

The project maintenance prompt is in [PROMPT.md](./PROMPT.md). Browse the [Ruger Prompt Collections index](https://github.com/RugerDiv/ruger-prompts-index) for focused software, academic-writing, productivity, chess, and marketing repositories.
