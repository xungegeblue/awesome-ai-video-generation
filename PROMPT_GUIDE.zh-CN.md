<div align="center">

# 提示词手册 — 运镜、光影与控制

**2026 年视频模型的实操打法：它们听得懂的词汇、经得起重试的模板，以及出问题时的修法。**

[English](PROMPT_GUIDE.md) · [简体中文](PROMPT_GUIDE.zh-CN.md)

</div>

---

## 0. 先建立一个心智模型

视频模型不会把你的提示词当 brief 读，它把提示词当成**压缩成一段话的分镜表**：谁在画面里、怎么动、摄影机在哪、光怎么打、该有什么声音。你多写一句，就多一个约束；你少写一句，模型就替你做一个决定——通常是平庸的决定。

三个推论：

- **具体胜过诗意。**「忧郁」是情绪，「低调侧光、85mm、缓慢推近」才是镜头。
- **一次生成只拍一个镜头。** 如果你描述了四个镜头，就会得到挤在八秒里的四个半成品。只有在明确支持多镜头的模型上（Kling 4.0、Seedance 2.5、Wan 3.0、LTX-2.5）才用多镜头语法。
- **最后 20% 靠负向提示词。** 大多数「坏结果」是模型自作主张加的东西：字幕、logo、第二个人、一个你没要的运镜。

---

## 1. 六槽公式

本手册里所有稳定出片的提示词，都按同一顺序填六个槽。

```
[主体 + 服装/道具] + [动作，一个节拍] + [场景 + 时间] +
[镜头：景别 + 机位 + 运动 + 焦段] + [光 + 色彩] + [风格 + 声音]
```

| 槽位 | 写什么 | 差 | 好 |
|---|---|---|---|
| 主体 | 年龄、体型、服装、一个识别细节 | 「一个女人」 | 「三十出头的女人，短款牛仔外套，银色圈形耳环」 |
| 动作 | 一个有开始和结束的物理动作 | 「她看起来很轻松」 | 「她端起杯子，喝一口，放下」 |
| 场景 | 地点、台面、背景纵深、时间 | 「一家咖啡馆」 | 「咖啡馆靠窗的窄座位，玻璃上有雨，窗外街景虚化」 |
| 镜头 | 景别 + 机位高度 + 运动 + 焦段 | 「电影感镜头」 | 「中近景，平视，15 cm 缓慢推近，50mm」 |
| 光 | 光源、方向、质感、色温 | 「好看的灯光」 | 「左前方柔和窗光作主光，3200K 暖调，街灯打一点冷轮廓」 |
| 风格/声音 | 胶片、调色、声音 | 「很美」 | 「Kodak Portra 色调，细颗粒；室内底噪、杯子碰碟、远处车流，无音乐」 |

**拼起来：**

> A woman in her early 30s, cropped denim jacket, sits at a narrow café window seat with rain on the glass. She lifts a white cup, sips, and sets it down without looking away from the street. Medium close-up, eye level, slow 15 cm push-in, 50mm. Soft window key from camera left, warm 3200K, faint cool rim from the street. Kodak Portra palette, fine grain. Audio: room tone, ceramic on saucer, distant traffic, no music.

78 个词。在这个仓库里所有模型上，它都会打赢一段 300 词的散文诗。

---

## 2. 运镜词汇

模型是在电影人的镜头描述上训练的。用行话。

### 景别

| 术语 | 取景 | 用来做 |
|---|---|---|
| 大远景 / 建立镜头 | 人在画面里很小，环境为主 | 交代地点、规模、开场 |
| 全景 | 全身，留头顶空间 | 服装、走位、舞蹈 |
| 中全景（牛仔镜头） | 大腿以上 | 带手部动作的戏 |
| 中景 | 腰以上 | 对话、手持产品 |
| 中近景 | 胸以上 | 情绪 + 环境 |
| 特写 | 脸占满画面 | 反应、对白 |
| 大特写 / 微距 | 眼睛、嘴唇、材质 | 张力、产品细节 |
| 插入镜头 | 只有物件 | 标签、按钮、倾倒 |

### 机位与角度

