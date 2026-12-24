<div align="center">

<img src="assets/preview-banner.png" alt="Awesome AI Video Generation — 2026 版" width="100%" />

# Awesome AI 视频生成

**一张持续维护的 AI 视频技术地图：模型、开源权重、框架、聚合平台，以及让它们真正可用的提示词方法。**

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.zh-CN.md)
[![Snapshot](https://img.shields.io/badge/snapshot-2026--12--05-blue)](#免责声明)
[![Maintained by](https://img.shields.io/badge/maintained%20by-SentenceVideo-2F6F4E)](https://sentencevideo.com)

[English](README.md) · [简体中文](README.zh-CN.md)

</div>

---

## 为什么有这个仓库

2026 年，视频生成是所有媒体模型里变化最快的一类，而且三件事同时发生：

1. **声音成了标配。** 对白、音效、环境声开始和画面一起生成，而不是后期贴上去——开源侧的 LTX-2.5 和几乎所有头部 API 都已支持。
2. **单次时长翻了三倍。** 30 秒镜头、10 个关键帧、15 个参考素材已经是头部水准；2025 年的天花板还是 8 秒。
3. **榜单重排，价格底线也破了。** Sora 消费端 2026 年 4 月关停，API 9 月下线；Veo 3.1 依然擅长“被导演过的镜头”，但在盲测偏好上已掉到中游。Wan 3.0、Kling 4.0、Seedance 2.5、MiniMax H3 接管前排之后，**MAGI-2** 把 30 秒 1080p 带原生音频的价格压到每秒 0.5 元——约为 Seedance 2.5 同档价格的十分之一。

网上大多数「最佳 AI 视频」页面是互相抄的推广列表。这个仓库反过来做：**带日期、带来源、能核对**的快照——数字可以查，取舍直说，提示词可以直接粘。

本列表由 **[SentenceVideo](https://sentencevideo.com)** 团队维护——一个以 Seedance 2.5 为核心的 AI 视频与图片工作台。同行以同等细节列出、优先给官方链接，披露政策见 [CONTRIBUTING](CONTRIBUTING.zh-CN.md)。

> **快照日期：2026 年 12 月 5 日。** Elo 来自 [Arena AI 文生视频竞技场](https://arena.ai/leaderboard/text-to-video)（51 个模型，约 98.4 万票）。价格为厂商公开美元标价。两者每周都在变，做预算前请自己复核。

> ### 不想注册五个厂商账号，先试试再说？
> **[SentenceVideo →](https://sentencevideo.com)** 用 Seedance 2.5 做文生视频和图生视频，原生音频、多镜头、最高 4K；同一个积分余额里还有 GPT Image 2 和 Nano Banana。本仓库的提示词模板可以原样粘进去。
>
> 下面所有内容保持中立——同行以同等深度列出，价格都带日期，没有付费位。

---

## 快速选择

| 你的需求 | 先用 | 原因 |
|---|---|---|
| 当下综合质量最好 | **Gemini Omni 1.2 Flash** | 盲测第一（1541 Elo），原生音频，头部里最快，单片约 $0.70 |
| 单镜头要长（最长 30 秒） | **Kling 4.0** 或 **Seedance 2.5** | 一次生成 3–30 秒，10 个关键帧，15–30 个参考素材 |
| 1080p 带声音最便宜 | **MAGI-2** | 每秒 0.5 元（约 $0.07），30 秒一次过，原生对白 + 音效 + 音乐 |
| 便宜且有开源权重 | **MiniMax H3** | API 约 $4.80/分钟，768p 立体声，权重可自托管 |
| 要运镜控制和剪辑工作流 | **Runway Gen-4.5** | 动态笔刷、镜头控制，模型外面是真的剪辑时间线 |
| 产品 / 电商片 | **Seedance 2.5** 或 **Kling 4.0** | 参考图一致性强、多镜头、支持提示词改片 |
| 本地跑、许可干净 | **Wan 2.2 A14B**（Apache-2.0） | 唯一接近头部且许可真正宽松的模型 |
| 要音频 + 开源权重 | **LTX-2.5** | 22B DiT，音画同步，4K 多镜头，年收入 $10M 以下免费商用 |
| 只有 8–12 GB 显存 | **Wan 2.2 TI2V-5B** / **FramePack** | 720p 短片，或 6 GB 跑 60 秒图生视频 |
| 一个 key 调多个模型 | **fal.ai**、**Replicate**、**WaveSpeedAI** | 按秒计费，不用订阅 |

### 三条上手路径

| 路径 | 什么时候用 | 从哪开始 |
|---|---|---|
| **浏览器工作台** | 想同时用几个模型、一个积分余额、不装环境不配 key | [SentenceVideo](https://sentencevideo.com)——Seedance 2.5 视频、4K 输出，同一余额里还能出图 |
| **API，按秒付费** | 在做产品、做管线、要批量 | [fal.ai](https://fal.ai) · [Replicate](https://replicate.com) · [WaveSpeedAI](https://wavespeed.ai) |
| **本地显卡** | 要许可可控、无限迭代、没有单条成本 | [ComfyUI](https://github.com/comfyanonymous/ComfyUI) + [Wan 2.2](BENCHMARKS.zh-CN.md#5-开源权重你的显卡能跑什么) |

---

## 模型索引

**访问标记** — 🟢 开源权重 · 🔵 付费 API · 🟣 消费端产品 · ⚫ 已停服

### 闭源头部模型

| 模型 | 厂商 | 最长时长 | 最高分辨率 | 原生音频 | Arena Elo | 访问 |
|---|---|---:|---|---|---:|---|
| **Gemini Omni 1.2 Flash** | Google DeepMind | 15 秒 | 4K | ✅ | **1541** | 🔵🟣 |
| **Kling 4.0** | 快手 | 30 秒 | 4K · 21:9 | ✅ 立体声 | 1505 | 🔵🟣 |
| **Grok Imagine Video 1.5** | xAI | 15 秒 | 1080p | ✅ 口型同步 | 1487 | 🔵🟣 |
| **Seedance 2.5** | 字节跳动 | 30 秒 | 4K | ✅ | 1487 | 🔵🟣 |
| **MAGI-2** | Sand.ai | 30 秒 | 1080p · 25 fps | ✅ 对白+音效+音乐 | — † | 🔵🟣 |
| **Wan 3.0** | 阿里 | 30 秒 | 1080p | ✅ 对白+BGM+音效 | 1476 | 🔵 |
| **MiniMax H3** | MiniMax | 15 秒 | 768p → 2K | ✅ 立体声 | 1456 | 🔵🟢* |
| **FLUX 3 Video** | Black Forest Labs | 10 秒 | 1080p | ✅ | 1456 | 🔵🟣 |
| **Veo 3.1** | Google DeepMind | 8 秒 + 续写 | 4K | ✅ | 1364 | 🔵🟣 |
| **Runway Gen-4.5** | Runway | 10 秒 | 720p → 4K 放大 | ❌ | — | 🔵🟣 |
| **PixVerse V6 Max** | 爱诗科技 | 10 秒 | 1080p | ✅ | 1045 | 🔵🟣 |
| **Luma Ray 3.14** | Luma AI | 10 秒 | 1080p · 16-bit HDR | ❌ | — | 🔵🟣 |
| **Sora 2** ⚫ | OpenAI | — | — | ✅ | 1368 | ⚫ 已停服 |

\* 有开源权重，但许可排除部分国家和地区（见 [BENCHMARKS](BENCHMARKS.zh-CN.md#开源许可一段话说清)）。

† Sand.ai 公布的是 Artificial Analysis Video Arena v2.1 四项任务平均分 **1150.3**，量纲与票池都不同于上表的 Arena AI 列，两者不可直接比较。详见 [BENCHMARKS](BENCHMARKS.zh-CN.md#2-榜单快照)。

### 同样在售 — 同档位，不同位置

这些模型在生产线里很常见，但不一定上榜首。规格变得太快，硬列数字反而不诚实，所以这张表只写定位。

| 模型 | 厂商 | 为什么会被用 |
|---|---|---|
| **Pika 2.5 / H3 Flex** | Pika Art | 特效优先的社媒片，从想法到可发循环最快 |
| **Vidu Q3 Pro** | 生数科技 | 参考图驱动的角色一致性，适合连续剧式内容 |
| **HappyHorse 1.1** | 阿里-ATH | 电商动态与人体运动，在国内榜单表现强 |
| **Kling O1 Pro** | 快手 | 上一代一致性角色方案，每秒更便宜 |
| **Seedance 2.5 Flash** | 字节跳动 | 比 2.5 便宜约 25%，上限 720p，提示词语法一致 |
| **Wan 2.7** | 阿里 | 上一代万相，与 3.0 并行售卖，适合成本敏感项目 |
| **Hailuo 3** | MiniMax | H3 的消费端兄弟，人脸处理好，片段偏短 |

<details>
<summary><b>Sora 为什么标为已停服</b></summary>

OpenAI 于 **2026 年 4 月 26 日**关闭 Sora 消费端应用，**2026 年 9 月 24 日**下线 Sora 2 API。旧片段还在流传，Sora 2 的 1368 Elo 也冻结在榜上——但任何新工作都不该再建立在它之上。迁移对照表见 [BENCHMARKS](BENCHMARKS.zh-CN.md#8-从-sora-2-迁移)。

</details>

### 开源权重模型

| 模型 | 厂商 | 参数量 | 原生音频 | 许可 | 实际显存 |
|---|---|---:|---|---|---|
| **Wan 2.2 A14B / TI2V-5B** | 阿里 | 27B MoE（激活 14B）/ 5B | ❌ | **Apache-2.0** | 24 GB FP8 · 12–16 GB GGUF |
| **LTX-2.5** | Lightricks | 22B DiT | ✅ 同步 + 多镜头 | 社区许可（年收入 <$10M 免费商用） | 24–32 GB FP8/FP4 |
| **HunyuanVideo 1.5** | 腾讯 | 8.3B | ❌ | 社区许可（不含欧盟/英国/韩国） | 约 14 GB（含卸载） |
| **MiniMax H3** | MiniMax | 33B 全模态 | ✅ 立体声 | 社区许可（不含美/欧/英/韩） | 约 8–11 GB（含卸载） |
| **LongCat-Video** | 美团 | 13.6B | ❌ | **MIT** | 24 GB+ |
| **SkyReels V3 / V4** | 昆仑万维 | 1.3B / 14B | ❌ | 开源权重 | 12–24 GB |
| **Mochi 1** | Genmo | 10B | ❌ | Apache-2.0 | 24 GB+ |
| **CogVideoX-5B** | 智谱 | 5B | ❌ | 自定义 | 12–16 GB |
| **FramePack** | lllyasviel | 约 13B | ❌ | 开源权重 | **6 GB** |
| **MAGI-2 Preview** | Sand.ai | 114B MoE（激活 6B） | ✅ 音视频联合 | **Apache-2.0** | 约 307 GB 权重，多卡 |
| **Kandinsky 5.0 Video** | Sber AI | — | ❌ | 开源权重 | 12–24 GB |

**一句实话：** Wan 2.5、2.6、3.0 原本被期待开源，实际全部只走 API。任何告诉你可以下载 Wan 3.0 的列表都是过期的。目前**能下载**的最强模型仍是 Wan 2.2 和 LTX-2.5。新出现的例外是 **MAGI-2 Preview**：Apache-2.0、音视频联合生成，但约 307 GB 权重意味着多卡机器，不是桌面卡。

### 框架、界面与训练工具

| 项目 | 它给你什么 |
|---|---|
| [**ComfyUI**](https://github.com/comfyanonymous/ComfyUI) | 几乎所有开源视频模型的节点式工作流，事实上的生产环境 |
| [**Wan2GP**](https://github.com/deepbeepmeep/Wan2GP) | 在 6–24 GB 卡上跑 Wan / Hunyuan / LTX / H3，卸载策略激进但有效 |
| [**SwarmUI**](https://github.com/mcmonkeyprojects/SwarmUI) | 架在 ComfyUI 后端之上的多模型前端，比原生界面干净 |
| [**DiffSynth-Studio**](https://github.com/modelscope/DiffSynth-Studio) | Wan / Hunyuan / LTX 的参考实现与 LoRA 训练 |
| [**musubi-tuner**](https://github.com/kohya-ss/musubi-tuner) | Wan、HunyuanVideo、FramePack 的 LoRA / 微调训练 |
| [**Open-Sora**](https://github.com/hpcaitech/Open-Sora) | 完整开源训练管线，可复现，不只是放权重 |
| [**LTX-Video**](https://github.com/Lightricks/LTX-Video) | Lightricks 官方仓库，diffusers 原生，迭代最快 |

### 官方模型应用

厂商自己卖自己模型的地方，第一方。价格通常和 API 一致，界面和限制不同。

| 应用 | 厂商 | 你能拿到什么 |
|---|---|---|
| [**可灵 Kling AI**](https://klingai.com) | 快手 | Kling 3.0 / 4.0，运动控制、口型同步、Omni Reference |
| [**即梦 Dreamina**](https://dreamina.capcut.com) | 字节跳动 | Seedance 2.5 / 2.0，可直接交接剪映 |
| [**万相 Wan**](https://wan.video) | 阿里 | Wan 3.0 官方应用——30 秒、文档转视频、多语种对白 |
| [**海螺 Hailuo**](https://hailuoai.video) | MiniMax | H3 / 海螺 3，导演式运镜预设 |
| [**Runway**](https://runwayml.com) | Runway | Gen-4.5，外加 Model Router（Kling / Veo / Seedance 按各自价格计费） |
| [**Luma Dream Machine**](https://lumalabs.ai/dream-machine) | Luma AI | Ray 3 电影感运镜，4K HDR，一个积分池 |
| [**Pika**](https://pika.art) | Pika Art | 特效优先的社媒视频，想法到循环最快 |
| [**Vidu**](https://www.vidu.com) | 生数科技 | 参考生视频，角色系列一致性好 |
| [**Google Flow**](https://labs.google/flow) | Google | Gemini Omni 与 Veo 各档，挂在 Google 账号下 |
| [**Grok Imagine**](https://grok.com/imagine) | xAI | Video 1.5，口型对白 + 14 张参考图 |
| [**Adobe Firefly**](https://firefly.adobe.com) | Adobe | 嵌在 Premiere / Photoshop 工作流里的视频生成 |

### 聚合平台与多模型工作台

一个登录、几个厂商、一张账单。按接入方式列，不按排名。

| 平台 | 类型 | 说明 |
|---|---|---|
| [**SentenceVideo**](https://sentencevideo.com) | 聚合平台 — *本仓库维护方* | Seedance 2.5 文生/图生视频，原生音频、多镜头、最高 4K；同一积分余额内含 GPT Image 2 与 Nano Banana 出图 |
| [**Krea**](https://www.krea.ai) | 聚合 | 实时画布，每天约 100 免费单位，Pro 解锁全部视频模型 |
| [**Higgsfield**](https://higgsfield.ai) | 聚合 | 一个 key 调 50+ 模型，运镜预设，高配有“不限量”窗口 |
| [**Magnific / Freepik**](https://www.magnific.com) | 聚合 + 素材 | 第三方模型 + 2.5 亿素材库 + 商用授权 |
| [**OpenArt**](https://openart.ai) | 聚合 | 角色一致性工具链，100+ 模型，适合连续剧式内容 |
| [**Pollo AI**](https://pollo.ai) | 聚合 | 模型菜单宽，特效模板偏短视频 |
| [**SeeVid**](https://seeddance.ai) | 聚合 | 以 Seedance 为主，同时有 Kling、Veo、MiniMax |
| [**fal.ai**](https://fal.ai) | API 市场 | 按秒计费，模型最全，开发者文档最好 |
| [**Replicate**](https://replicate.com) | API 市场 | 便宜的试验场，社区模型多，HTTP 调用简单 |
| [**WaveSpeedAI**](https://wavespeed.ai) | API 市场 | Wan 3.0 低至 $0.05/秒，REST + CLI + MCP |
| [**MartLLM**](https://martllm.com) | API 市场 | 一个 key 调 1,462 个媒体模型；调用前先报价，失败请求 $0；有免密 MCP 端点供 Agent 用 |

### 周边工具 — 同一条管线，不同工序

它们不是视频生成模型，但一个项目上线前一定会碰到。

| 工具 | 作用 |
|---|---|
| [**HeyGen**](https://www.heygen.com) | 数字人口播，175+ 语言，最高 4K |
| [**Synthesia**](https://www.synthesia.io) | 企业培训视频，品牌形象锁定 |
| [**D-ID**](https://www.d-id.com) | 照片/主播说话头 API |
| [**Topaz Video AI**](https://www.topazlabs.com/topaz-video-ai) | 放大、降噪、补帧，处理模型输出 |
| [**ElevenLabs**](https://elevenlabs.io) | 原生音频不够好时的音色克隆与配音 |

> **披露：** 本列表由 SentenceVideo 团队维护。上面每一个同行都以同等深度列出，并优先给官方链接。没有付费位、没有返佣参数、没有买排名。如果你发现偏向，请开 issue——issue 模板就是为此准备的。

---

## 接下来读什么

| 文件 | 内容 |
|---|---|
| [**FAQ.zh-CN.md**](FAQ.zh-CN.md) | 12 个高意图问题的短答案：哪个最好、Sora 还能不能用、能不能本地跑、真实成本、能不能商用 |
| [**BENCHMARKS.zh-CN.md**](BENCHMARKS.zh-CN.md) | Elo 快照、规格矩阵、每条**可用**片段的成本、显存表、决策树、Sora 迁移 |
| [**PROMPT_GUIDE.zh-CN.md**](PROMPT_GUIDE.zh-CN.md) | 运镜与光影词汇、20 个可粘贴模板、各模型脾气、失败修复表 |
| [**CONTRIBUTING.zh-CN.md**](CONTRIBUTING.zh-CN.md) | 如何加模型、PR 格式、审核规则、披露政策 |
| [**README.md**](README.md) | English version |

---

## 怎么诚实看这些数字

- **Elo 衡量偏好，不衡量适配度。** 盲测投票告诉你“路人更喜欢哪条片”，不告诉你“哪个模型能 8 秒不崩产品标签”。把它当入围名单，然后自己测。
- **标价不等于你的价格。** 转售商把 Veo 3.1 卖到官方价的 10–30%；积分套餐把单条成本藏起来。用「套餐价 ÷ 可用片段数」算，不要按积分算。
- **重试才是账单主体。** 一条能用的片段通常要 2–4 次，$0.20 的片段实际 $0.50–0.80。[BENCHMARKS](BENCHMARKS.zh-CN.md#4-每条可用片段的成本) 里算了这笔账。
- **不同榜单的 Elo 不能相减。** Arena AI 的 1541 和 TrustTheBench 的 1175 都表示“第一”，但量纲和票池不同。

---

## 仓库结构

```
awesome-ai-video-generation/
├── README.md               # 英文主页
├── README.zh-CN.md         # 你在这里
├── FAQ.md                  # 12 个搜索问题的短答案
├── FAQ.zh-CN.md
├── BENCHMARKS.md           # 规格、Elo、成本、显存、决策树
├── BENCHMARKS.zh-CN.md
├── PROMPT_GUIDE.md         # 运镜 / 光影提示词手册
├── PROMPT_GUIDE.zh-CN.md
├── CONTRIBUTING.md
├── CONTRIBUTING.zh-CN.md
├── LICENSE                 # MIT
└── assets/
    ├── preview-banner.png
    ├── model-comparison.png
    └── eval-scorecard.csv
```

---

## 参与贡献

纠错比新增更有价值。价格、时长或许可变了，就带上厂商页面链接开 PR。格式与审核规则见 [CONTRIBUTING.zh-CN.md](CONTRIBUTING.zh-CN.md)。

```bash
git clone https://github.com/xungegeblue/awesome-ai-video-generation.git
cd awesome-ai-video-generation
git checkout -b fix/kling-4-duration
git commit -m "fix(benchmarks): correct Kling 4.0 max duration to 30s"
```

## 免责声明

与所列模型厂商无隶属关系。本列表由 SentenceVideo 团队维护（见上方披露）。价格与 Elo 均为带日期的快照，不构成报价。许可摘要只是路标——商用前请读原始许可文本。生成内容涉及肖像权、著作权与披露义务，责任在使用者，不在模型。

## 许可

[MIT](LICENSE) © 2026 Miv
