<div align="center">

# FAQ — The questions people actually search

**Short, dated answers to the twelve things everyone asks about AI video in 2026. Each answer links to the long version.**

[English](FAQ.md) · [简体中文](FAQ.zh-CN.md)

*Snapshot 2026-12-05*

</div>

---

### 1. What is the best AI video model right now?

There is no single best — there is a best for a shot. As of December 2026 the blind-preference leader is **Gemini Omni 1.2 Flash** (1541 Elo on Arena AI), the best long-take models are **Kling 4.0** or **Seedance 2.5** (30 seconds in one pass), and the best value is **MAGI-2**: ¥0.5/second (~$0.07) for 1080p with native dialogue and foley.

Full ranking, including where Veo 3.1 and Runway actually win: [BENCHMARKS §2](BENCHMARKS.md#2-leaderboard-snapshot) · Use-case picks: [§7](BENCHMARKS.md#7-choosing-in-four-questions).

---

### 2. Is Sora still available?

No. OpenAI closed the Sora consumer app on **26 April 2026** and shut down the Sora 2 API on **24 September 2026**. Its 1368 Elo stays frozen on the arena as a historical reference. If a tutorial still tells you to call the Sora API, it is at least three months out of date.

What to use instead, by capability: [BENCHMARKS §8](BENCHMARKS.md#8-migrating-off-sora-2).

---

### 3. Can I run Kling, Veo or Seedance locally?

No. None of them ship weights. Kling 4.0, Veo 3.1, Seedance 2.5, Gemini Omni and Runway are API- or app-only. The same is true of **Wan 2.5 / 2.6 / 3.0** — Wan open-sourced up to 2.2 and stopped there.

What you *can* download: [README §Open-weight models](README.md#open-weight-models) · VRAM requirements: [BENCHMARKS §5](BENCHMARKS.md#5-open-weights-what-runs-on-your-gpu).

---

### 4. Which open-source video model should I start with?

- **24 GB+ GPU:** Wan 2.2 A14B (Apache-2.0, no restrictions, huge LoRA ecosystem).
- **12–16 GB:** Wan 2.2 TI2V-5B, or HunyuanVideo 1.5 with offload.
- **8 GB or less:** FramePack (6 GB, 60-second image-to-video) or Wan 2.2 5B quantized.
- **Need audio in the same model:** LTX-2.5 (22B, 24–32 GB) or MiniMax H3 (regional licence limits).

Read the licence before commercial work — two of those are not Apache/MIT: [BENCHMARKS §5](BENCHMARKS.md#open-weight-licences-in-one-paragraph).

---

### 5. How much does a 10-second AI video cost?

List prices run from **$0.70** (MAGI-2, 1080p with audio) to **$11.60** (Seedance 2.5, 1080p). But you rarely ship the first take. At 2.5 attempts per keeper the real range is **$1.75 to $29** per usable clip.

The full table, plus why subscription plans hide this: [BENCHMARKS §4](BENCHMARKS.md#4-cost-per-usable-clip).

---

### 6. Why do my AI videos look AI-generated?

Three usual causes, in order of impact:

1. **No specific light source.** "Cinematic lighting" gives mush; "soft window key from camera left, 3200K" gives shadows that behave.
2. **No lens or format.** Naming a focal length and film stock changes texture more than any adjective.
3. **Too much in one shot.** One action per clip; everything else is the model improvising.

The six-slot prompt formula that fixes all three: [PROMPT_GUIDE §1](PROMPT_GUIDE.md#1-the-six-slot-formula) · Failure/fix table: [§9](PROMPT_GUIDE.md#9-failure-modes-and-fixes).

---

### 7. How do I keep the same character across shots?

You need references, not adjectives. Three to five clean angles of the face, one wardrobe reference, one location reference — then *assign roles in the prompt* rather than describing the person again:

> "Use image 1 as the face and hair, image 2 as the jacket, image 3 as the backdrop."

Kling 4.0 takes 15 assets, Seedance 2.5 takes 30 images plus video/audio refs, Gemini Omni takes 6. Per-model syntax: [PROMPT_GUIDE §6](PROMPT_GUIDE.md#6-model-specific-recipes).

---

### 8. Can these models generate audio and dialogue?

Yes, and it is now the default on every frontier model. Quality splits sharply though: **ambience and SFX are reliable**, **dialogue is usable**, **voice identity across shots is not** — the same character will not sound like the same person without a voice-clone pass.

How to prompt sound as a list rather than an adjective: [PROMPT_GUIDE §4](PROMPT_GUIDE.md#4-sound-prompting).

---

### 9. Text-to-video or image-to-video — which should I use?

Start from an image when composition matters (product, fashion, packaging, a specific face). Start from text when motion matters more than framing. Image-to-video also removes an entire class of drift, because frame one is already correct.

Most professional workflows are: still frame → 5-second draft → full-length generation. [PROMPT_GUIDE §8](PROMPT_GUIDE.md#8-the-iteration-ladder).

---

### 10. Do I need a GPU?

Not for hosted models — everything runs in the cloud. You need a GPU only for open weights: 6 GB is the floor (FramePack), 24 GB is comfortable (Wan 2.2 A14B fp8), 32 GB+ if you want LTX-2.5 with audio at 4K.

If you would rather not manage keys, quotas and five vendor dashboards, a browser workspace that fronts several models is the pragmatic middle: [SentenceVideo](https://sentencevideo.com) runs Seedance 2.5 for video and 4K renders, with GPT Image 2 and Nano Banana for stills, all on one credit balance. Same prompts as this guide — nothing to install.

---

### 11. Can I use the output commercially?

Usually yes on paid tiers, but the details differ in three places:

- **Model licence** (open weights): Apache-2.0 and MIT are clean; LTX caps free commercial use at $10M revenue; Hunyuan and H3 exclude whole regions.
- **Platform terms** (hosted): free tiers often forbid commercial use or add watermarks.
- **Content rights** (yours): a generated face still needs consent if it resembles a real person; some markets require AI disclosure.

Licence summary: [BENCHMARKS §5](BENCHMARKS.md#open-weight-licences-in-one-paragraph).

---

### 12. How long can one clip be, and what resolution should I pick?

Single-pass limits in 2026: **30 s** (Kling 4.0, Seedance 2.5, Wan 3.0, MAGI-2), **15 s** (Gemini Omni, MiniMax H3, Grok), **10 s** (Runway Gen-4.5, Luma), **8 s** (Veo 3.1, extendable).

On resolution: generate at **720p** to iterate, **1080p** for delivery, **4K** only for a hero shot or a crop-in. Most 4K outputs are upscales, and 4K costs roughly 1.6× the 1080p rate on Seedance — you are paying for pixels the platform will compress anyway.

Matrix: [BENCHMARKS §3](BENCHMARKS.md#3-capability-matrix).

---

## Still stuck?

- Pick a model: [BENCHMARKS §7](BENCHMARKS.md#7-choosing-in-four-questions)
- Fix a prompt: [PROMPT_GUIDE §9](PROMPT_GUIDE.md#9-failure-modes-and-fixes)
- Add a model to this list: [CONTRIBUTING.md](CONTRIBUTING.md)

*Corrections with a vendor link are merged fastest. See [CONTRIBUTING.md](CONTRIBUTING.md).*