`平视 eye level` · `低角度（显强）` · `高角度（显弱）` · `正俯拍 top-down` · `贴地仰拍 worm's-eye` · `荷兰角 / 倾斜 Dutch angle` · `过肩 over-the-shoulder` · `主观 POV` · `正侧 profile` · `背后跟拍 behind-the-back`

### 运动

| 运动 | 提示词写法 | 效果 |
|---|---|---|
| 推 | `slow dolly-in, 20 cm over 4 seconds` | 聚焦、压迫 |
| 拉 | `dolly-out to reveal the room` | 交代、收尾 |
| 摇 | `pan left to follow her hand` | 揭示、连接 |
| 甩 | `fast whip pan right, motion blur` | 节奏、转场 |
| 俯仰 | `tilt up from shoes to face` | 地位、揭示 |
| 横移 | `truck right, parallel to the counter` | 空间关系 |
| 升降 | `crane up and back` | 规模、结尾 |
| 环绕 | `30-degree arc around the subject, subject centred` | 产品、主角 |
| 360 环绕 | `full 360 orbit, constant radius` | 展示（需要参考图） |
| 手持跟随 | `handheld, slight breathing, follows behind` | 纪实、UGC |
| 斯坦尼康 | `smooth Steadicam walk-through` | 看房、走廊 |
| 胸口固定 | `camera locked to the chest, background swings` | 主观、慌乱 |
| FPV 穿越 | `FPV drone dives through the window` | 奇观 |
| 急推 | `crash zoom into the label` | 喜剧、冲击 |
| 变焦转移 | `rack focus from cup to her eyes` | 引导注意力 |
| 固定机位 | `static camera, no movement` | 可控、口型 |

**跨模型都成立的规则：**

- **量化运动**：多远、多快、几秒。「缓慢推近」是废话，「4 秒推 15 cm」才是镜头。
- **说明主体在画框里的关系**：「主体保持在画面左侧」「居中、对称」。
- **不要运动就明写** `static camera, locked-off tripod`，否则模型会自己加一个。
- **最多叠两个运动**。八秒里三个运动会看起来像故障。

### 镜头与画幅

`14mm 超广` · `24mm` · `35mm 纪实` · `50mm 自然` · `85mm 人像，背景压缩` · `135mm 长焦` · `anamorphic 2.39:1，椭圆光斑 + 横向拉丝` · `移轴微缩 tilt-shift` · `探针微距` · `split diopter` · `深景深` · `浅景深 f/1.8`

帧率语言：`slow motion 120 fps`、`real-time`、`timelapse`、`speed ramp from 24 to 120 fps`。

---

## 3. 光与色彩

光是「一眼看出 AI 生成」和「像拍出来的」之间最大的差别。

| 类别 | 可用短语 |
|---|---|
| **时间** | 黄金时刻、蓝调时刻、阴天正午、正午硬光、黄昏（实用光源已亮）、黎明薄雾 |
| **方向** | 左/右前方主光、逆光、90° 侧光、顶光、底光、背后轮廓光 |
| **质感** | 柔和窗光、硬单光源投影、反弹补光、书页光、裸灯泡 |
| **风格** | 伦勃朗光（脸颊三角光）、明暗对照、低调 80% 阴影、高调美妆光、分割光 |
| **色彩** | 3200K 钨丝暖、5600K 日光冷、混合色温（室内暖 / 窗外冷）、钠灯橙、霓虹青+品红、荧光绿 |
| **氛围** | 可见薄雾、光束里的浮尘、体积光、烟、蒸汽、玻璃上的雨、镜头光晕、横向光斑 |
| **调色** | Kodak Portra 400、Kodachrome、漂白跳过、青橙（少用）、北欧低饱和、高对比黑白 |

两个习惯：

1. **说光源，不说氛围。**「桌上方一个裸灯泡」能得到稳定的阴影；「氛围感灯光」只会得到一团糊。
2. **只选一套色板并守住。** 一条提示词里两套配色，等于模型两套都不选。

---

## 4. 声音提示

2026 年原生音频已是标配，但它的写法和画面不同：它要的是**清单**，不是形容词。

```
Audio: diegetic only — room tone, footsteps on concrete, a chair dragging,
muffled voices through a wall. No music. No subtitles.
```

