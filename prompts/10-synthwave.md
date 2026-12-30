# 复古系（80s Synthwave / Y2K 千禧） Retro: 80s Synthwave / VHS / Y2K

**参考原片**：NEON DRIVE · Midnight「霓虹夜驰 1986」 · 1920×1080 · 30 fps · AI 评审终评 8.21 / 10

**源码**：[demos/10-synthwave/](../demos/10-synthwave/)

## 怎么用

1. 复制整段提示词，附上本次的主题、受众基础、讲解目标和制作范围。有讲稿或录音时一并提供。
2. 从对应的 demos 目录选取关键动作作参考。用旁白和演示所需的停顿确定时长，示例帧数按输出帧率换算。
3. 用 [rubric.md](../rubric.md) 检查讲解与动效。对比风格时共用讲稿和旁白。

## 提示词

```text
Direct and implement a narrated explainer in the style below. Use the supplied subject, audience and scope.
Use the reference repository https://github.com/zovonoir/mg-styles-15
Study the motion in demos/10-synthwave/ and its cues.json where available. Adapt the technique to the lesson.
Adapt the reference’s movement to the concept. Time each viewing pause independently of the animation.

# Style
复古系（80s Synthwave / Y2K 千禧） Retro: 80s Synthwave / VHS / Y2K

# Output
Follow the project's delivery settings. Default: 1920×1080, 30 fps, H.264 MP4, stereo AAC (48 kHz),
−14 LUFS integrated, true peak ≤ −1 dBTP. Derive duration from the narration, actions and viewing pauses.
Scale animation frame counts from the reference rate (30 fps) to the delivery rate.

# Suggested technical route
HTML WebGL (perspective grid, sun, mountains shader) + canvas chrome text + CSS/SVG glow; VHS pass
(You may choose a better route if it clearly raises quality; say why.)

# Teaching sequence
用透视网格建立空间，亮线牵引视线到当前对象。扫描线和色偏限于背景及转场，正文和数值保持锐利。

# Signature features and key techniques
对特定年代媒介美学的整体引用：80s synthwave 是霓虹网格+日落渐变+镀铬字；VHS 是扫描线+色偏+磁带噪声；Y2K 千禧风是液态镀铬金属、酸性绿紫、拟物系统窗口和低保真 3D。近两年 Y2K 在音乐视频与潮流品牌片中强势回潮，B站模板市场大量供应'酸性镀铬'素材。
视觉特征 霓虹辉光, 透视网格地平线, 扫描线与RGB色偏, 镀铬金属字, 酸性配色, 拟物窗口UI
关键技法 synthwave 三件套：透视网格滚动（一点透视 grid + 纵向位移循环）、日落多层渐变球、双层辉光（内层紧 4px 高亮+外层散 30px 低透明）
VHS 做旧链：RGB split（红蓝通道各偏 1~2px）→ 扫描线（2px 间隔 10% 黑条）→ 波浪扭曲抖动（每秒 1~2 次随机 glitch 抽帧）→ 4:3 圆角遮罩
Y2K 镀铬字：极高对比的多段金属渐变 + bevel 高光 + 环境映射感反光，配 lens flare
Y2K 运动语言：弹窗式 pop 出现、光标点击、窗口拖拽，界面拟物即动画叙事
帧率故意不稳：关键段落抽帧到 15fps 或倒放 2 帧制造磁带卡顿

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
