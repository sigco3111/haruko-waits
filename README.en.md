<div align="center">

<p>
  <a href="README.md"><img src="https://img.shields.io/badge/English-ff8fb3?style=for-the-badge" alt="English"></a>
  <a href="README.ru.md"><img src="https://img.shields.io/badge/Русский-3b2238?style=for-the-badge" alt="Русский"></a>
</p>

# Haruko Waits

**3D first-person psychological anime game running right in the browser**  
*Three.js · WebGL 2 · Rapier3D · Web Audio · RU & EN (Text + Voice)*

<p>
  <a href="https://haruko-waits-vercel.vercel.app/">
    <img src="docs/art/play-banner-en.png" alt="Play Haruko Waits right in your browser at haruko-waits-vercel.vercel.app" width="100%">
  </a>
</p>

<p>
  <a href="https://github.com/deqwreew-oss/haruko-waits/releases/latest"><img src="https://img.shields.io/badge/Download_Offline_HTML-v1.0.1_(182_MB)-8b5cf6?style=for-the-badge&logo=github&logoColor=white" alt="Download Offline HTML"></a>
  <img src="https://img.shields.io/badge/Performance-~120_FPS_Avg-f472b6?style=for-the-badge" alt="120 FPS">
  <img src="https://img.shields.io/badge/Voices-224_RU_+_224_EN-c084fc?style=for-the-badge" alt="Dual Voices">
  <a href="https://github.com/deqwreew-oss/haruko-waits/stargazers"><img src="https://img.shields.io/github/stars/deqwreew-oss/haruko-waits?style=for-the-badge&color=ffb3c9&labelColor=3b2238" alt="Stars"></a>
</p>

<img src="docs/screenshots/hero-menu.jpg" alt="Haruko Waits — Main Menu" width="100%">

</div>

<br>

