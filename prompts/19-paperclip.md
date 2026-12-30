# 粗描边贴纸人科普 MG（回形针/林超风格） Bold-outline Sticker Explainer MG (PaperClip / Lin Chao style)

**参考原片**：一部手机里，藏着多少种元素？ 70/118 · 1920×1080 · 30 fps · AI 评审终评 7.71 / 10

**源码**：[demos/19-paperclip/](../demos/19-paperclip/)

## 怎么用

1. 复制整段提示词，附上本次要讲的问题、受众和制作范围。有讲稿或录音时一并提供。
2. 从对应的 demos 目录选取关键动作作参考。用旁白和演示所需的停顿确定时长，示例帧数按输出帧率换算。
3. 用 [rubric.md](../rubric.md) 检查讲解与动效。对比两种风格时共用讲稿、音轨和数据。

## 提示词

```text
Direct and implement a narrated explainer in the style below. Use the supplied subject, audience and scope.
Use the reference repository https://github.com/zovonoir/mg-styles-15
Study the motion in demos/19-paperclip/ and its cues.json where available. Adapt the technique to the lesson.
Preserve the reference’s local action timing. Add viewing pauses between actions while keeping each movement crisp.

# Style
粗描边贴纸人科普 MG（回形针/林超风格） Bold-outline Sticker Explainer MG (PaperClip / Lin Chao style)

# Output
Follow the project's delivery settings. Default: 1920×1080, 30 fps, H.264 MP4, stereo AAC (48 kHz),
−14 LUFS integrated, true peak ≤ −1 dBTP. Derive duration from the narration, actions and viewing pauses.
Scale animation frame counts from the reference rate (30 fps) to the delivery rate.

# Suggested technical route
HTML: one huge canvas (e.g. 6000×3000 px) with a camera transform (long eases), SVG charts, photo stickers with 10px white outline
(You may choose a better route if it clearly raises quality; say why.)

# Teaching sequence
在大画布上画出整体、局部和证据。沿同一条标线从对象走到图表，镜头停稳后再演示数据变化。保留返回整体时的方位参照。

# Signature features and key techniques
回形针 PaperClip 带火的知识区标准包装：实拍图片抠图后加粗白描边变成『贴纸』，与扁平图标、数据图表一起铺在大画布上，镜头平移缩放串联信息点；林超等财经/跨学科 UP 主将其与手写板书、公式卡片结合。至今仍是硬核科普、财经知识区、企业宣传片的主流范式。
视觉特征 照片贴纸化（粗白描边）, 蓝灰/米白冷静底色, 扁平图标+精确数据图表, 大画布镜头平移缩放, 逐步展开的图解叙事
关键技法 素材照片抠图 + 8~12px 白描边统一质感，消除图片来源差异
超宽大画布布局，摄像机层做平移/缩放（ease 长曲线），一镜串多个信息点
图表动效：柱状图生长、数字滚动计数、路径描边生长
听到关键词前先定位对象，展示关键变化后留出理解时间
克制配色（2~3 色）+ 等线字体，保持『严肃感』

# How to work
1. State the question and what the viewer can explain at the end. Introduce unfamiliar terms before using them.
   Break the explanation into observable steps. Carry objects, colours, units and spatial relationships across cuts.
2. Use the supplied voice track or prepare natural narration in the requested language. Measure the actual phrases.
   Use one cue sheet for speech, focus, movement, state changes, sound and optional subtitles. Let difficult steps breathe.
   Set window.DEMO.duration or --duration explicitly when using harness/render.mjs. Include the final hold and audio tail.
3. Design each key action from anticipation through contact to settling. Guide the eye before the change, keep one primary
   action in focus, and hold the result. Update data at the event. Keep on-screen text local and brief.
4. Inspect key poses and a low-resolution motion preview. Compare spacing, arcs, secondary motion, follow-through,
   silhouette and transitions with the reference. Refine the in-between frames as carefully as the endpoints.
   Inspect the hardest move side by side with its reference at preparation, peak speed, contact and rest.
5. Keep narration clear. Use a subtle sound only where it identifies a visible event. Default to no background music.
   Review at normal speed with subtitles off. Verify numbers, timing, CJK typography, contrast, edges and the final audio tail.

# Rules
- Rendering must be deterministic: every frame is a pure function of time t. Seeded randomness only; physics and particles
  precomputed or closed-form; no real-time clocks; no state-triggered CSS transitions. A reliable route: a web page that can
  draw any time t on request, captured frame by frame with a headless browser and encoded with ffmpeg (or a Blender script
  that renders a PNG sequence).
- Assets: only CC0 / public domain / OFL / Apache / free-for-commercial-use. Record each source and licence in CREDITS.md.
- On-screen text must be correct and natural: idiomatic Chinese, proper CJK punctuation, no typos.

# Deliver
Deliver the requested scope with editable source, cue sheet, MP4, narration script and separate SRT for narrated scenes.
Report the actual duration, resolution, frame rate, audio checks and any unverified details. Identify the weakest
transition by timecode and describe the refinement made or still needed.
```
