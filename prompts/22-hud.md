# 赛博朋克 HUD / FUI Cyberpunk HUD / FUI (Fictional UI)

**参考原片**：隼眼-9 · 目标锁定 KESTREL-9 TARGET ACQUIRED · 1920×1080 · 30 fps · AI 评审终评 7.93 / 10

**源码**：[demos/22-hud/](../demos/22-hud/)

## 怎么用

1. 复制整段提示词，附上本次要讲的问题、受众和制作范围。有讲稿或录音时一并提供。
2. 从对应的 demos 目录选取关键动作作参考。用旁白和演示所需的停顿确定时长，示例帧数按输出帧率换算。
3. 用 [rubric.md](../rubric.md) 检查讲解与动效。对比两种风格时共用讲稿、音轨和数据。

## 提示词

```text
Direct and implement a narrated explainer in the style below. Use the supplied subject, audience and scope.
Use the reference repository https://github.com/zovonoir/mg-styles-15
Study the motion in demos/22-hud/ and its cues.json where available. Adapt the technique to the lesson.
Preserve the reference’s local action timing. Add viewing pauses between actions while keeping each movement crisp.

# Style
赛博朋克 HUD / FUI Cyberpunk HUD / FUI (Fictional UI)

# Output
Follow the project's delivery settings. Default: 1920×1080, 30 fps, H.264 MP4, stereo AAC (48 kHz),
−14 LUFS integrated, true peak ≤ −1 dBTP. Derive duration from the narration, actions and viewing pauses.
Scale animation frame counts from the reference rate (30 fps) to the delivery rate.

# Suggested technical route
HTML: SVG/Canvas FUI layers + Three.js wireframe hologram; event-driven data; glow/scanline post pass
(You may choose a better route if it clearly raises quality; say why.)

# Teaching sequence
把锁定框移至当前讲解对象，再展开相关读数。其他仪表减亮，扫描纹理避开文字。所有教学数据从实际事件计算。

# Signature features and key techniques
模拟科幻电影/游戏界面的抬头显示包装：青橙霓虹线框、目标锁定框、雷达扫描、数据流小字。在科技数码测评、游戏剪辑（赛博朋克2077、EVA 二创）、军事航天科普和 AI 产品演示中作为『科技感』的默认皮肤，B 站 AE HUD 案例教程播放量达 20 万。
视觉特征 青色/橙色霓虹线框, 目标锁定框与十字准星, 雷达/环形扫描 loop, 等宽小字数据流与打字机文字, 六边形网格与辉光
关键技法 线框生长：SVG stroke-dasharray/dashoffset 描边动画，元素按层级错帧展开
环形雷达：conic-gradient 扫描扇区旋转 loop + 目标点闪烁
数字随事件更新，变化位置可短暂提亮；文字打字机 + 光标闪烁
锁定框：四角括号从大到小收缩吸附目标（scale 1.4→1.0 + 快出缓入）
全局外发光（glow）+ 轻微色差 + 扫描线叠加统一质感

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