> [!TIP]
> **Play right now without downloading anything:** **[https://haruko-waits-vercel.vercel.app/](https://haruko-waits-vercel.vercel.app/)**  
> Prefer playing completely offline? Grab the single self-contained **`Haruko-Zhdet.html`** (`~182 MB`) from **[Latest Release (v1.0.1)](https://github.com/deqwreew-oss/haruko-waits/releases/latest)** and open it in Chrome, Edge, or Firefox.

<img src="docs/art/divider.svg" alt="" width="100%">

## How it was made

This game was made in **one shot** plus **one optimization pass**:

1. **One-shot with Sonnet Next:** the entire game (3D rooms, lighting, shaders, story, music, sound effects, UI) was generated from a single prompt ([`prompt/MISIDEen_30k.md`](prompt/MISIDEen_30k.md)) using a few subagents. The only external assets given were the 3D character model and Fish Audio TTS.
2. **Optimization pass with Gemini 4 Neon:** a follow-up pass was done strictly to optimize performance (~120 FPS average) and polish rough edges (English translation & voiceover, hair/shirt fixes, wall occlusion, 4K WebGL 2 speedups) so players get a smooth experience. **Nothing else was rebuilt** — Neon did not change the character model, story, locations, or core game.

<img src="docs/art/divider.svg" alt="" width="100%">

## Screenshots

*All shots are real-time 1280×720 renders straight from the game on the **Max** graphics preset.*

<table>
  <tr>
    <td width="50%" align="center">
      <img src="docs/screenshots/living-day.jpg" alt="Living room (day)" width="100%"><br>
      <sub><b>Living room (day)</b> — sunlit pastel apartment and Haruko</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/screenshots/living-horror.jpg" alt="Living room (horror)" width="100%"><br>
      <sub><b>Living room (horror)</b> — dark shift with glitch city windows</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="docs/screenshots/bedroom.jpg" alt="Bedroom" width="100%"><br>
      <sub><b>Bedroom</b> — vanity mirror, notes, and window vista</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/screenshots/corridor.jpg" alt="Endless corridor" width="100%"><br>
      <sub><b>Endless corridor</b> — baked global illumination and anomalies</sub>
    </td>
  </tr>
</table>

<p align="center">
  <img src="docs/screenshots/dreamcore.jpg" alt="Dreamcore" width="100%"><br>
  <sub><b>Dreamcore</b> — floating apartment fragments, sakura arch, and stopped 17:40 clock</sub>
</p>

<img src="docs/art/divider.svg" alt="" width="100%">

## What's included

| Feature | Details |
| :--- | :--- |
| **Play Online or Offline** | Instant browser launch at **[haruko-waits-vercel.vercel.app](https://haruko-waits-vercel.vercel.app/)** or 100% offline via single-file `Haruko-Zhdet.html`. |
| **~120 FPS & 4K Presets** | `Max`, `High`, `Medium`, and `Low` presets, render scale slider (`50%–100%`), FPS counter, and `v1.0.1` WebGL 2 fixes (removed MSAA stencil stall, smart shadow updates, closed-door mirror culling). |
| **Full RU & EN** | Switch **RU \| EN** anytime in the menu or settings. Translates all UI, subtitles, notes, 3D wall posters, and voice lines (224 RU + 224 EN with lip-sync). |
| **Polish & Bug Fixes** | Fixed white t-shirt fit, smooth framerate-independent hair physics (30–240+ FPS), and proper wall/door occlusion so objects never highlight through walls. |

<img src="docs/art/divider.svg" alt="" width="100%">

## Run locally & about `src/`

Browsers block `fetch()` over `file://`, so run any local HTTP server in the repo root:

```bash
python -m http.server 8000
```

Then open **`http://localhost:8000`**.  
To repack the repo into a single offline file (`dist/Haruko-Zhdet.html`), run:

```bash
python tools/pack_singlefile.py
```

> [!NOTE]
> **Why is `src/main.js` minified?** It is the standard Vite production bundle unpacked from `Haruko-Zhdet.html` so every file stays under GitHub's 100 MB limit (not obfuscation, not malware). The game runs 100% offline with zero external network requests and loads everything from `./assets/`. All readable patch scripts and the packer are in [`tools/`](tools/).

<img src="docs/art/divider.svg" alt="" width="100%">

## Credits

- **Idea & prompt:** Just a dragon ([@Waguri_Kaoruko8](https://x.com/Waguri_Kaoruko8))
- **Generated the game from the prompt:** [@uiduqwer](https://t.me/uiduqwer) (Telegram)
- **4K WebGL 2 optimization (`v1.0.1`, PR #1):** [@doldol22312](https://github.com/doldol22312) with **Gemini 4 Neon**
- **FPS optimization, bug fixes, EN localization & README formatting:** **Gemini 4 Neon**
- **Voice synthesis:** Fish Audio (`s2.1-pro-free`)
- **Tech:** Three.js, Rapier3D, Web Audio API, SIL OFL fonts

> [!IMPORTANT]
> **3D character model — Kley ([@Kleymir_Art](https://x.com/Kleymir_Art) / [@Kleymir_](https://x.com/Kleymir_))**  
> All rights to the 3D character model belong to the original artist. This is a non-commercial project; if the artist asks to remove the model, it will be taken down immediately.

<p>
  <a href="https://x.com/Kleymir_Art"><img src="https://img.shields.io/badge/Artist_X-@Kleymir__Art-24172b?style=for-the-badge&logo=x&logoColor=white" alt="Kley X"></a>
  <a href="https://patreon.com/kleymirabal"><img src="https://img.shields.io/badge/Patreon-kleymirabal-ff424d?style=for-the-badge&logo=patreon&logoColor=white" alt="Kley Patreon"></a>
  <a href="https://kleymir.fanbox.cc"><img src="https://img.shields.io/badge/Fanbox-kleymir.fanbox.cc-f59e0b?style=for-the-badge" alt="Kley Fanbox"></a>
</p>
