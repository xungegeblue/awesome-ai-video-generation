<div align="center">

# Benchmarks — AI Video Generation, 2026 Edition

**What actually separates the models: preference, controllability, cost per keeper, and whether you can run it yourself.**

[English](BENCHMARKS.md) · [简体中文](BENCHMARKS.zh-CN.md)

*Snapshot 2026-12-05 · Elo: Arena AI text-to-video arena (51 models) · Prices: vendor list, USD*

</div>

---

## 1. Method, and what these numbers are not

| Column | Source | Caveat |
|---|---|---|
| Elo | [Arena AI](https://arena.ai/leaderboard/text-to-video), checked 2026-12-01 | Blind pairwise preference on *short text-to-video clips*. Not a measure of brand accuracy, lip-sync, or editability |
| Price / min | Vendor pages + [TrustTheBench](https://www.trustthebench.com/video) price index | List price only. Resellers can be 3–10× cheaper; credit plans hide the real rate |
| Max length | Official docs | "Extend" features can exceed it, at extra cost and with visible seams |
| Max res | Official docs | 4K is often upscale-from-1080p, not native |
| Native audio | Official docs | "Stereo" ≠ good dialogue. Voice identity is still the weak point |

Two rules for reading this file:

1. **Never compare Elo across leaderboards.** Arena AI's 1541 and TrustTheBench's 1175 both mean "top", on different scales and different vote pools.
2. **Never compare subscription prices.** Compare *dollars per usable clip* (§4). A cheap model that needs six takes is expensive.

---

## 2. Leaderboard snapshot

Arena AI, 1 December 2026 — 51 models, ~984k votes, text-to-video with audio where available.

| # | Model | Lab | Elo | Δ vs #1 | Median $/clip |
|---:|---|---|---:|---:|---:|
| 1 | Gemini Omni 1.2 Flash | Google DeepMind | **1541** | — | $0.70 |
| 2 | Gemini Omni 1.1 Flash | Google DeepMind | 1514 | −27 | $1.00 |
| 3 | gemini-omni-flash | Google DeepMind | 1511 | −30 | $1.00 |
| 4 | Kling 4.0 | Kuaishou | 1505 | −36 | $1.54 |
| 5 | Grok Imagine Video 1.5 | xAI | 1487 | −54 | $0.96 |
| 6 | Seedance 2.5 (720p) | ByteDance | 1487 | −54 | $2.31 |
| 7 | Seedance 2.0 (720p) | ByteDance | 1480 | −61 | $1.66 |
| 8 | Wan 3.0 | Alibaba | 1476 | −65 | $2.00 |
| 9 | Muse Video | — | 1458 | −83 | n/a |
| 10 | SkyReels V4 | Skywork | 1458 | −83 | $1.20 |
| 11 | MiniMax H3 | MiniMax | 1456 | −85 | $0.80 |
| 12 | FLUX 3 Video | Black Forest Labs | 1456 | −85 | $0.85 |
| 13 | HappyHorse 1.0 | Alibaba-ATH | 1428 | −113 | $1.40 |
| 14 | Sora 2 Pro ⚫ | OpenAI | 1368 | −173 | $0.80 |
| 15 | Veo 3.1 (audio) | Google DeepMind | 1364 | −177 | $3.20 |

**Just outside this table:** Sand.ai's **MAGI-2** (480B MoE, released 25 Nov 2026) reports **1150.3** on Artificial Analysis Video Arena v2.1 — a different scale and vote pool, so it does not belong in the column above. On its own board that is +151.8 over the August preview; the company claims #1 overall and #1 on image-to-video. Treat those as directional until independent votes accumulate.

**Read this carefully.** A 36-point gap (Kling 4.0 → Gemini) is a real but modest difference in crowd preference; a 177-point gap (Veo 3.1 → Gemini) is a different era of output. But Veo 3.1 at $3.20 a clip still wins when the brief is "a 6-second shot with two lines of dialogue, delivered clean" — preference Elo does not score reliability.

---

## 3. Capability matrix

| Model | Length | Resolution | Audio | Refs / keyframes | Multi-shot | Prompt-based edit | Watermark-free paid |
|---|---|---|---|---|---|---|---|
| Gemini Omni 1.2 Flash | 3–15 s | 360p–4K, 24 fps | ✅ | 6 image refs | — | ✅ edit + extend | ✅ |
| Kling 4.0 | 3–30 s | 720p–4K, 21:9 | ✅ stereo | 15 assets / 10 keyframes | ✅ | ✅ (up to 5 clips) | ✅ |
| Grok Imagine 1.5 | 1–15 s | 480p–1080p | ✅ lip-sync | 14 img / 3 voice / 4 keyframes | ❌ | ✅ (720p only) | ✅ |
| Seedance 2.5 | 4–30 s | up to 4K | ✅ | 30 images + video/audio refs | ✅ up to 6 cuts | ✅ + extend | ✅ |
| Wan 3.0 | 2–30 s | 480p / 720p / 1080p | ✅ dialogue + BGM + SFX | 10 img / 5 vid / 5 audio / docs | ✅ | ✅ + extend | ✅ |
| MAGI-2 | 4–30 s | 1080p, 25 fps | ✅ dialogue + foley + music | 10 img / 5 vid / 5 audio | ✅ timeline cuts | ✅ | ✅ |
| MiniMax H3 | 4–15 s | 768p → 2K | ✅ stereo | image refs | partial | — | ✅ |
| Veo 3.1 | 4/6/8 s (+extend) | 720p–4K, 24 fps | ✅ | first/last frame + 3 refs | ❌ | extend only | ✅ |
| Runway Gen-4.5 | 2–10 s | 720p (4K upscale) | ❌ | first/last frame, motion brush | ❌ | Aleph-style edits | ✅ |
| Seedance 2.0 | 4–15 s | up to 4K | ✅ | image refs | ✅ | ✅ | ✅ |
| LTX-2.5 (open) | multi-shot | up to 4K | ✅ sync | image refs | ✅ | — | n/a |
| Wan 2.2 (open) | ~5 s | 720p | ❌ | first/last frame | ❌ | — | n/a |

Legend: ✅ yes · ❌ no · — not documented. Sources: vendor docs, Nov–Dec 2026.

---

## 4. Cost per usable clip

The number that matters is not `$/second`. It is `$/keeper`:

```
cost per keeper = $/s × clip length × average takes per keeper
```

Average takes per keeper in real ad/social work: **2.5–4**. Use 2.5 as the optimistic case.

| Model | List $/s | 10 s list | Per keeper @2.5 takes | Notes |
|---|---:|---:|---:|---|
| MAGI-2 (1080p) | ~$0.07 | $0.70 | **$1.75** | ¥0.5/s official → 30 s ≈ ¥15 (~$2.10); cheapest 1080p with sound |
| MiniMax H3 (768p) | $0.08 | $0.80 | **$2.00** | Cheapest credible output; open weights for self-host |
| Luma Ray 3.14 | $0.09 | $0.90 | $2.25 | Silent, 16-bit HDR, 10 s cap |
| Gemini Omni 1.2 Flash | ~$0.07–0.10 | $0.70–1.00 | $1.75–2.50 | Fastest frontier tier; 15 s cap |
| Runway Gen-4.5 | $0.12 | $1.20 | $3.00 | Silent; you pay separately for sound |
| Wan 3.0 (1080p) | $0.20 | $2.00 | $5.00 | $0.05/s at 480p if you can draft low |
| Kling 4.0 | ~$0.21 | $2.10 | $5.25 | 30 s shots amortise retries better |
| Grok Imagine 1.5 | $0.14–0.25 | $1.40–2.50 | $3.50–6.25 | 720p $0.14/s, 1080p $0.25/s; social-first |
| FLUX 3 Video | $0.24 | $2.40 | $6.00 | Strong stills heritage |
| Veo 3.1 standard | $0.40 | $4.00 | $10.00 | 8 s cap → a 10 s beat needs two clips |
| Seedance 2.5 (720p) | $0.47 | $4.70 | $11.75 | Price of reference fidelity + 30 s takes |
| Seedance 2.5 (1080p) | ~$1.16 | $11.60 | $29.00 | Only for hero shots |

> Where the money actually goes: at 3 takes and 1080p, a 30-second finished ad costs roughly **$45–90** in generation on Kling 4.0 or Seedance 2.5, against **$300+** on 2025-era pricing. The same ad on a $15/month credit plan is not cheaper — it is just billed before you know the take count.

If you want to sanity-check these numbers before opening five vendor accounts, a browser workspace such as [SentenceVideo](https://sentencevideo.com) bills the same class of models from one balance — enough to run the six-prompt test in §9 without a procurement cycle.

---

## 5. Open weights: what runs on your GPU

| Model | Params | Licence | Comfortable | Minimum (offload/quant) | Best at |
|---|---|---:|---|---|---|
| Wan 2.2 TI2V-5B | 5B | Apache-2.0 | 16–24 GB | 8–12 GB | 720p short shots, LoRA-friendly |
| Wan 2.2 A14B | 27B MoE / 14B active | Apache-2.0 | 24 GB fp8 | 12–16 GB GGUF | Best all-round open quality |
| LTX-2.5 | 22B DiT | Community, free <$10M rev | 32 GB | 24 GB fp8 / fp4 | Audio + 4K multi-shot, realtime-ish |
| HunyuanVideo 1.5 | 8.3B | Community, no EU/UK/KR | 24 GB | ~14 GB offload | Cinematic text-to-video |
| MiniMax H3 | 33B omni | Community, no US/EU/UK/KR | 48 GB+ | ~11 GB via Wan2GP | Audio + video in one model |
| LongCat-Video | 13.6B | MIT | 24 GB+ | — | Minute-long 720p @30fps |
| FramePack | ~13B | Open weights | 12 GB | **6 GB** | 60 s image-to-video |
| Mochi 1 | 10B | Apache-2.0 | 24 GB+ | 20 GB | Motion realism |
| CogVideoX-5B | 5B | Custom | 16 GB | 12 GB | Legacy, huge LoRA ecosystem |
| SkyReels V3 | 1.3B / 14B | Open weights | 24 GB | 12 GB (1.3B) | Long clips by chaining |
| MAGI-2 Preview | 114B MoE / 6B active | **Apache-2.0** | Multi-GPU | ~307 GB weights | Joint audio-video at open weights |

### Open-weight licences, in one paragraph

**Apache-2.0 / MIT** (Wan 2.2, Mochi 1, LongCat-Video, MAGI-2 Preview): use commercially, no revenue cap, no region lock. **Community licences** (LTX-2.x, HunyuanVideo 1.5, MiniMax H3): free to download and run, but LTX caps free commercial use at $10M annual revenue, and Hunyuan/H3 exclude the EU, UK and South Korea — H3 also excludes the US. Those exclusions are about *where you are*, not where the video is shown. Read the licence file, not the model card summary.

---

## 6. Strengths and weaknesses, plainly

| Model | Genuinely good at | Falls apart on |
|---|---|---|
| **Gemini Omni 1.2 Flash** | Prompt adherence, clean 1080p, dialogue that lands, 15 s, speed | Long-form continuity; 4K; fine-grained camera UI |
| **Kling 4.0** | 30 s takes, motion-heavy subjects, Asian faces/skin, 10 keyframes, price/length ratio | API pricing still unsettled; HDR "coming soon"; data residency |
| **Seedance 2.5** | Reference fidelity (30 images), multi-shot, prompt-based edit + extend, 4K | Cost at 1080p; over-stylised motion; queue times |
| **MAGI-2** | 30 s 1080p with native dialogue/foley/music at ¥0.5/s, 20 multimodal refs, timeline cuts, runs on domestic Chinese silicon | 480B weights still closed (only the 114B preview is Apache-2.0); 1080p ceiling; independent votes still thin |
| **Wan 3.0** | Document/slide → video, multilingual dialogue, 20 multimodal refs, $0.05/s floor | No open weights, no free tier, 1080p cap |
| **MiniMax H3** | Cost, stereo audio, open weights, surprisingly good at 768p | 15 s cap, 768p native, licence excludes major markets |
| **Veo 3.1** | Directed camera grammar, first/last-frame control, audio reliability, 4K | Price ($0.40/s), 8 s cap, mid-table preference score, Gemini API preview retired |
| **Runway Gen-4.5** | Camera control, motion brush, editing workspace, iteration speed | Silent output, 720p base, short clips, credit burn |
| **Grok Imagine 1.5** | Speed, meme/social energy, cheap iteration | Consistency, fine detail, brand safety |
| **Open Wan 2.2** | Licence, LoRA ecosystem, control, zero marginal cost | No audio, 5 s clips, needs a GPU and patience |

---

## 7. Choosing, in four questions

```mermaid
flowchart TD
    A[What is the deliverable?] --> B{Needs sync sound?}
    B -->|No| C{Budget per clip < $1?}
    C -->|Yes| D[Runway Gen-4.5 / Luma Ray 3<br/>or local Wan 2.2]
    C -->|No| E[Kling 4.0 for 30s takes<br/>Seedance 2.5 for refs]
    B -->|Yes| F{Length > 15s?}
    F -->|No| G{Volume?}
    G -->|High| H[MiniMax H3<br/>~$0.80 per 10s]
    G -->|Low, hero shots| I[Gemini Omni 1.2 Flash<br/>or Veo 3.1 for dialogue]
    F -->|Yes| J[Kling 4.0 / Seedance 2.5 / Wan 3.0<br/>30s single pass]
    A --> K{Must run offline?}
    K -->|Yes| L{VRAM}
    L -->|6-12 GB| M[Wan 2.2 5B / FramePack]
    L -->|24 GB+| N[Wan 2.2 A14B<br/>LTX-2.5 for audio]
```

### Use-case picks

| Job | Pick | Second choice |
|---|---|---|
| UGC-style ad, 15 s, one actor | Gemini Omni 1.2 Flash | Kling 4.0 |
| Product hero, 30 s, 5 shots | Seedance 2.5 | Kling 4.0 |
| Fashion try-on / e-commerce motion | Kling 4.0 | Seedance 2.5 with 30 refs |
| Dialogue scene, lip-sync | Veo 3.1 | Wan 3.0 |
| Music video, stylised | Runway Gen-4.5 + Krea | Grok Imagine 1.5 |
| Explainer from a PDF deck | Wan 3.0 | — |
| Local, unlimited iteration | Wan 2.2 A14B | LTX-2.5 |
| Batch 500 clips/month | MiniMax H3 | Gemini Omni Flash |
| 30 s spot with dialogue, tight budget | MAGI-2 | Kling 4.0 |

---

## 8. Migrating off Sora 2

Sora's app closed 2026-04-26; the API followed 2026-09-24. If a workflow still calls it, map by capability:

| Sora 2 strength | Replacement | Notes |
|---|---|---|
| Narrative, multi-beat clips | Seedance 2.5 | Closest thing to a director's timeline in one model |
| Physical realism | Wan 3.0 / Gemini Omni 1.2 Flash | Both beat Sora 2 on the arena now |
| Remix / video-to-video | Runway Gen-4.5, Kling 4.0 edit | Kling accepts up to 5 input clips |
| Cheap ideation | Grok Imagine 1.5, MiniMax H3 | $0.80–1.00 per clip |
| Native dialogue | Veo 3.1, Wan 3.0 | Still the most reliable delivery |

---

## 9. Run your own eval in 40 minutes

Leaderboards pick your shortlist; your brief picks the winner.

1. **Write 6 prompts** that mirror real work: one product hero, one person speaking, one fast action, one text-in-frame, one logo, one 30 s multi-shot.
2. **Generate 3 seeds each** on 2–3 models, same aspect ratio and duration. Do not upscale.
3. **Score blind, 1–5**, on: prompt adherence · motion physics · identity consistency · text/logo accuracy · audio sync · usability without a re-roll.
4. **Compute cost per keeper**, not per clip: `(sum of spend) / (clips you would actually ship)`.
5. **Re-test monthly.** Four of the top eight models changed materially between September and December 2026.

A reusable scoring sheet and prompt set: [`assets/`](assets/) — bring your own clips, the sheet is model-agnostic.

---

## 10. Sources

- [Arena AI — Text-to-Video leaderboard](https://arena.ai/leaderboard/text-to-video) (checked 2026-12-01)
- [TrustTheBench — video benchmarks & $/min](https://www.trustthebench.com/video) (refreshed 2026-12-02)
- [Google Cloud — Veo 3.1 model card](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/models/veo/3-1-generate-preview)
- [Alibaba Cloud — Wan 3.0 video generation guide](https://www.alibabacloud.com/help/en/model-studio/wan3-video-generation-guide)
- [Volcengine Ark — Seedance 2.5 pricing](https://www.volcengine.com/docs/82379/1099320)
- [Sand.ai — MAGI-2 technical release](https://sand.ai/blog/magi-2) and launch pricing (~¥0.5/s, 2026-11-25); preview weights: `sand-ai/MAGI-2-preview` on Hugging Face
- Kling AI developer pricing page (checked 2026-10-05), Runway pricing page (2026-11), MiniMax H3 model card (2026-08)
- Licence texts: Wan 2.2 (Apache-2.0), LTX-2.5 Community, HunyuanVideo 1.5, MiniMax H3 Community, LongCat-Video (MIT)

*Corrections welcome — open a PR with the vendor URL. See [CONTRIBUTING.md](CONTRIBUTING.md).*
