# 3D 渲染系（C4D/Blender 质感） 3D Render / CGI Motion Design

**参考原片**：soft.「Soft Landing 柔软着陆」 · 1920×1080 · 24 fps · AI 评审终评 7.71 / 10

**源码**：[demos/04-3d-render/](../demos/04-3d-render/)

## 怎么用

1. 复制整段提示词，附上本次的主题、受众基础、讲解目标和制作范围。有讲稿或录音时一并提供。
2. 从对应的 demos 目录选取关键动作作参考。用旁白和演示所需的停顿确定时长，示例帧数按输出帧率换算。
3. 用 [rubric.md](../rubric.md) 检查讲解与动效。对比风格时共用讲稿和旁白。

## 提示词

```text
Direct and implement a narrated explainer in the style below. Use the supplied subject, audience and scope.
Use the reference repository https://github.com/zovonoir/mg-styles-15
Study the motion in demos/04-3d-render/ and its cues.json where available. Adapt the technique to the lesson.
Adapt the reference’s movement to the concept. Time each viewing pause independently of the animation.

# Style
3D 渲染系（C4D/Blender 质感） 3D Render / CGI Motion Design

# Output
Follow the project's delivery settings. Default: 1920×1080, 24 fps, H.264 MP4, stereo AAC (48 kHz),
−14 LUFS integrated, true peak ≤ −1 dBTP. Derive duration from the narration, actions and viewing pauses.
Scale animation frame counts from the reference rate (24 fps) to the delivery rate.

# Suggested technical route
Blender 5.1.2 CLI (bpy script → Cycles with OIDN denoise, or EEVEE if it holds quality) → PNG sequence → ffmpeg; optional HTML overlay pass for typography
(You may choose a better route if it clearly raises quality; say why.)

# Teaching sequence
用材质和接触阴影区分部件。固定观察方向，先呈现整体，再拆开遮挡关键结构的部件。焦点落在发生作用的接触面，保持标注清晰。

# Signature features and key techniques
Cinema 4D + Redshift/Octane 或 Blender 渲染的实体质感动画：软胶、玻璃、金属、布料，配合克隆阵列和物理模拟。是高端产品片（手机、饮料、球鞋）和品牌 ident 的主流，Maxon 官方 Demo Reel 就是该风格的年度风向标。
视觉特征 PBR真实材质, 浅景深, 柔和棚拍布光, 克隆器阵列, 软体碰撞, 糖果色软胶质感
关键技法 MoGraph 核心：Cloner 克隆器 + Random/Plain Effector 做群体波浪式动画
质感三件套：SSS 次表面散射（软胶感）+ AO + HDRI 三点布光
运动多用长尾 ease：位移曲线前 20% 完成 80% 路程，收尾极慢，配 motion blur
24/25fps 电影帧率 + 浅景深（f/1.8 感）区别于 2D 系的 30fps 利落感
常见结构：产品为轴心，粒子/流体/布料围绕它做物理模拟编排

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
