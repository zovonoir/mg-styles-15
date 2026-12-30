<div align="center">

# 15 种 MG 动效风格 · 讲解视频版

按旁白和演示安排时长。用原片和源码研究动作，用本仓库的提示词制作分章节的讲解视频。

[03 · 扁平矢量动画](prompts/01-flat-vector.md) · [06 · 形变动画](prompts/08-morph.md) · [评审标准](rubric.md) · [风格模板](template.md)

<a href="#support"><img src="https://img.shields.io/badge/%E2%98%95%20%E6%94%AF%E6%8C%81%E4%BD%9C%E8%80%85-16803C?style=for-the-badge" alt="☕ 支持作者" height="32"></a>

<a href="https://vincentwei1021.github.io/mg-styles-15/?lang=zh"><img src="docs/readme/cover.webp" width="100%" alt="15 种 MG 动态设计风格：15 支成片同时播放"></a>

[**▶ 在线观看全部 15 支（带声音）· Watch online**](https://vincentwei1021.github.io/mg-styles-15/?lang=zh)

[English](README.md) | **简体中文**

![films](https://img.shields.io/badge/films-15-ff8a3d) ![made with](https://img.shields.io/badge/made%20with-Claude%20Opus%205.5-d97757) [![license](https://img.shields.io/badge/license-MIT-blue)](LICENSE) [![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-live-2ea44f)](https://vincentwei1021.github.io/mg-styles-15/?lang=zh) <a href="#wechat-community"><img src="https://img.shields.io/badge/%E5%BE%AE%E4%BF%A1%E7%BE%A4-07C160?style=flat&amp;logo=wechat&amp;logoColor=white" alt="微信群" height="20"></a>

</div>

> **English readers: see [README.md](README.md) for the full English guide.**<br>
> 中文用户：往下看就是完整的中文说明。

## 怎么使用

1. 在下表选一种风格，点击「提示词」。封面和片名链接通向[上游作品展示页](https://vincentwei1021.github.io/mg-styles-15/?lang=zh)，那里展示原片和原始提示词。讲解版请用本仓库的 [prompts/](prompts/)。
2. 复制提示词代码块，附上讲解问题、观众基础、制作范围、现有讲稿或录音。每个镜头按实际旁白和理解所需的停顿计时。
3. 按理解难度安排节奏。首次出现的对象留出辨认时间，推导时保留中间步骤，对比时对齐参照，重复操作可加快。试做不同风格时，共用同一段讲稿与旁白。
4. 复用 `harness/render.mjs` 时，按场景显式设置 `window.DEMO.duration` 或 `--duration`（秒），并传入对应的完整混音。用 [rubric.md](rubric.md) 复查讲解和动作。

## 原片与源码

[Vincentwei1021 的原项目](https://github.com/Vincentwei1021/mg-styles-15) 收录了 15 支由 Claude Opus 5.5 编码制作的参考片。下方原片采用 SVG、Canvas、WebGL、Three.js 或 Blender，配乐与音效由各自的 `audio.py` 合成。每个示例的时间表和音轨对应那支原片。讲解版提示词以旁白为主，强调动作细节、视线引导与可读性。

## 15 种风格

点成片可以在网页上带声音观看。

<table>
<tr>
<td align="center" valign="top" width="33%"><a href="https://vincentwei1021.github.io/mg-styles-15/?lang=zh#05-cel-boil"><img src="docs/readme/films/05-cel-boil.webp" width="100%" alt="逐帧手绘 / 线条沸腾: 手作 HAND MADE"></a><br><b>01 · 逐帧手绘 / 线条沸腾</b><br><sub>手作 HAND MADE</sub><br><sub><a href="prompts/05-cel-boil.md">提示词</a> · <a href="demos/05-cel-boil">源码</a></sub></td>
<td align="center" valign="top" width="33%"><a href="https://vincentwei1021.github.io/mg-styles-15/?lang=zh#03-isometric"><img src="docs/readme/films/03-isometric.webp" width="100%" alt="等轴 2.5D: ISOPOLIS「让城市自己生长」"></a><br><b>02 · 等轴 2.5D</b><br><sub>ISOPOLIS「让城市自己生长」</sub><br><sub><a href="prompts/03-isometric.md">提示词</a> · <a href="demos/03-isometric">源码</a></sub></td>
<td align="center" valign="top" width="33%"><a href="https://vincentwei1021.github.io/mg-styles-15/?lang=zh#01-flat-vector"><img src="docs/readme/films/01-flat-vector.webp" width="100%" alt="扁平矢量动画: popwise「One Dot」"></a><br><b>03 · 扁平矢量动画</b><br><sub>popwise「One Dot」</sub><br><sub><a href="prompts/01-flat-vector.md">提示词</a> · <a href="demos/01-flat-vector">源码</a></sub></td>
</tr>
<tr>
<td align="center" valign="top" width="33%"><a href="https://vincentwei1021.github.io/mg-styles-15/?lang=zh#02-line-art"><img src="docs/readme/films/02-line-art.webp" width="100%" alt="线条动画: ATELIER LINEA「一笔画」"></a><br><b>04 · 线条动画</b><br><sub>ATELIER LINEA「一笔画」</sub><br><sub><a href="prompts/02-line-art.md">提示词</a> · <a href="demos/02-line-art">源码</a></sub></td>
<td align="center" valign="top" width="33%"><a href="https://vincentwei1021.github.io/mg-styles-15/?lang=zh#04-3d-render"><img src="docs/readme/films/04-3d-render.webp" width="100%" alt="3D 渲染系: soft.「柔软着陆」 · C4D/Blender 质感"></a><br><b>05 · 3D 渲染系</b><br><sub>soft.「柔软着陆」 · C4D/Blender 质感</sub><br><sub><a href="prompts/04-3d-render.md">提示词</a> · <a href="demos/04-3d-render">源码</a></sub></td>
<td align="center" valign="top" width="33%"><a href="https://vincentwei1021.github.io/mg-styles-15/?lang=zh#08-morph"><img src="docs/readme/films/08-morph.webp" width="100%" alt="形变动画: morphe.「一形万象」"></a><br><b>06 · 形变动画</b><br><sub>morphe.「一形万象」</sub><br><sub><a href="prompts/08-morph.md">提示词</a> · <a href="demos/08-morph">源码</a></sub></td>
</tr>
<tr>
<td align="center" valign="top" width="33%"><a href="https://vincentwei1021.github.io/mg-styles-15/?lang=zh#19-paperclip"><img src="docs/readme/films/19-paperclip.webp" width="100%" alt="粗描边贴纸人科普 MG: 一部手机里，藏着多少种元素？"></a><br><b>07 · 粗描边贴纸人科普 MG</b><br><sub>一部手机里，藏着多少种元素？</sub><br><sub><a href="prompts/19-paperclip.md">提示词</a> · <a href="demos/19-paperclip">源码</a></sub></td>
<td align="center" valign="top" width="33%"><a href="https://vincentwei1021.github.io/mg-styles-15/?lang=zh#22-hud"><img src="docs/readme/films/22-hud.webp" width="100%" alt="赛博朋克 HUD / FUI: 隼眼-9 · 目标锁定"></a><br><b>08 · 赛博朋克 HUD / FUI</b><br><sub>隼眼-9 · 目标锁定</sub><br><sub><a href="prompts/22-hud.md">提示词</a> · <a href="demos/22-hud">源码</a></sub></td>
<td align="center" valign="top" width="33%"><a href="https://vincentwei1021.github.io/mg-styles-15/?lang=zh#06-collage"><img src="docs/readme/films/06-collage.webp" width="100%" alt="拼贴剪贴: NOGGIN 脑洞季刊"></a><br><b>09 · 拼贴剪贴</b><br><sub>NOGGIN 脑洞季刊</sub><br><sub><a href="prompts/06-collage.md">提示词</a> · <a href="demos/06-collage">源码</a></sub></td>
</tr>
<tr>
<td align="center" valign="top" width="33%"><a href="https://vincentwei1021.github.io/mg-styles-15/?lang=zh#12-aurora-glass"><img src="docs/readme/films/12-aurora-glass.webp" width="100%" alt="弥散渐变 / 玻璃拟态: Aurora「思考，自有光」"></a><br><b>10 · 弥散渐变 / 玻璃拟态</b><br><sub>Aurora「思考，自有光」</sub><br><sub><a href="prompts/12-aurora-glass.md">提示词</a> · <a href="demos/12-aurora-glass">源码</a></sub></td>
<td align="center" valign="top" width="33%"><a href="https://vincentwei1021.github.io/mg-styles-15/?lang=zh#09-bauhaus"><img src="docs/readme/films/09-bauhaus.webp" width="100%" alt="几何构成 / 包豪斯: 二十拍构成 KONSTRUKTION"></a><br><b>11 · 几何构成 / 包豪斯</b><br><sub>二十拍构成 KONSTRUKTION</sub><br><sub><a href="prompts/09-bauhaus.md">提示词</a> · <a href="demos/09-bauhaus">源码</a></sub></td>
<td align="center" valign="top" width="33%"><a href="https://vincentwei1021.github.io/mg-styles-15/?lang=zh#10-synthwave"><img src="docs/readme/films/10-synthwave.webp" width="100%" alt="复古 80s Synthwave / VHS: NEON DRIVE「霓虹夜驰 1986」"></a><br><b>12 · 复古 80s Synthwave / VHS</b><br><sub>NEON DRIVE「霓虹夜驰 1986」</sub><br><sub><a href="prompts/10-synthwave.md">提示词</a> · <a href="demos/10-synthwave">源码</a></sub></td>
</tr>
<tr>
<td align="center" valign="top" width="33%"><a href="https://vincentwei1021.github.io/mg-styles-15/?lang=zh#20-pixel"><img src="docs/readme/films/20-pixel.webp" width="100%" alt="像素风: PIXEL QUEST 像素冒险"></a><br><b>13 · 像素风</b><br><sub>PIXEL QUEST 像素冒险</sub><br><sub><a href="prompts/20-pixel.md">提示词</a> · <a href="demos/20-pixel">源码</a></sub></td>
<td align="center" valign="top" width="33%"><a href="https://vincentwei1021.github.io/mg-styles-15/?lang=zh#07-liquid"><img src="docs/readme/films/07-liquid.webp" width="100%" alt="液态流动: drop.「万物始于一滴」"></a><br><b>14 · 液态流动</b><br><sub>drop.「万物始于一滴」</sub><br><sub><a href="prompts/07-liquid.md">提示词</a> · <a href="demos/07-liquid">源码</a></sub></td>
<td align="center" valign="top" width="33%"><a href="https://vincentwei1021.github.io/mg-styles-15/?lang=zh#18-hanazi"><img src="docs/readme/films/18-hanazi.webp" width="100%" alt="综艺花字: 喵呜日记 EP.07 · 9:16 竖屏"></a><br><b>15 · 综艺花字</b><br><sub>喵呜日记 EP.07 · 9:16 竖屏</sub><br><sub><a href="prompts/18-hanazi.md">提示词</a> · <a href="demos/18-hanazi">源码</a></sub></td>
</tr>
</table>

## 复现参考原片

| 需要 | 用来 | 怎么装 |
|---|---|---|
| Node.js 22.12 或更新 | 渲染脚本和片子用到的 npm 包 | [nodejs.org](https://nodejs.org)，然后 `npm install` |
| Google Chrome | 无头逐帧截图 | macOS 默认位置会自动找到；其他系统用 `MG_CHROME=<路径>` 指定 |
| ffmpeg | 合成画面和音轨 | `brew install ffmpeg` 或 `sudo apt install ffmpeg` |
| Python 3.11 或更新 | 配乐脚本（`audio.py`）和生成素材的脚本 | `pip install -r requirements.txt` |
| Blender | 只有 3D 那支要用 | [demos/04-3d-render/README.md](demos/04-3d-render/README.md) |
| 字体 | 让字形和成片一致 | 不在仓库里，清单见 [assets/fonts/README.md](assets/fonts/README.md) |

```bash
# 在仓库根目录
npm install
pip install -r requirements.txt
python3 demos/01-flat-vector/audio.py          # 合成配乐 → demos/01-flat-vector/out/audio.wav
node harness/render.mjs demos/01-flat-vector   # 逐帧渲染 → demos/01-flat-vector/out/video.mp4
python3 -m http.server 8000                    # 预览：http://localhost:8000/harness/preview.html?demo=01-flat-vector
```

- 页面要从仓库根目录起服务，片子里的路径（`/assets/...`、`/node_modules/...`）都相对根目录。
- 3D 那支的画面是 Blender 渲染的序列帧，步骤见 [demos/04-3d-render/README.md](demos/04-3d-render/README.md)。

## 仓库里有什么

| 路径 | 内容 |
|---|---|
| `index.html`、`site/` | 展示页：每种风格的成片、风格说明、提示词和源码浏览，中英文可切换 |
| `videos/` | 15 支成片和封面帧。8 支直接用原片码流；另外 7 支原片码率 37–100 Mb/s，网页播放太吃带宽，重新压成了 28 Mb/s 以内的 H.264 |
| `prompts/` | 每种风格一份讲解版提示词，附用法 |
| `demos/<名字>/` | 每支片的源码：画面代码（`index.html` 和 js）、配乐脚本 `audio.py`、时间点 `cues.json`，以及生成片中素材的脚本 |
| `harness/render.mjs` | 渲染脚本：无头 Chrome 逐帧截图，ffmpeg 合成视频和音轨 |
| `harness/preview.html` | 在浏览器里拖时间轴看任意一帧 |
| `lib/audio/` | 配乐和音效的合成工具包 mgaudio，加上 15 支配乐用到的 103 个乐器采样 |
| `assets/` | 片子共用的纹理和 HDRI；字体清单（字体文件不在仓库里） |
| `rubric.md`、`template.md` | 评审用的提示词；写一种新风格的模板 |
| `docs/` | README 里的图：封面、流程图、成片预览和页面截图 |

## 部署自己的一份

1. Fork 这个仓库，或者把全部文件（包括 `.nojekyll`）推到你自己的仓库的 `main` 分支。最大的单个文件 38 MB，在 GitHub 100 MB 的单文件上限以内，不需要 Git LFS。
2. 仓库 Settings → Pages → Build and deployment，Source 选 Deploy from a branch，分支 `main`，目录 `/ (root)`。免费账号只能给公开仓库开 Pages。
3. 一两分钟后打开 `https://<用户名>.github.io/<仓库名>/`。页面会自己识别仓库地址，「在 GitHub 查看」按钮直接跳到对应文件；用自定义域名时，在 `index.html` 的 `<meta name="repo">` 里填上仓库地址。

整个站点约 575 MB，其中视频 420 MB。GitHub Pages 的站点上限是 1 GB，每月流量软上限 100 GB；视频只有点播放才会下载。

## 需要知道的

- 字体文件没有放进仓库（授权各不相同，中文字体也很大）。需要哪些、放在哪里，见 [assets/fonts/README.md](assets/fonts/README.md)。缺字体时浏览器会用系统字体代替，画面里的字形会和成片不一样。
- 同一份提示词每次做出来的片子都不一样。原片每支都经过多轮迭代，一次运行通常达不到原片的完成度。
- 配乐脚本是确定性的：同一环境下重跑，结果每次相同。用 `requirements.txt` 里的版本重跑，有 4 支和成片音轨一致（误差在最低有效位以内），其余 11 支有局部差异，原因可能是数值库版本的变化。
- 做自己的片子时，字体、图片等素材请只用允许商用的授权（CC0、OFL 等），提示词里已经这样要求。

## 许可

- 这个项目自己做的代码、提示词、文档和成片按 [MIT 许可](LICENSE) 发布。
- 第三方文件保留各自的许可：乐器采样（VCSL）、HDRI、纸张纹理、片中的照片，以及 HUD 那支的地图数据（Natural Earth），都是 CC0 或公有领域；`site/vendor/highlight.min.js` 是 BSD-3-Clause（[许可文本](site/vendor/highlight.LICENSE)）；`demos/04-3d-render/assets/mesh/` 和 `demos/08-morph/glyphs.json` 里的字形轮廓取自 SIL OFL 许可的字体，仍按 OFL。
- 字体文件不在仓库里，各有各的许可，清单见 [assets/fonts/README.md](assets/fonts/README.md)。

<a id="support"></a>

## ☕ 支持作者

如果这个项目帮到了你，欢迎请我喝杯咖啡，支持后续开发与维护。

<a href="https://ko-fi.com/vincentwei"><img src="https://storage.ko-fi.com/cdn/kofi2.png?v=6" alt="在 Ko-fi 请我喝杯咖啡" height="40"></a>

海外用户可通过 Ko-fi 用银行卡或 PayPal 一次性支持；国内用户可用下方微信：

<img src="assets/wechat-sponsor.jpg" alt="微信赞助收款码" width="280">

微信扫一扫，金额随意。手机查看时，可保存图片，再在微信「扫一扫」中从相册选择。

赞助完全自愿，Star、反馈和分享同样感谢。赞助不改变本项目现有的许可条款。

## 关于

由 [Vincentwei1021](https://github.com/Vincentwei1021) 和 Claude Opus 5.5 一起完成。网页在 https://vincentwei1021.github.io/mg-styles-15/?lang=zh ，仓库在 https://github.com/Vincentwei1021/mg-styles-15 。如果你在这些提示词或代码的基础上做东西，欢迎附上这里的链接。

<a id="wechat-community"></a>

## 💬 微信群

如需加入 Vincent 的 AI 交流群，请先用微信扫描下方二维码，添加「宇宙常数」为好友，再由该账号邀请你进群，一起交流 AI 应用、编程和视频创作。

<a href="assets/wechat-group.png?v=contact-eb806142-v2"><img src="assets/wechat-group.png?v=contact-eb806142-v2" alt="宇宙常数 微信添加好友二维码" width="400"></a>

这是添加好友的二维码，不是直接入群二维码。手机查看时，可保存图片，再在微信「扫一扫」中从相册选择。

如遇添加或入群问题，可[通过 X 联系 Vincent](https://x.com/VincentWei93)。