| 想要 | 写法 |
|---|---|
| 对白 | `She says, in a low, tired voice: "You're late."` —— 引号、说话人、语气 |
| 口型 | `Close-up, static camera, speaking directly to lens, natural mouth movement`（固定机位对口型最友好） |
| 环境声 | `quiet apartment room tone, fridge hum, distant traffic` |
| 音效 | `ceramic clink, steam hiss, single door click` |
| 音乐 | `sparse piano, slow tempo, low in the mix`，或者 `no music` |
| 静音 | `no audio, silent clip`，后期再加声音 |

**注意。** 音色一致性仍是最弱的一环：同一角色跨镜头不会听起来像同一个人，除非另做声音克隆。视频模型内置的音乐能用在草稿上，但涉及品牌就得单独配乐。

---

## 5. 负向提示词

有些模型有独立负向字段，有些只认提示词里的否定句。无论哪种，都要短而具体——6–10 项，不要 30 项。

```
no text, no subtitles, no captions, no watermark, no logo,
no extra fingers, no duplicate limbs, no deformed hands,
no jump cuts, no camera shake, no speed ramping
```

只加你**真的见过**的问题。负向清单太长会把运动和细节一起压平。

---

## 6. 各模型的脾气

### Gemini Omni 1.2 Flash / Veo 3.1

Google 系吃**结构清晰的书面语**，最怕含糊。用段落、单镜头、明确写声音。

```
A medium close-up of a ceramicist's hands shaping a bowl on a wheel, clay
slurry running between her fingers. Static camera, 85mm, shallow depth of
field. Soft north-facing window light from camera right, cool 5600K, dust
in the air. Documentary style, fine grain.
Audio: wheel hum, wet clay, quiet breathing. No music, no voiceover.
No text overlays.
```

- 时长和画幅放在界面里，不要塞进提示词。
- 有对白就加引号并描述语气；机位保持固定。
- 首帧和尾帧都有的话一定用上——它能消掉一整类漂移问题。

### Kling 4.0

能吃**很长、很结构化的提示词**（约 8k token），也支持明确的多镜头分块。给镜头编号。

```
Shot 1 (0-8s): Wide, a rain-soaked Tokyo alley at night, neon reflections on
wet asphalt. Slow dolly-in, 35mm, anamorphic flare.
Shot 2 (8-18s): Medium, a courier in a yellow poncho runs past camera left to
right, handheld follow, motion blur.
Shot 3 (18-30s): Close-up, she stops under an awning, looks up, exhales.
Static camera, 85mm, neon rim light on her cheek.
Consistent character: same yellow poncho, same red courier bag in all shots.
Audio: rain, distant train, no music.
```

- 用 **Omni Reference** 锁角色和场景：上传 3–5 个干净角度，提示词里写「参考图 1 里的女人」。
- 关键帧之间要描述**变化**，不是描述每一帧长什么样。
- 30 秒镜头尾段会漂：把情绪落点安排在 20–30 秒。

### Seedance 2.5

参考图驱动。提示词应该**给参考图分配角色**，而不是重复描述它们。

```
Use image 1 as the model's face and hair, image 2 as the jacket, image 3 as
the studio backdrop. The model walks three steps toward camera, turns her
head to camera left, and smiles. Medium shot, eye level, slow push-in, 50mm.
Soft beauty-dish key from camera left, gentle fill, clean white background.
Audio: quiet studio room tone, heel clicks on concrete.
```

- 最多 30 张图 + 视频/音频参考，但 **3–6 张精选**胜过 30 张杂图。
- 改片：`Change only the jacket colour to olive. Keep face, hair, lighting, camera move and background unchanged.`
- 续写：`Continue from the last frame, same camera direction, same speed.`

### Wan 3.0

支持**文档和幻灯片**作为输入，多语种对白表现好。

```
Using the attached deck as the visual source, animate a 20-second product
explainer: slide 2 pans in as a floating card, then transitions to slide 3
with a wipe. Camera: slow parallax, 35mm. Lighting: clean studio, soft top
light, subtle blue gradient background. Voiceover in Mandarin, warm female
voice, measured pace. Audio: light electronic bed, low.
```

- 多模态参考最多 10 图 / 5 视频 / 5 音频，要说明哪个是哪个。
- 原生 30fps；有抖动就加 `30fps, smooth motion`。

