<div align="center">

# 常见问题 — 大家真正会去搜的 12 个问题

**每个答案都短、都带日期，并链到长文。2026 年的答案，不是 2024 年的。**

[English](FAQ.md) · [简体中文](FAQ.zh-CN.md)

*快照 2026-12-05*

</div>

---

### 1. 现在哪个 AI 视频模型最好？

没有“最好”，只有“这个镜头用哪个”。截至 2026 年 12 月，盲测偏好第一是 **Gemini Omni 1.2 Flash**（Arena AI 1541 Elo）；长镜头最强是 **Kling 4.0** 或 **Seedance 2.5**（一次 30 秒）；性价比最高是 **MiniMax H3**（每分钟输出约 $4.80）。

完整排名，以及 Veo 3.1、Runway 到底在哪些场景赢：[BENCHMARKS 第 2 节](BENCHMARKS.zh-CN.md#2-榜单快照) · 按用途选：[第 7 节](BENCHMARKS.zh-CN.md#7-四个问题选型)。

---

### 2. Sora 还能用吗？

不能。OpenAI 于 **2026 年 4 月 26 日**关闭 Sora 消费端应用，**9 月 24 日**下线 Sora 2 API。它的 1368 Elo 作为历史数据冻结在榜上。还在教你调 Sora API 的教程，至少过期三个月。

按能力对应的替代方案：[BENCHMARKS 第 8 节](BENCHMARKS.zh-CN.md#8-从-sora-2-迁移)。

---

### 3. Kling、Veo、Seedance 能本地部署吗？

不能，这三个都没放权重。Kling 4.0、Veo 3.1、Seedance 2.5、Gemini Omni、Runway 全部只有 API 或网页端。**Wan 2.5 / 2.6 / 3.0 也一样**——阿里开源到 2.2 就停了。

能下载的在[这里](README.zh-CN.md#开源权重模型)，显存要求见 [BENCHMARKS 第 5 节](BENCHMARKS.zh-CN.md#5-开源权重你的显卡能跑什么)。

---

### 4. 开源模型从哪个开始？

- **24 GB 以上**：Wan 2.2 A14B（Apache-2.0，无限制，LoRA 生态最大）。
- **12–16 GB**：Wan 2.2 TI2V-5B，或 HunyuanVideo 1.5 加卸载。
- **8 GB 以下**：FramePack（6 GB 跑 60 秒图生视频），或量化的 Wan 2.2 5B。
- **要音画一体**：LTX-2.5（22B，24–32 GB）或 MiniMax H3（许可有地区限制）。

商用前一定读许可，上面有两个不是 Apache/MIT：[BENCHMARKS 第 5 节](BENCHMARKS.zh-CN.md#开源许可一段话说清)。

---

### 5. 一条 10 秒的 AI 视频要多少钱？

标价从 **$0.80**（MiniMax H3，768p）到 **$11.60**（Seedance 2.5，1080p）。但你很少第一条就能用。按 2.5 次重试算，真实区间是**每条约 $2 到 $29**。

完整表格，以及积分套餐为什么掩盖了这个数：[BENCHMARKS 第 4 节](BENCHMARKS.zh-CN.md#4-每条可用片段的成本)。

---

### 6. 为什么我生成的视频一眼就是 AI？

按影响排序，三个原因：

1. **没写光源。**「电影感灯光」只会得到一团糊；「左前方柔和窗光作主光，3200K」才有会讲道理的阴影。
2. **没写镜头和画幅。** 焦段和胶片型号对质感的影响，大过任何形容词。
3. **一个镜头塞了太多事。** 一条只做一个动作，其余都是模型在自由发挥。

修这三个的六槽公式：[PROMPT_GUIDE 第 1 节](PROMPT_GUIDE.zh-CN.md#1-六槽公式) · 失败修复表：[第 9 节](PROMPT_GUIDE.zh-CN.md#9-失败模式与修法)。

---

### 7. 怎么让同一个角色跨镜头不变？

靠参考图，不靠形容词。三到五张干净的正面/侧面、一张服装参考、一张场景参考，然后在提示词里**给参考图分配角色**，而不是重新描述这个人：

> 「用图 1 作脸和头发，图 2 作外套，图 3 作背景。」

Kling 4.0 支持 15 个素材，Seedance 2.5 支持 30 张图加视频/音频参考，Gemini Omni 支持 6 张。各模型写法：[PROMPT_GUIDE 第 6 节](PROMPT_GUIDE.zh-CN.md#6-各模型的脾气)。

---

### 8. 这些模型能生成声音和对白吗？

能，而且已经是所有头部模型的默认能力。但质量分三档：**环境声和音效可靠**，**对白能用**，**跨镜头的音色一致性不行**——同一角色不配音色克隆，听起来就不是同一个人。

怎么把声音写成清单而不是形容词：[PROMPT_GUIDE 第 4 节](PROMPT_GUIDE.zh-CN.md#4-声音提示)。

---

### 9. 文生视频还是图生视频？

构图重要（产品、服装、包装、指定人脸）就从图开始；运动比构图重要就从文字开始。图生视频还能消掉一整类漂移问题——第一帧本来就是对的。

专业流程通常是：静帧 → 5 秒草稿 → 全时长生成。[PROMPT_GUIDE 第 8 节](PROMPT_GUIDE.zh-CN.md#8-迭代阶梯)。

---

### 10. 需要显卡吗？

用云端模型不需要，全部在云上跑。只有开源权重才需要：6 GB 是底线（FramePack），24 GB 比较舒服（Wan 2.2 A14B FP8），想要 LTX-2.5 的 4K 加音频就 32 GB 起。

如果不想同时管五个厂商的 key、配额和后台，用浏览器工作台是折中方案：[SentenceVideo](https://sentencevideo.com) 用 Seedance 2.5 出视频、支持 4K，同一个积分余额里还有 GPT Image 2 和 Nano Banana 出图。本手册的提示词可以直接粘，不用装环境。

---

### 11. 生成的视频能商用吗？

付费档通常可以，但三个地方要分别确认：

- **模型许可**（开源权重）：Apache-2.0 和 MIT 干净；LTX 免费商用上限是年收入 $10M；混元和 H3 排除整个地区。
- **平台条款**（云端）：免费档常常禁止商用或加水印。
- **内容权利**（你的责任）：生成的脸如果像真人，仍需授权；部分市场要求标注 AI 生成。

许可摘要：[BENCHMARKS 第 5 节](BENCHMARKS.zh-CN.md#开源许可一段话说清)。

---

### 12. 一条能多长，分辨率选多少？

2026 年单次上限：**30 秒**（Kling 4.0、Seedance 2.5、Wan 3.0）、**15 秒**（Gemini Omni、MiniMax H3、Grok）、**10 秒**（Runway Gen-4.5、Luma）、**8 秒**（Veo 3.1，可续写）。

分辨率：**720p 迭代**，**1080p 交付**，**4K 只给主镜头或需要裁切的镜头**。多数 4K 是放大出来的，Seedance 的 4K 单价约是 1080p 的 1.6 倍——你在为平台之后还会压掉的像素付钱。

矩阵：[BENCHMARKS 第 3 节](BENCHMARKS.zh-CN.md#3-能力矩阵)。

---

## 还没解决？

- 选模型：[BENCHMARKS 第 7 节](BENCHMARKS.zh-CN.md#7-四个问题选型)
- 修提示词：[PROMPT_GUIDE 第 9 节](PROMPT_GUIDE.zh-CN.md#9-失败模式与修法)
- 给列表加模型：[CONTRIBUTING.zh-CN.md](CONTRIBUTING.zh-CN.md)

*带厂商链接的纠错合并最快，规则见 [CONTRIBUTING.zh-CN.md](CONTRIBUTING.zh-CN.md)。*
