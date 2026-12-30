<div align="center">

# 15 Motion Design Styles for Narrated Explainers

Time each scene to the explanation. Study the original films and their source, then use this fork’s prompts to build a lesson.

[03 · Flat Vector](prompts/01-flat-vector.md) · [06 · Shape Morph](prompts/08-morph.md) · [Review](rubric.md) · [Style template](template.md) · [中文说明](README.zh-CN.md)

<a href="#support"><img src="https://img.shields.io/badge/%E2%98%95%20Support%20author-16803C?style=for-the-badge" alt="☕ Support author" height="32"></a>

<a href="https://vincentwei1021.github.io/mg-styles-15/"><img src="docs/readme/cover.webp" width="100%" alt="15 Motion Design Styles: all fifteen films playing side by side"></a>

[**▶ Watch all 15 films with sound · 在线观看**](https://vincentwei1021.github.io/mg-styles-15/)

**English** | [简体中文](README.zh-CN.md)

![films](https://img.shields.io/badge/films-15-ff8a3d) ![made with](https://img.shields.io/badge/made%20with-Claude%20Opus%205.5-d97757) [![license](https://img.shields.io/badge/license-MIT-blue)](LICENSE) [![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-live-2ea44f)](https://vincentwei1021.github.io/mg-styles-15/) <a href="#wechat-community"><img src="https://img.shields.io/badge/WeChat%20community-07C160?style=flat&amp;logo=wechat&amp;logoColor=white" alt="WeChat community" height="20"></a>

</div>

> **中文用户请看这里：[完整中文说明 README.zh-CN.md](README.zh-CN.md)**<br>
> English readers: keep reading below.

## Using the prompts

1. Choose a **Prompt** link in the table below. The previews link to the [upstream gallery](https://vincentwei1021.github.io/mg-styles-15/), which hosts the reference films and their original prompts. Get the adapted prompts from [this fork](prompts/).
2. Send the code block with the question, audience, scope, and any existing narration or script. Allow time for viewers to see each result.
3. Match the pace to the reasoning. Let viewers locate a new object before it changes. Keep intermediate steps visible during a derivation, align comparisons, and shorten familiar repetitions. When comparing styles, use the same explanation and narration.
4. When using `harness/render.mjs`, set `window.DEMO.duration` or `--duration` in seconds for each scene and supply the full audio mix. Check clarity and motion with [rubric.md](rubric.md).

## Reference films and source

[Vincentwei1021’s original project](https://github.com/Vincentwei1021/mg-styles-15) contains 15 reference films coded by Claude Opus 5.5 using SVG, Canvas, WebGL, Three.js or Blender. Each demo’s cue sheet and synthesised soundtrack belong to its reference film. The adapted prompts prioritise narration, visual focus and motion detail.

## The 15 styles

Click a film to watch it with sound on the page.

<table>
<tr>
<td align="center" valign="top" width="33%"><a href="https://vincentwei1021.github.io/mg-styles-15/#05-cel-boil"><img src="docs/readme/films/05-cel-boil.webp" width="100%" alt="Frame-by-Frame / Line Boil: HAND MADE"></a><br><b>01 · Frame-by-Frame / Line Boil</b><br><sub>HAND MADE</sub><br><sub><a href="prompts/05-cel-boil.md">Prompt</a> · <a href="demos/05-cel-boil">Source</a></sub></td>
<td align="center" valign="top" width="33%"><a href="https://vincentwei1021.github.io/mg-styles-15/#03-isometric"><img src="docs/readme/films/03-isometric.webp" width="100%" alt="Isometric 2.5D: ISOPOLIS — Let the City Grow"></a><br><b>02 · Isometric 2.5D</b><br><sub>ISOPOLIS — Let the City Grow</sub><br><sub><a href="prompts/03-isometric.md">Prompt</a> · <a href="demos/03-isometric">Source</a></sub></td>
<td align="center" valign="top" width="33%"><a href="https://vincentwei1021.github.io/mg-styles-15/#01-flat-vector"><img src="docs/readme/films/01-flat-vector.webp" width="100%" alt="Flat Vector: popwise — One Dot"></a><br><b>03 · Flat Vector</b><br><sub>popwise — One Dot</sub><br><sub><a href="prompts/01-flat-vector.md">Prompt</a> · <a href="demos/01-flat-vector">Source</a></sub></td>
</tr>
<tr>
<td align="center" valign="top" width="33%"><a href="https://vincentwei1021.github.io/mg-styles-15/#02-line-art"><img src="docs/readme/films/02-line-art.webp" width="100%" alt="Line Art: ATELIER LINEA — One Line"></a><br><b>04 · Line Art</b><br><sub>ATELIER LINEA — One Line</sub><br><sub><a href="prompts/02-line-art.md">Prompt</a> · <a href="demos/02-line-art">Source</a></sub></td>
<td align="center" valign="top" width="33%"><a href="https://vincentwei1021.github.io/mg-styles-15/#04-3d-render"><img src="docs/readme/films/04-3d-render.webp" width="100%" alt="3D Render: soft. — Soft Landing · C4D / Blender look"></a><br><b>05 · 3D Render</b><br><sub>soft. — Soft Landing · C4D / Blender look</sub><br><sub><a href="prompts/04-3d-render.md">Prompt</a> · <a href="demos/04-3d-render">Source</a></sub></td>
<td align="center" valign="top" width="33%"><a href="https://vincentwei1021.github.io/mg-styles-15/#08-morph"><img src="docs/readme/films/08-morph.webp" width="100%" alt="Shape Morph: morphe. — One Shape, Every Story"></a><br><b>06 · Shape Morph</b><br><sub>morphe. — One Shape, Every Story</sub><br><sub><a href="prompts/08-morph.md">Prompt</a> · <a href="demos/08-morph">Source</a></sub></td>
</tr>
<tr>
<td align="center" valign="top" width="33%"><a href="https://vincentwei1021.github.io/mg-styles-15/#19-paperclip"><img src="docs/readme/films/19-paperclip.webp" width="100%" alt="Sticker Explainer: How Many Elements Hide in a Phone?"></a><br><b>07 · Sticker Explainer</b><br><sub>How Many Elements Hide in a Phone?</sub><br><sub><a href="prompts/19-paperclip.md">Prompt</a> · <a href="demos/19-paperclip">Source</a></sub></td>
<td align="center" valign="top" width="33%"><a href="https://vincentwei1021.github.io/mg-styles-15/#22-hud"><img src="docs/readme/films/22-hud.webp" width="100%" alt="Cyberpunk HUD / FUI: KESTREL-9 · Target Acquired"></a><br><b>08 · Cyberpunk HUD / FUI</b><br><sub>KESTREL-9 · Target Acquired</sub><br><sub><a href="prompts/22-hud.md">Prompt</a> · <a href="demos/22-hud">Source</a></sub></td>
<td align="center" valign="top" width="33%"><a href="https://vincentwei1021.github.io/mg-styles-15/#06-collage"><img src="docs/readme/films/06-collage.webp" width="100%" alt="Collage / Cut-out: NOGGIN Quarterly"></a><br><b>09 · Collage / Cut-out</b><br><sub>NOGGIN Quarterly</sub><br><sub><a href="prompts/06-collage.md">Prompt</a> · <a href="demos/06-collage">Source</a></sub></td>
</tr>
<tr>
<td align="center" valign="top" width="33%"><a href="https://vincentwei1021.github.io/mg-styles-15/#12-aurora-glass"><img src="docs/readme/films/12-aurora-glass.webp" width="100%" alt="Aurora & Glassmorphism: Aurora — Think in Light"></a><br><b>10 · Aurora &amp; Glassmorphism</b><br><sub>Aurora — Think in Light</sub><br><sub><a href="prompts/12-aurora-glass.md">Prompt</a> · <a href="demos/12-aurora-glass">Source</a></sub></td>
<td align="center" valign="top" width="33%"><a href="https://vincentwei1021.github.io/mg-styles-15/#09-bauhaus"><img src="docs/readme/films/09-bauhaus.webp" width="100%" alt="Geometric Bauhaus: KONSTRUKTION · 20 Beats"></a><br><b>11 · Geometric Bauhaus</b><br><sub>KONSTRUKTION · 20 Beats</sub><br><sub><a href="prompts/09-bauhaus.md">Prompt</a> · <a href="demos/09-bauhaus">Source</a></sub></td>
<td align="center" valign="top" width="33%"><a href="https://vincentwei1021.github.io/mg-styles-15/#10-synthwave"><img src="docs/readme/films/10-synthwave.webp" width="100%" alt="80s Synthwave / VHS: NEON DRIVE — Midnight 1986"></a><br><b>12 · 80s Synthwave / VHS</b><br><sub>NEON DRIVE — Midnight 1986</sub><br><sub><a href="prompts/10-synthwave.md">Prompt</a> · <a href="demos/10-synthwave">Source</a></sub></td>
</tr>
<tr>
<td align="center" valign="top" width="33%"><a href="https://vincentwei1021.github.io/mg-styles-15/#20-pixel"><img src="docs/readme/films/20-pixel.webp" width="100%" alt="Pixel Art: PIXEL QUEST"></a><br><b>13 · Pixel Art</b><br><sub>PIXEL QUEST</sub><br><sub><a href="prompts/20-pixel.md">Prompt</a> · <a href="demos/20-pixel">Source</a></sub></td>
<td align="center" valign="top" width="33%"><a href="https://vincentwei1021.github.io/mg-styles-15/#07-liquid"><img src="docs/readme/films/07-liquid.webp" width="100%" alt="Liquid Motion: drop. — It All Starts with a Drop"></a><br><b>14 · Liquid Motion</b><br><sub>drop. — It All Starts with a Drop</sub><br><sub><a href="prompts/07-liquid.md">Prompt</a> · <a href="demos/07-liquid">Source</a></sub></td>
<td align="center" valign="top" width="33%"><a href="https://vincentwei1021.github.io/mg-styles-15/#18-hanazi"><img src="docs/readme/films/18-hanazi.webp" width="100%" alt="Variety Captions: Miaowu Diary EP.07 · 9:16 vertical"></a><br><b>15 · Variety Captions</b><br><sub>Miaowu Diary EP.07 · 9:16 vertical</sub><br><sub><a href="prompts/18-hanazi.md">Prompt</a> · <a href="demos/18-hanazi">Source</a></sub></td>
</tr>
</table>

## Reproduce the reference films

| Needs | For | How |
|---|---|---|
| Node.js 22.12 or later | The renderer and the films' npm packages | [nodejs.org](https://nodejs.org), then `npm install` |
| Google Chrome | Capturing frames headlessly | Found in its default macOS location; elsewhere set `MG_CHROME=<path>` |
| ffmpeg | Joining picture and sound | `brew install ffmpeg` or `sudo apt install ffmpeg` |
| Python 3.11 or later | The soundtracks (`audio.py`) and the asset scripts | `pip install -r requirements.txt` |
| Blender | Only the 3D film | [demos/04-3d-render/README.md](demos/04-3d-render/README.md) |
| The fonts | Lettering that matches the films | Not in the repository; [assets/fonts/README.md](assets/fonts/README.md) lists them |

```bash
# from the repository root
npm install
pip install -r requirements.txt
python3 demos/01-flat-vector/audio.py          # soundtrack → demos/01-flat-vector/out/audio.wav
node harness/render.mjs demos/01-flat-vector   # render every frame → demos/01-flat-vector/out/video.mp4
python3 -m http.server 8000                    # preview: http://localhost:8000/harness/preview.html?demo=01-flat-vector
```

- Serve from the repository root: the paths inside the films (`/assets/...`, `/node_modules/...`) are relative to it.
- The 3D film's picture is a Blender-rendered frame sequence; the steps are in [demos/04-3d-render/README.md](demos/04-3d-render/README.md).

## What is in the repository

| Path | Contents |
|---|---|
| `index.html`, `site/` | The showcase page: each style's film, description, prompt and a source browser, in English and Chinese |
| `videos/` | The 15 films and their cover frames. 8 use the original streams as they are; the other 7 were 37–100 Mb/s, too heavy to stream on the web, and were re-encoded to H.264 under 28 Mb/s |
| `prompts/` | One bilingual explainer prompt per style, with Chinese instructions |
| `demos/<name>/` | Each film's source: the picture code (`index.html` and JS), the soundtrack script `audio.py`, the timing sheet `cues.json`, and the scripts that generated the film's own assets |
| `harness/render.mjs` | The renderer: captures every frame in headless Chrome, then muxes video and audio with ffmpeg |
| `harness/preview.html` | Scrub through any film in the browser |
| `lib/audio/` | mgaudio, the toolkit that synthesises the music and sound effects, plus the 103 instrument samples the 15 soundtracks use |
| `assets/` | Textures and the HDRI the films share; a list of the fonts (the font files are not in the repository) |
| `rubric.md`, `template.md` | A review prompt; a template for writing a prompt for a new style |
| `docs/` | The images in this README: the cover, the diagram, the film previews and the page screenshots |

## Deploy your own copy

1. Fork this repository, or push all of its files (including `.nojekyll`) to the `main` branch of your own repository. The largest file is 38 MB, under GitHub's 100 MB per-file limit, so Git LFS is not needed.
2. In the repository, open Settings → Pages → Build and deployment, choose Deploy from a branch, branch `main`, folder `/ (root)`. On a free account Pages works only for public repositories.
3. A minute or two later, open `https://<user>.github.io/<repo>/`. The page detects the repository by itself, so "Open on GitHub" jumps to the right file; with a custom domain, put the repository URL in `<meta name="repo">` in `index.html`.

The site is about 575 MB, 420 MB of it video. GitHub Pages allows 1 GB per site and a soft limit of 100 GB of traffic a month; videos download only when played.

## Good to know

- The font files are not in the repository: their licences differ, and the Chinese fonts are large. [assets/fonts/README.md](assets/fonts/README.md) lists which ones are needed and where they go. Without them the browser falls back to system fonts, and the lettering will differ from the films.
- The same prompt makes a different film every time. Each original film went through several rounds of iteration; a single run usually does not reach the same finish.
- The soundtrack scripts are deterministic: rerun in the same environment, they give the same result every time. Rerun with the versions in `requirements.txt`, 4 of them match the films' audio (within the least significant bit) and the other 11 differ in places, probably because of changes in the numerical libraries.
- When you make your own films, use only assets licensed for commercial use (CC0, OFL and the like). The prompts already ask for this.

## License

- The code, prompts, docs and films made for this project are released under the [MIT License](LICENSE).
- Third-party files keep their own licences. The instrument samples (VCSL), the HDRI, the paper texture, the photos and the HUD film's map data (Natural Earth) are CC0 or public domain. `site/vendor/highlight.min.js` is BSD-3-Clause ([its licence](site/vendor/highlight.LICENSE)). The glyph outlines in `demos/04-3d-render/assets/mesh/` and `demos/08-morph/glyphs.json` come from fonts under the SIL Open Font License and stay under it.
- The font files are not in the repository and keep their own licences; [assets/fonts/README.md](assets/fonts/README.md) lists them.

<a id="support"></a>

## ☕ Support this project

If this project helped you, you're welcome to buy me a coffee and support its continued development and maintenance.

<a href="https://ko-fi.com/vincentwei"><img src="https://storage.ko-fi.com/cdn/kofi2.png?v=6" alt="Buy me a coffee on Ko-fi" height="40"></a>

One-time tip on Ko-fi with a card or PayPal. In mainland China? Use WeChat below:

<img src="assets/wechat-sponsor.jpg" alt="WeChat sponsorship QR code" width="280">

Scan with WeChat; any amount is appreciated. On a phone, save the image and select it from your album in WeChat's Scan feature.

Sponsorship is entirely optional. Stars, feedback, and sharing are just as welcome. Sponsorship does not change this project's license terms.

## About

Made by [Vincentwei1021](https://github.com/Vincentwei1021) with Claude Opus 5.5. The page is at https://vincentwei1021.github.io/mg-styles-15/ and the repository at https://github.com/Vincentwei1021/mg-styles-15. If you build on these prompts or this code, a link back is appreciated.

<a id="wechat-community"></a>

## 💬 WeChat community

To join Vincent’s AI community, scan the QR code below with WeChat and add “宇宙常数” as a contact. This account will then invite you to the group to chat about AI applications, coding, and video creation.

<a href="assets/wechat-group.png?v=contact-eb806142-v2"><img src="assets/wechat-group.png?v=contact-eb806142-v2" alt="WeChat QR code to add 宇宙常数 as a contact" width="400"></a>

This QR code adds a contact; it does not join the group directly. On a phone, save the image, then open WeChat’s Scan feature and select it from your album.

If you have trouble adding the contact or joining the group, [contact Vincent on X](https://x.com/VincentWei93).