### Runway Gen-4.5

分工：**运镜交给界面，内容交给提示词**。界面设了固定机位，提示词又写「镜头推近」，两者会打架。

```
Content: a glass of iced espresso on a marble counter, condensation beading,
a hand enters frame and lifts it.
Look: soft morning light from a window at camera right, warm highlights,
shallow depth of field, 50mm.
Do not add: text, logos, extra hands.
```

- 只有一个区域要动，用动态笔刷（Motion Brush），别用文字描述运动。
- Gen-4.5 无声，声音设计写进剪辑方案。
- 用 Gen-4 Turbo 迭代、Gen-4.5 收尾，同提示词便宜约 60%。

### LTX-2.5（本地）

一次出音频 + 多镜头，但短提示词比长提示词好用。

```
Multi-shot: a cyclist rounds a corner (wide), then a close-up of the chain
and pedals, then a low angle as she stands on the pedals. Early morning,
low sun, long shadows. Audio: chain whir, wind, birds.
```

### MAGI-2

为长脚本设计（提示词最长约 2 万字符），支持明确时间点、20 份参考素材、在时间线上指定切镜。写法是“30 秒一镜到底的分镜表”，不是情绪散文。

```
30s single take, 1080p, 25fps.
0-6s: wide, a workshop at dawn, dust in a low sunbeam, slow push-in, 35mm.
6-14s: medium, a woman in a canvas apron lifts a ceramic bowl, turns it to
the window, static camera, 50mm.
14-22s: macro, glaze running over the rim, raking side light, 100mm.
22-30s: close-up, she sets the bowl down and exhales, 85mm, backlit rim.
References: image 1 = her face, image 2 = the apron, images 3-4 = the
workshop. Keep wardrobe and light direction constant across all four shots.
Audio: kiln hum, footsteps on concrete, breath. Dialogue: none. No music.
```

- **每个切点都给时间码。**「14 秒切」有效，「然后切一下」无效。
- 最多 10 图 + 5 视频 + 5 音频，每份素材只分配一个作用。
- 音频同一次生成，后期要自己配乐就写 `no music`。

---

## 7. 二十个可直接用的模板

把 `{花括号}` 换成你的内容，结构别动。

> 模板故意保留英文：主流模型的训练语料以英文镜头描述为主，英文提示词在跨模型时最稳。Kling / Wan / 混元对中文也理解得很好，见本节末尾的中文示例。

### 产品与电商

**1 · 主视觉产品，慢环绕**
```
A {product} on a {surface}, centred. Camera: 30-degree arc orbit, constant
radius, macro 100mm, shallow depth of field. Light: large softbox from camera
left, thin rim light from behind, subtle gradient {colour} backdrop. {Material}
texture visible, no dust. Static product, no hands. Audio: none.
```

**2 · 360 旋转展示**
```
Full 360-degree orbit around a {product} on a turntable, constant speed,
constant radius, seamless loop, {colour} seamless background, even studio
lighting, soft shadow beneath. Product label sharp and readable. No camera
shake, no cuts.
```

**3 · 材质微距**
```
Extreme close-up of {cream/liquid/fabric} as it {spreads/pools/folds}.
Probe lens, 120 fps slow motion, raking side light to reveal texture,
{fragrance/serum} droplets catching highlights. Neutral palette. Audio: soft
viscous sound, no music.
```

**4 · 食物倾倒**
```
Close-up, 120 fps: {sauce} pours over {dish}, steam rising, droplets on the
rim. Hard side light from camera right, deep shadows, dark wood surface.
85mm, shallow focus on the pour. Audio: sizzle, pour, no voice.
```

**5 · 服装上身行走**
```
A {model description} wearing {garment} walks three steps toward camera and
turns slightly to camera left. Medium full shot, eye level, gentle handheld
follow, 50mm. Soft overcast daylight, neutral background, fabric movement
visible. Consistent face and outfit throughout. Audio: room tone, footsteps.
```

**6 · POV 开箱**
```
POV, top-down: hands open a {box}, lift out {product}, turn it to camera.
Static overhead camera, 35mm, soft window light from the left, clean {colour}
desk. Natural hand motion, realistic fingers. Audio: cardboard, tissue paper,
quiet room tone.
```

### 人物与表演

