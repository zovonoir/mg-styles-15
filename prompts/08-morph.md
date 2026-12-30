# 形变动画 Morphing / Shape Morph

**参考原片**：一形万象 One Shape, Every Story · 1920×1080 · 30 fps · AI 评审终评 7.64 / 10

**源码**：[demos/08-morph/](../demos/08-morph/)

## 怎么用

1. 复制整段提示词，附上本次的主题、受众基础、讲解目标和制作范围。有讲稿或录音时一并提供。
2. 从对应的 demos 目录选取关键动作作参考。用旁白和演示所需的停顿确定时长，示例帧数按输出帧率换算。
3. 用 [rubric.md](../rubric.md) 检查讲解与动效。对比风格时共用讲稿和旁白。

## 提示词

```text
Direct and implement a narrated explainer in the style below. Use the supplied subject, audience and scope.
Use the reference repository https://github.com/zovonoir/mg-styles-15
Study the motion in demos/08-morph/ and its cues.json where available. Adapt the technique to the lesson.
Adapt the reference’s movement to the concept. Time each viewing pause independently of the animation.

# Style
形变动画 Morphing / Shape Morph

# Output
Follow the project's delivery settings. Default: 1920×1080, 30 fps, H.264 MP4, stereo AAC (48 kHz),
−14 LUFS integrated, true peak ≤ −1 dBTP. Derive duration from the narration, actions and viewing pauses.
Scale animation frame counts from the reference rate (30 fps) to the delivery rate.

# Suggested technical route
HTML + SVG with aligned contour interpolation and colour-field wipes. Use the reference geometry helpers where appropriate.
(You may choose a better route if it clearly raises quality; say why.)

# Teaching sequence
用一个可辨认的轮廓串联同一对象的不同表示。记录每次形变前后的含义，保留颜色、锚点或一段公共边。
参考 demos/08-morph/index.html 的 resamplePoly、orient、bestShift、alignTo 和 MP。
沿弧长重采样、统一绕向、循环移位对齐起点。复杂轮廓分别与过渡圆对齐，按段设计控制点、旋转和挤压。
检查每段形变四分之一、中点和四分之三处的轮廓、孔洞与边缘，修掉扭结、瞬移和重影。

在不同表示之间切换时，先让观众看清对应部分，再让轮廓连续变化。必要时保留淡色的原轮廓供比较。
若形变仅用于切换视图，用标注区分示意过渡和真实过程。数值、单位及参照线独立绘制。

# Signature features and key techniques
一个图形丝滑连续地变成另一个图形：手机变成地图钉、咖啡杯变成落日。是图形叙事（visual storytelling）的核心语法，苹果发布会动效和高端 explainer 里最见功力的部分。
视觉特征 轮廓连续过渡无跳变, 中介形状桥接, 形变伴随位移旋转, 变形瞬间的挤压拉伸
关键技法 路径对齐是前提：两形状顶点数一致、首顶点方位对应（AE 里重设 first vertex），否则会打结
复杂 A→B 不直接变：先收敛为中介简形（圆/胶囊）再展开，'A→圆→B'两段各 8~12 帧
形变全程叠加 10~15% squash & stretch 与轻微旋转，掩盖插值的机械感
速度曲线中段最快 cubic-bezier(0.7,0,0.3,1)：起止各留 3 帧缓冲
Web 端用 flubber/polymorph 库做最优顶点匹配插值，效果远好于朴素 SMIL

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
