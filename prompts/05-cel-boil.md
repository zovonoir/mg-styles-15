# 逐帧手绘 / 线条沸腾 Cel Animation / Frame-by-Frame & Line Boil

**参考原片**：手作 HAND MADE · 1920×1080 · 24 fps · AI 评审终评 8.07 / 10

**源码**：[demos/05-cel-boil/](../demos/05-cel-boil/)

## 怎么用

1. 复制整段提示词，附上本次的主题、受众基础、讲解目标和制作范围。有讲稿或录音时一并提供。
2. 从对应的 demos 目录选取关键动作作参考。用旁白和演示所需的停顿确定时长，示例帧数按输出帧率换算。
3. 用 [rubric.md](../rubric.md) 检查讲解与动效。对比风格时共用讲稿和旁白。

## 提示词

```text
Direct and implement a narrated explainer in the style below. Use the supplied subject, audience and scope.
Use the reference repository https://github.com/zovonoir/mg-styles-15
Study the motion in demos/05-cel-boil/ and its cues.json where available. Adapt the technique to the lesson.
Adapt the reference’s movement to the concept. Time each viewing pause independently of the animation.

# Style
逐帧手绘 / 线条沸腾 Cel Animation / Frame-by-Frame & Line Boil

# Output
Follow the project's delivery settings. Default: 1920×1080, 24 fps, H.264 MP4, stereo AAC (48 kHz),
−14 LUFS integrated, true peak ≤ −1 dBTP. Derive duration from the narration, actions and viewing pauses.
Scale animation frame counts from the reference rate (24 fps) to the delivery rate.

# Suggested technical route
HTML Canvas2D: custom variable-width brush renderer (centreline + pressure → outline polygon), boil = 3–4 jitter variants cycled every 2 frames; paper texture multiply
(You may choose a better route if it clearly raises quality; say why.)

# Teaching sequence
把手绘抖线留给轮廓，数字与引线保持稳定。关键动作前画出蓄力姿态，快速位移用一帧拖影，停住时让观众读清结果。

# Signature features and key techniques
手绘逐帧或在矢量动画上叠加逐帧质感，标志性特征是 line boil——线条每隔几帧轻微抖动，仿佛画面在'呼吸'。Giant Ant、Buck 等工作室大量使用 cel 元素（烟、水花、速度线）点缀主动画，反数字精致感的核心手段。
视觉特征 线条持续微抖(boil), 一拍二/一拍三节奏, smear拖影帧, 手绘烟火水花点缀, 纸纹底
关键技法 打帧节奏：24fps 下'一拍二'（实际12fps）为主，快动作切'一拍一'，静止镜头'一拍三'
line boil 伪造法：AE 用 Turbulent Displace（数量2~5、大小50）+ 每 2 帧随机化 evolution + Posterize Time 12fps；真 boil 则画 3~4 张微差线稿循环
smear frame：快速位移的中间帧把物体拉长 150%~300% 只保留 1 帧
cel FX 点缀层：烟/水花/闪电用纯手绘逐帧叠在矢量主体上（Buck 式 hybrid）
整体叠纸纹（multiply 10~15%）统一手作气质

# How to work
1. Build the explanation from the supplied topic, audience knowledge and learning goal. Use the demo as a motion
   reference only. Identify prerequisites and introduce each unfamiliar term or symbol where its meaning is visible.
   State assumptions that affect the conclusion. Distinguish measurements from models and illustrative motion.
2. Choose the pace for each reasoning step. Give viewers time to locate a new object before it changes. In a derivation,
   keep the previous relation visible as the next one appears. For comparisons, align scales and preserve a reference.
   Compress familiar repetitions. Slow down at exceptions and let the result register before shifting focus.
3. Use the supplied voice track or prepare natural narration in the requested language. Measure the actual phrases.
   Use one cue sheet for speech, focus, actions, state changes, sound and subtitles. Guide the eye before a change.
   Keep one main focus at a time. Update values at the event and hold the result. Keep labels local.
   Set window.DEMO.duration or --duration explicitly when using harness/render.mjs. Include the final hold and audio tail.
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