**7 · UGC 自拍口播**
```
Selfie video, arm's length, slightly unsteady handheld. A {age} {gender} in a
{setting} talks directly to camera, natural expression, small head movements.
Front-facing phone camera look, 24mm, mild lens distortion, indoor mixed
lighting. They say: "{line}" Audio: room tone, slight echo. No music.
```

**8 · 采访近景**
```
Medium close-up, eye level, static camera, 85mm, shallow depth of field. A
{person} speaks calmly to someone off camera left, occasional blink, subtle
head tilt. Soft key from camera left, cool fill, warm practical lamp in the
blurred background. Audio: quiet room, faint hum.
```

**9 · 情绪反应**
```
Extreme close-up of {person}'s face, static camera, 135mm. They hold still,
eyes glisten, then a single tear moves. Low-key side light, deep shadow on
the far cheek, cool 4300K. No dialogue. Audio: breath, silence.
```

**10 · 舞蹈 / 肢体**
```
Full shot, locked-off wide, 35mm: a dancer performs {move} in a {space}.
Continuous single take, no cuts, fabric and hair follow the motion. Hard
top light, long shadow on the floor, {colour} backdrop. Audio: footsteps,
breath, no music.
```

### 场景与空间

**11 · 无人机建立镜头**
```
FPV drone shot: rises from a {foreground} and pulls back to reveal {landscape}
at {time of day}. Smooth accelerating arc, 16mm wide, deep focus. {Weather},
{haze/clouds}, natural colour grade. Audio: wind, distant {sound}.
```

**12 · 看房动线**
```
Steadicam walk-through: enters a {room} through a {door}, pans right across
{key feature}, continues to a window with {view}. Eye level, 24mm, smooth
constant speed, no cuts. Daylight balanced, warm interior practicals on.
Audio: footsteps, room ambience.
```

**13 · 雨夜街头，电影感**
```
Wide, low angle: a {street} at night in heavy rain, neon signs reflecting on
wet asphalt, steam from a vent. Slow dolly-in, 35mm anamorphic, oval bokeh,
horizontal flares. Cyan and magenta practicals, deep shadows. Audio: rain,
tyres, distant chatter.
```

**14 · 黄金时刻人像**
```
Medium close-up, backlit by a low sun, 85mm, f/1.8. {Subject} turns their head
toward camera, hair rimmed with light, lens flare across the top of frame.
Warm 3000K, soft bounce fill from the front. Shallow focus, creamy background.
Audio: birds, light wind.
```

### 风格与类型片

**15 · 动漫变身**
```
Medium shot: {character} stands in {setting} as {effect} sweeps over them —
hair lifts, clothes shift, eyes glow. Camera holds static, then a 10-degree
arc. Cel-shaded 2D animation, bold line art, {palette} palette, speed lines
on impact. Audio: whoosh, energy hum.
```

**16 · 恐怖走廊**
```
Wide, symmetric one-point perspective down a {corridor}. A single flickering
fluorescent tube at the far end. Camera: very slow push-in, 24mm, static
otherwise. Cold green-grey grade, heavy shadow, visible haze. Something moves
at the edge of frame — never fully revealed. Audio: hum, drip, distant scrape.
```

**17 · 运动慢动作**
```
Low angle, 240 fps: {athlete} {action}, sweat and dust suspended, muscles
tense. Long lens 200mm, compressed background, hard side light, rim
separation. Shallow depth of field. Audio: impact, breath, crowd far away.
```

**18 · 宠物肖像**
```
Close-up, eye level, static camera, 50mm: a {breed} {animal} tilts its head,
ears twitch, blinks slowly. Soft window light from camera left, warm interior
tones, blurred {background}. Natural fur detail, no anthropomorphism.
Audio: quiet room, collar tag.
```

### 多镜头与转场

**19 · 30 秒三镜头广告**
```
Shot 1 (0-10s): Wide, {product} on a {surface} in {environment}, slow push-in,
35mm, {light}.
Shot 2 (10-20s): Macro, {detail action}, 100mm, raking light, 120 fps.
Shot 3 (20-30s): Medium, {person} uses the product and reacts, static camera,
50mm, {light}. Same palette and lens character in all shots.
Audio: {ambience}, {sfx}, no music.
```

