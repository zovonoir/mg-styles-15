# 扁平矢量动画 Flat / Vector 2D Motion Graphics

**参考原片**：popwise「One Dot」一个点的一镜到底 · 1920×1080 · 30 fps · AI 评审终评 7.64 / 10

**源码**：[demos/01-flat-vector/](../demos/01-flat-vector/)

## 怎么用

1. 复制整段提示词，附上本次的主题、受众基础、讲解目标和制作范围。有讲稿或录音时一并提供。
2. 从对应的 demos 目录选取关键动作作参考。用旁白和演示所需的停顿确定时长，示例帧数按输出帧率换算。
3. 用 [rubric.md](../rubric.md) 检查讲解与动效。对比风格时共用讲稿和旁白。

## 提示词

```text
Direct and implement a narrated explainer in the style below. Use the supplied subject, audience and scope.
Use the reference repository https://github.com/zovonoir/mg-styles-15
Study the motion in demos/01-flat-vector/ and its cues.json where available. Adapt the technique to the lesson.
Adapt the reference’s movement to the concept. Time each viewing pause independently of the animation.

# Style
扁平矢量动画 Flat / Vector 2D Motion Graphics

# Output
Follow the project's delivery settings. Default: 1920×1080, 30 fps, H.264 MP4, stereo AAC (48 kHz),
−14 LUFS integrated, true peak ≤ −1 dBTP. Derive duration from the narration, actions and viewing pauses.
Scale animation frame counts from the reference rate (30 fps) to the delivery rate.

# Suggested technical route
HTML + SVG with time-based spring functions. Use selective blur on fast motion while keeping labels sharp.
(You may choose a better route if it clearly raises quality; say why.)

# Teaching sequence
用整块纯色、几何剪影和负空间搭出一个可追踪的场景。选一枚贯穿镜头的主形，沿弧线移动，
让它的落点触发局部反馈，接着把视线送往下一个位置。用主形贴近镜头的色块擦除完成必要的换景。
可参考群青 #2B2BFF、珊瑚 #FF5A4E、葵黄 #FFC62B、薄荷 #2EE6A8、米白 #FFF6E9、墨色 #151433。
参考 demos/01-flat-vector/index.html 的 spring、springV、pop 和 HOPS。把预备、起跳、落地分开定时；
用速度驱动挤压，回弹尾段归零。数字与刻度独立绘制，保持清晰稳定。

用稳定的颜色和轮廓标识同一对象。讲解多个部件之间的关系时，先呈现整体位置，再依次突出参与变化的部件。
当位置、速度或大小本身代表数据时，让标记和轮廓承担弹性反馈，准确绘制数据轨迹与比例。

# Signature features and key techniques
MG 动画最主流的基本盘风格，源自 Google Material/企业解释视频（explainer）传统。纯色几何化的人物与场景、无描边或极简描边、大色块撞色，一切元素都是矢量形状。常见于 SaaS 产品宣传、科普解说、企业年报视频。
视觉特征 纯色大色块, 几何化角色, 无渐变或极少渐变, 干净留白, 高饱和品牌色板, 元素弹性入退场
关键技法 AE Shape Layer + 父子级 null 控制层级，人物四肢用锚点旋转做 rig
弹性缓动是灵魂：overshoot 用 cubic-bezier(0.34,1.56,0.64,1) 或 AE 里 70~85% influence 的贝塞尔手柄；入场'预备-冲出-回弹'三段式
元素错峰入场（stagger 2~4 帧），同一时刻只让一个主体动
30fps 居多；位移动画带 10% 左右 squash&stretch 增加弹性
转场常用色块擦除（shape wipe）或元素飞出带动整场切换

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
