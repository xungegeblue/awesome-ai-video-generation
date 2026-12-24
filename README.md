<div align="center">

<img src="assets/preview-banner.png" alt="Awesome AI Video Generation — 2026 Edition" width="100%" />

# Awesome AI Video Generation

**A curated map of the video-generation stack — models, open weights, frameworks, playgrounds, and the prompt craft that makes them usable.**

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![Snapshot](https://img.shields.io/badge/snapshot-2026--12--05-blue)](#disclaimer)
[![Maintained by](https://img.shields.io/badge/maintained%20by-SentenceVideo-2F6F4E)](https://sentencevideo.com)

[English](README.md) · [简体中文](README.zh-CN.md)

</div>

---

## Why this list exists

Video generation moved faster in 2026 than any other media model class. Three things changed at once:

1. **Sound became table stakes.** Native dialogue, SFX and ambience are now generated with the picture, not layered afterwards — on LTX-2.5 in open weights and on every frontier API.
2. **Single-pass length tripled.** 30-second shots with 10 keyframes and 15 reference assets are normal at the top of the market; 8 seconds was the ceiling in 2025.
3. **The leaderboard reshuffled — and the price floor broke.** Sora's consumer app closed in April 2026 and its API followed in September. Veo 3.1 is still excellent at directed shots but now sits mid-table on blind preference tests. Wan 3.0, Kling 4.0, Seedance 2.5 and MiniMax H3 took the top — then **MAGI-2** shipped 30-second 1080p with native audio at ¥0.5/second — about a tenth of Seedance 2.5's 1080p rate.

Most "best AI video" pages are affiliate lists that copy each other. This repo is the opposite: a maintained, dated, source-linked snapshot — **numbers you can check, trade-offs stated plainly, and prompts you can paste.**

Built and maintained by the team behind **[SentenceVideo](https://sentencevideo.com)** — an AI video and image workspace built on Seedance 2.5. Competitors are listed with equal detail and linked first-party; the disclosure policy is in [CONTRIBUTING](CONTRIBUTING.md).

> **Snapshot date: 5 December 2026.** Elo scores come from the [Arena AI text-to-video arena](https://arena.ai/leaderboard/text-to-video) (51 models, ~984k votes). Prices are vendor list prices in USD. Both change weekly — verify before you budget.

> ### Want to try this without opening five vendor accounts?
> **[SentenceVideo →](https://sentencevideo.com)** runs Seedance 2.5 for text-to-video and image-to-video, with native audio, multi-shot and 4K renders — plus GPT Image 2 and Nano Banana in the same credit balance. Every prompt template in this repo pastes in unchanged.
>
> Everything below stays vendor-neutral — competitors are listed with the same depth, prices carry dates, and no placement was bought.

---

## Quick picks

| If you need… | Start with | Why |
|---|---|---|
| Best overall quality today | **Gemini Omni 1.2 Flash** | #1 blind preference (1541 Elo), native audio, fastest frontier tier, ~$0.70 per clip |
| Long single takes (up to 30s) | **Kling 4.0** or **Seedance 2.5** | 3–30s in one pass, 10 keyframes, 15–30 reference assets |
| Cheapest 1080p with sound | **MAGI-2** | ¥0.5/s (~$0.07/s), 30s one pass, native dialogue + foley + music |
| Cheapest credible output (open weights) | **MiniMax H3** | ~$4.80/min API, 768p + stereo audio, and weights you can self-host |
| Camera language and editing | **Runway Gen-4.5** | Motion brush, camera control, and a real edit timeline around the model |
| Product / e-commerce spots | **Seedance 2.5** or **Kling 4.0** | Reference-driven consistency, multi-shot, prompt-based edits |
| Running locally, no strings | **Wan 2.2 A14B** (Apache-2.0) | The only frontier-adjacent model with a truly permissive licence |
| Audio + open weights | **LTX-2.5** | 22B DiT, synchronized audio, 4K multi-shot, free under $10M revenue |
| 8–12 GB VRAM | **Wan 2.2 TI2V-5B** / **FramePack** | 720p short clips, or 60s image-to-video on 6 GB |
| A single API for many models | **fal.ai**, **Replicate**, **WaveSpeedAI** | Pay-per-second, no subscription, one key |

### Three ways to run any model in this list

| Path | Use it when | Start here |
|---|---|---|
| **Browser workspace** | You want several models, one credit balance, no keys or installs | [SentenceVideo](https://sentencevideo.com) — Seedance 2.5 video, 4K renders, image models in the same balance |
| **API, pay per second** | You are building a product or pipeline | [fal.ai](https://fal.ai) · [Replicate](https://replicate.com) · [WaveSpeedAI](https://wavespeed.ai) |
| **Local GPU** | Licence control, unlimited iterations, no per-clip cost | [ComfyUI](https://github.com/comfyanonymous/ComfyUI) + [Wan 2.2](BENCHMARKS.md#5-open-weights-what-runs-on-your-gpu) |

---

## The model index

**Access legend** — 🟢 open weights · 🔵 paid API · 🟣 consumer app · ⚫ retired

### Frontier closed models

| Model | Lab | Max length | Max res | Native audio | Arena Elo | Access |
|---|---|---:|---|---|---:|---|
| **Gemini Omni 1.2 Flash** | Google DeepMind | 15 s | 4K | ✅ | **1541** | 🔵🟣 |
| **Kling 4.0** | Kuaishou | 30 s | 4K · 21:9 | ✅ stereo | 1505 | 🔵🟣 |
| **Grok Imagine Video 1.5** | xAI | 15 s | 1080p | ✅ lip-sync | 1487 | 🔵🟣 |
| **Seedance 2.5** | ByteDance | 30 s | 4K | ✅ | 1487 | 🔵🟣 |
| **MAGI-2** | Sand.ai | 30 s | 1080p · 25 fps | ✅ dialogue+foley+music | — † | 🔵🟣 |
| **Wan 3.0** | Alibaba | 30 s | 1080p | ✅ dialogue+BGM+SFX | 1476 | 🔵 |
| **MiniMax H3** | MiniMax | 15 s | 768p → 2K | ✅ stereo | 1456 | 🔵🟢* |
| **FLUX 3 Video** | Black Forest Labs | 10 s | 1080p | ✅ | 1456 | 🔵🟣 |
| **Veo 3.1** | Google DeepMind | 8 s + extend | 4K | ✅ | 1364 | 🔵🟣 |
| **Runway Gen-4.5** | Runway | 10 s | 720p → 4K upscale | ❌ | — | 🔵🟣 |
| **PixVerse V6 Max** | AIsphere | 10 s | 1080p | ✅ | 1045 | 🔵🟣 |
| **Luma Ray 3.14** | Luma AI | 10 s | 1080p · 16-bit HDR | ❌ | — | 🔵🟣 |
| **Sora 2** ⚫ | OpenAI | — | — | ✅ | 1368 | ⚫ retired |

\* Open weights exist, but the licence excludes some regions (see [BENCHMARKS](BENCHMARKS.md#open-weight-licences-in-one-paragraph)).

† Sand.ai reports **1150.3** on Artificial Analysis Video Arena v2.1 (four-task average) — a different scale and vote pool from the Arena AI column above, so the two are not comparable. Full breakdown in [BENCHMARKS](BENCHMARKS.md#2-leaderboard-snapshot).

### Also shipping — same tier, different niche

Models that matter in production but do not headline the arena. Specs move too fast to tabulate honestly, so this table is positioning only.

| Model | Lab | Why it gets used |
|---|---|---|
| **Pika 2.5 / H3 Flex** | Pika Art | Effect-first social clips; fastest path from idea to a shareable loop |
| **Vidu Q3 Pro** | Shengshu | Reference-driven character consistency for episodic content |
| **HappyHorse 1.1** | Alibaba-ATH | E-commerce motion and human movement; strong on the Chinese arena |
| **Kling O1 Pro** | Kuaishou | Previous consistent-character variant, still cheaper per second |
| **Seedance 2.5 Flash** | ByteDance | ~25% cheaper than 2.5 at a 720p cap, identical prompt grammar |
| **Wan 2.7** | Alibaba | Prior Wan generation, still sold alongside 3.0 for cost-sensitive work |
| **Hailuo 3** | MiniMax | Consumer-facing sibling of H3; good face handling, shorter clips |

<details>
<summary><b>Why Sora is marked retired</b></summary>

OpenAI closed the Sora consumer app on **26 April 2026** and sunset the Sora 2 API on **24 September 2026**. Legacy clips still circulate, and Sora 2's 1368 Elo is frozen on the arena — but no new work should be planned on it. A migration table (Sora 2 → current equivalents) lives in [BENCHMARKS.md](BENCHMARKS.md#8-migrating-off-sora-2).

</details>

### Open-weight models

| Model | Lab | Params | Native audio | Licence | Practical VRAM |
|---|---|---:|---|---|---|
| **Wan 2.2 A14B / TI2V-5B** | Alibaba | 27B MoE (14B active) / 5B | ❌ | **Apache-2.0** | 24 GB fp8 · 12–16 GB GGUF |
| **LTX-2.5** | Lightricks | 22B DiT | ✅ sync + multi-shot | Community (free <$10M rev) | 24–32 GB fp8/fp4 |
| **HunyuanVideo 1.5** | Tencent | 8.3B | ❌ | Community (excludes EU/UK/KR) | ~14 GB w/ offload |
| **MiniMax H3** | MiniMax | 33B omni | ✅ stereo | Community (excludes US/EU/UK/KR) | ~8–11 GB w/ offload |
| **LongCat-Video** | Meituan | 13.6B | ❌ | **MIT** | 24 GB+ |
| **SkyReels V3 / V4** | Skywork | 1.3B / 14B | ❌ | Open weights | 12–24 GB |
| **Mochi 1** | Genmo | 10B | ❌ | Apache-2.0 | 24 GB+ |
| **CogVideoX-5B** | Zhipu | 5B | ❌ | Custom | 12–16 GB |
| **FramePack** | lllyasviel | ~13B | ❌ | Open weights | **6 GB** |
| **MAGI-2 Preview** | Sand.ai | 114B MoE (6B active) | ✅ joint A/V | **Apache-2.0** | ~307 GB weights, multi-GPU |
| **Kandinsky 5.0 Video** | Sber AI | — | ❌ | Open weights | 12–24 GB |

**Reality check:** Wan 2.5, 2.6 and 3.0 were expected to ship open and did not — they are API-only. If a list tells you otherwise, it is out of date. The strongest *downloadable* models remain Wan 2.2 and LTX-2.5. One new exception: **MAGI-2 Preview** is Apache-2.0 with joint audio-video, but ~307 GB of weights puts it on a multi-GPU box, not a desktop.

### Frameworks, UIs and training tools

| Project | What it gives you |
|---|---|
| [**ComfyUI**](https://github.com/comfyanonymous/ComfyUI) | Node graph for every open video model; the de-facto production environment |
| [**Wan2GP**](https://github.com/deepbeepmeep/Wan2GP) | Runs Wan / Hunyuan / LTX / H3 on 6–24 GB cards with aggressive offload |
| [**SwarmUI**](https://github.com/mcmonkeyprojects/SwarmUI) | Cleaner multi-model front-end on top of ComfyUI backends |
| [**DiffSynth-Studio**](https://github.com/modelscope/DiffSynth-Studio) | Reference implementations and LoRA training for Wan / Hunyuan / LTX |
| [**musubi-tuner**](https://github.com/kohya-ss/musubi-tuner) | LoRA / fine-tune training for Wan, HunyuanVideo, FramePack |
| [**Open-Sora**](https://github.com/hpcaitech/Open-Sora) | Fully open training pipeline — reproducible, not just weights |
| [**LTX-Video**](https://github.com/Lightricks/LTX-Video) | Official Lightricks repo; diffusers-native, fastest iteration loop |

### Official model apps

Where the lab sells its own model, first-party. Prices usually match the API; the UI and the limits differ.

| App | Vendor | What you get |
|---|---|---|
| [**Kling AI**](https://klingai.com) | Kuaishou | Kling 3.0 / 4.0, motion control, lip-sync, Omni Reference |
| [**Dreamina**](https://dreamina.capcut.com) | ByteDance | Seedance 2.5 / 2.0 with a direct hand-off to CapCut |
| [**Wan**](https://wan.video) | Alibaba | Wan 3.0 app — 30 s, document-to-video, multilingual dialogue |
| [**Hailuo**](https://hailuoai.video) | MiniMax | H3 / Hailuo 3, director-style camera presets |
| [**Runway**](https://runwayml.com) | Runway | Gen-4.5 plus a Model Router that also bills Kling, Veo and Seedance |
| [**Luma Dream Machine**](https://lumalabs.ai/dream-machine) | Luma AI | Ray 3 cinematic moves, 4K HDR, one credit pool |
| [**Pika**](https://pika.art) | Pika Art | Effects-first social video, fastest idea-to-loop path |
| [**Vidu**](https://www.vidu.com) | Shengshu | Reference-to-video consistency for character series |
| [**Google Flow**](https://labs.google/flow) | Google | Gemini Omni and Veo tiers inside a Google account |
| [**Grok Imagine**](https://grok.com/imagine) | xAI | Video 1.5 with lip-synced speech and 14 reference images |
| [**Adobe Firefly**](https://firefly.adobe.com) | Adobe | Video generation inside the Premiere / Photoshop workflow |

### Aggregators and multi-model workspaces

One login, several labs, one bill. Listed by access model, not by ranking.

| Platform | Type | Notes |
|---|---|---|
| [**SentenceVideo**](https://sentencevideo.com) | Aggregator — *maintained by this repo* | Seedance 2.5 text-to-video and image-to-video, native audio, multi-shot, 4K renders; GPT Image 2 and Nano Banana in the same credit balance |
| [**Krea**](https://www.krea.ai) | Aggregator | Realtime canvas, ~100 free units/day, full video library on Pro |
| [**Higgsfield**](https://higgsfield.ai) | Aggregator | 50+ models behind one key, camera-move presets, "unlimited" windows on top tiers |
| [**Magnific / Freepik**](https://www.magnific.com) | Aggregator + stock | Third-party models bundled with 250M+ stock assets and a commercial licence |
| [**OpenArt**](https://openart.ai) | Aggregator | Character-consistency tooling, 100+ models, strong for episodic content |
| [**Pollo AI**](https://pollo.ai) | Aggregator | Broad model menu with effect templates aimed at short-form |
| [**SeeVid**](https://seeddance.ai) | Aggregator | Seedance-first catalogue with Kling, Veo and MiniMax alongside |
| [**fal.ai**](https://fal.ai) | API marketplace | Per-second billing, widest model catalogue, best docs for developers |
| [**Replicate**](https://replicate.com) | API marketplace | Cheap experimentation, community models, simple HTTP |
| [**WaveSpeedAI**](https://wavespeed.ai) | API marketplace | Wan 3.0 from $0.05/s, REST + CLI + MCP |
| [**MartLLM**](https://martllm.com) | API marketplace | 1,462 media models behind one key; quotes a request before it runs, failed calls bill $0; keyless MCP endpoint for agents |

### Adjacent tools — same pipeline, different job

Not video generators, but you will hit all of them before a project ships.

| Tool | Role |
|---|---|
| [**HeyGen**](https://www.heygen.com) | Avatar spokespeople, 175+ languages, 4K |
| [**Synthesia**](https://www.synthesia.io) | Enterprise training video with locked brand avatars |
| [**D-ID**](https://www.d-id.com) | Talking-head API for photos and presenters |
| [**Topaz Video AI**](https://www.topazlabs.com/topaz-video-ai) | Upscale, de-noise, frame interpolation for model output |
| [**ElevenLabs**](https://elevenlabs.io) | Voice cloning and dubbing when native audio is not good enough |

> **Disclosure:** this list is maintained by the team behind SentenceVideo. Every competitor above is listed with the same depth and linked first-party. No paid placement, no affiliate tags, no ranking bought. If you spot a bias, open an issue — that is what the issue template is for.

---

## What to read next

| File | What's inside |
|---|---|
| [**FAQ.md**](FAQ.md) | 12 high-intent questions answered short: best model, Sora status, local options, real cost, commercial use |
| [**BENCHMARKS.md**](BENCHMARKS.md) | Elo snapshot, spec matrix, cost per *usable* clip, VRAM table, decision tree, Sora migration |
| [**PROMPT_GUIDE.md**](PROMPT_GUIDE.md) | Camera + lighting vocabulary, 20 paste-ready templates, model-specific quirks, failure-mode fixes |
| [**CONTRIBUTING.md**](CONTRIBUTING.md) | How to add a model, PR format, review rules, disclosure policy |
| [**README.zh-CN.md**](README.zh-CN.md) | 完整中文版 |

---

## How to read the numbers honestly

- **Elo measures preference, not fitness.** A blind arena vote tells you which clip a crowd liked, not which model holds a product label steady for 8 seconds. Use it as a shortlist, then run your own test.
- **List price ≠ your price.** Resellers sell Veo 3.1 at 10–30% of Google's rate; credit plans hide per-clip cost. Divide plan price by usable clips, not by credits.
- **Retries dominate the bill.** At a realistic 2–4 takes per keeper, a "$0.20" clip costs $0.50–0.80. [BENCHMARKS](BENCHMARKS.md#4-cost-per-usable-clip) does that math.
- **Arena Elo scales are not comparable across sites.** 1541 on Arena AI and 1175 on TrustTheBench both mean "top of the table" — never subtract one from the other.

---

## Repository layout

```
awesome-ai-video-generation/
├── README.md               # you are here
├── README.zh-CN.md         # 中文版
├── FAQ.md                  # short answers to the 12 questions people search
├── FAQ.zh-CN.md
├── BENCHMARKS.md           # specs, Elo, cost, VRAM, decision tree
├── BENCHMARKS.zh-CN.md
├── PROMPT_GUIDE.md         # camera / lighting prompting playbook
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

## Contributing

Corrections are more valuable than additions. If a price, a duration or a licence changed, open a PR with the vendor page as the source. Format and review rules: [CONTRIBUTING.md](CONTRIBUTING.md).

```bash
git clone https://github.com/xungegeblue/awesome-ai-video-generation.git
cd awesome-ai-video-generation
# edit, then:
git checkout -b fix/kling-4-duration
git commit -m "fix(benchmarks): correct Kling 4.0 max duration to 30s"
```

## Disclaimer

Not affiliated with any model vendor listed. This list is maintained by the SentenceVideo team (see the disclosure above). Prices and Elo scores are dated snapshots, not quotes. Licence summaries are shortcuts — read the actual licence before commercial use. Generated media carries legal and ethical obligations (likeness, copyright, disclosure); that is your responsibility, not the model's.

## License

[MIT](LICENSE) © 2026 Miv