**20 · 匹配剪辑转场**
```
Shot 1: close-up of a {round object} filling frame, centred. Camera pushes in
until the frame is filled.
Shot 2: the same framing continues as a {different round object} — a match cut
on shape and position. Same lens, same lighting direction, same colour
temperature.
```

### 中文提示词示例（Kling / Wan / 混元）

```
中近景，平视，固定机位，85mm。一位三十出头的女性坐在咖啡馆靠窗位置，
穿短款牛仔外套，银色圈形耳环。她端起白瓷杯喝一口，放下，视线始终看向窗外。
左前方柔和窗光作主光，3200K 暖调，窗外街灯在脸颊边缘打出一线冷轮廓光。
浅景深，背景虚化，Kodak Portra 色调，细颗粒。
声音：室内底噪、瓷杯碰碟、远处车流，无音乐，无字幕。
```

> 中文写提示词时，**把镜头术语和光位写全**，模型对「电影感」这种词几乎没有反应，对「85mm、平视、固定机位、左前方窗光」反应很准。

---

## 8. 迭代阶梯

别把还没验证的想法直接丢进 30 秒生成。

| 步骤 | 成本 | 验证什么 |
|---|---|---|
| 1. 静帧 | 1 张图 | 构图、服装、色板 |
| 2. 5 秒 480–720p 草稿 | 最低档 | 运动方向、运镜是否被听懂 |
| 3. 目标分辨率 5 秒，2 个种子 | 中档 | 物理、身份、手部 |
| 4. 全时长 | 高档 | 节奏、结尾、音频 |
| 5. 续写 / 改片 | 按镜头 | 只修坏掉的那一拍，不要整体重roll |

**把有效的锁住。** 种子、参考图集、提示词原文都记在一个地方。AI 视频最大的浪费，是把已经解决的镜头又重roll 一遍，因为提示词没存。

不想在迭代时同时管五个厂商的 key，第 7 节的模板可以直接粘进浏览器工作台（例如 [SentenceVideo](https://sentencevideo.com)）——同一套提示词语法，一个积分余额，不用装环境。

---

## 9. 失败模式与修法

| 症状 | 原因 | 修法 |
|---|---|---|
| 跨镜头脸变了 | 没锁参考 | 用 3–5 个干净角度做参考，并在提示词里点名 |
| 多手指 / 手糊成一团 | 手在画面里占比太小 | 让手出画，或只拍一只手的微距 |
| 文字乱码 | 扩散模型不会拼字 | 文字后期加，永远别指望模型写字 |
| 运动太快 / 糊成一团 | 一个节拍里塞了太多动作 | 一条只做一件事，加 `slow, deliberate` |
| 镜头不听指令 | 运镜和主体动作冲突 | 去掉运镜，或把运镜放句首并量化 |
| 边缘抖动 / 扭曲 | 时长太长 + 背景太复杂 | 缩短片段、简化背景、固定机位 |
| 画面过度平滑 | 只写了「电影感」 | 加胶片型号、颗粒、焦段、具体光源 |
| 声音和动作对不上 | 没列音效 | 明确列出声源；对白用固定机位 |
| 25–30 秒时身份漂移 | 自回归衰减 | 把关键情绪放在 20 秒前，或切第二个镜头 |
| 出来是混剪不是镜头 | 提示词描述了多个镜头 | 加 `single continuous shot, no cuts`，或改用多镜头语法 |

---

## 10. 生成前检查表

花积分之前：

- [ ] 一个主体、一个动作、一个镜头。
- [ ] 景别、机位、运动、焦段都写了。
- [ ] 运动被量化（距离 + 时长）。
- [ ] 写清一个光源，含方向和色温。
- [ ] 时长与画幅匹配发布平台。
- [ ] 声音要么列成清单，要么明确 `no audio`。
- [ ] 负向清单里只有你真的见过的问题。
- [ ] 参考图按**角色**挑好（脸 / 服装 / 场景 / 风格）。
- [ ] 提示词存到了下次找得到的地方。

---

*模板刻意做成模型无关。如果某条在特定模型上特别好用，欢迎 PR 加一行说明——规则见 [CONTRIBUTING.zh-CN.md](CONTRIBUTING.zh-CN.md)。*
