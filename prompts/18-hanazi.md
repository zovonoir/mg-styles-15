# 综艺花字 Variety Show Kinetic Captions (Hanazi)

**参考原片**：喵呜日记 EP.07「今日份快乐」 · 1080×1920 · 30 fps · AI 评审终评 7.64 / 10

**源码**：[demos/18-hanazi/](../demos/18-hanazi/)

## 怎么用

1. 复制整段提示词，附上本次要讲的问题、受众和制作范围。有讲稿或录音时一并提供。
2. 从对应的 demos 目录选取关键动作作参考。用旁白和演示所需的停顿确定时长，示例帧数按输出帧率换算。
3. 用 [rubric.md](../rubric.md) 检查讲解与动效。对比两种风格时共用讲稿、音轨和数据。

## 提示词

```text
Direct and implement a narrated explainer in the style below. Use the supplied subject, audience and scope.
Use the reference repository https://github.com/zovonoir/mg-styles-15
Study the motion in demos/18-hanazi/ and its cues.json where available. Adapt the technique to the lesson.
Preserve the reference’s local action timing. Add viewing pauses between actions while keeping each movement crisp.

# Style
综艺花字 Variety Show Kinetic Captions (Hanazi)

# Output
Follow the project's delivery settings. Default: 1080×1920, 30 fps, H.264 MP4, stereo AAC (48 kHz),
−14 LUFS integrated, true peak ≤ −1 dBTP. Derive duration from the narration, actions and viewing pauses.
Scale animation frame counts from the reference rate (30 fps) to the delivery rate.

# Suggested technical route
HTML DOM/SVG: multi-layer text-stroke 花字 components + spring pops + SVG burst/sweat/sparkle decorations over the subject illustration
(You may choose a better route if it clearly raises quality; say why.)

# Teaching sequence
从讲解中选出需要辨析的词，放在对应对象旁。字形的动作表现语义，落稳后留出阅读时间。每次强调一个词组。

# Signature features and key techniques
源自电视综艺后期的情绪化装饰字幕：多层描边圆体字带弹性入场，跟随人物情绪变色变形，配打击音效。现已下沉为 vlog、萌宠、访谈、搞笑二创的通用包装语言，剪映内置大量花字模板，B 站也有免费花字样式包流通。
视觉特征 多层描边圆体/胖体字, 高饱和撞色+白边+投影, 弹性 pop 入场, 配合音效出现, 手绘装饰符号（爆炸框/汗滴/闪光）
关键技法 字体三层结构：填充色+粗白描边+彩色外描边/投影（CSS 可用多层 text-shadow 或 SVG stroke 模拟）
入场 overshoot：scale 0→1.15→1.0（约 8 帧），或逐字弹跳错帧 2 帧
情绪匹配：吐槽用歪斜手写体、惊讶用放射线爆炸框、尴尬用汗滴符号
花字跟随关键词，弹跳可比发声晚 2~3 帧
长时间驻留花字加轻微 wiggle 保持活性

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
