<div align="center">

# Contributing

**This list is only useful if it stays correct. Corrections are worth more than additions.**

[English](CONTRIBUTING.md) · [简体中文](CONTRIBUTING.zh-CN.md)

</div>

---

## What we accept

| Type | Example | Likely outcome |
|---|---|---|
| **Correction** with a source | "Kling 4.0 max duration is 30 s, not 15 s — [vendor docs]" | Fast merge |
| **New model** with docs + licence | A 2027 release with an API or weights | Merge after verification |
| **Price update** with a dated link | "Seedance 2.5 1080p is $1.16/s on fal as of 2026-12-01" | Fast merge |
| **New prompt template** that you've actually run | A shot you shipped, with the model named | Merge if it's specific |
| **Benchmark** with methodology | Your own blind test, prompts included | Merge as a linked section |
| **Opinion post / YouTube link** | "This tool is amazing" | Closed |
| **Affiliate or referral link** | Any URL with a tracking parameter | Closed, no discussion |
| **Undisclosed sponsorship** | Paid placement presented as merit | Closed, contributor blocked |

We do not list: piracy tools, watermark removers for other people's content, face-swap apps targeting real people without consent, or anything that clones a living person's likeness.

---

## Rules that keep this list honest

1. **Every factual claim needs a source and a date.** Vendor docs first, reputable press second, another awesome-list never.
2. **No superlatives without a number.** "The best" is not a claim; "1541 Elo on Arena AI, 2026-12-01" is.
3. **State the trade-off.** Every model row should make a reader say "so it's good at X but bad at Y" — if it doesn't, it's marketing.
4. **Disclose your interest.** Working for a vendor? Say so in the PR body. We list competitors with equal detail, so there is no need to hide it.
5. **Prices are snapshots, not promises.** Add the check date. Never write "current price".

---

## Adding a model

Append one row to the right table in `README.md` (and the Chinese mirror), using this order:

```
| **Model name** | Lab | 30 s | 4K | ✅ | 1487 | 🔵🟣 |
```

Then add a matching capability row in `BENCHMARKS.md` and, if it is a serious contender, a pros/cons row.

**Definition of done:**

- [ ] Official model page or API docs linked (in the PR body, not necessarily in the table)
- [ ] Max duration and max resolution in the units the vendor uses
- [ ] Native audio: yes/no — "audio via separate model" does not count
- [ ] Licence named if weights are available; region exclusions called out
- [ ] Elo only if the model appears on the arena; otherwise `—` (do not estimate)
- [ ] Access icons accurate: 🟢 open weights · 🔵 API · 🟣 consumer app · ⚫ retired
- [ ] Chinese file updated in the same PR

---

## Adding a prompt template

Templates must be **runnable as written**. That means:

- No `{placeholder}` left unexplained — list what each one expects.
- One shot per template. Multi-shot only for models that support it, and then numbered.
- Camera, light and audio slots filled. "Cinematic" alone is rejected.
- If you claim it works better on a specific model, name the model and version.
- Include one line on what you'd change for a 9:16 cut.

Format:

````markdown
**21 · Short title**
```
[prompt body]
```
*Tested on: {model + version}, {date}. Change for 9:16: {one line}.*
````

---

## PR format

Branch: `add/<model-slug>`, `fix/<what>`, `docs/<what>`, `prompt/<slug>`

Title follows Conventional Commits:

```
feat(models): add Wan 3.0
fix(benchmarks): correct Kling 4.0 max duration to 30s
docs(prompt): add match-cut template
chore(prices): refresh December price index
```

PR body template:

```markdown
## What changed
- Added Wan 3.0 to the frontier table
- Added capability row + pros/cons

## Source
https://www.alibabacloud.com/help/en/model-studio/wan3-video-generation-guide
Checked: 2026-12-05

## Disclosure
I work at {vendor} / I have no affiliation.

## Checklist
- [x] EN + ZH updated
- [x] No affiliate links
- [x] Numbers dated
```

---

## Style guide

- **Voice:** direct, specific, unexcited. Write like an engineer briefing a colleague, not a launch post.
- **No emoji in body text** except the access legend and table status marks.
- **Units:** seconds for duration, pixels or `720p/1080p/4K` for resolution, USD per second when comparing cost.
- **Model names:** as the vendor writes them (`Kling 4.0`, `Seedance 2.5`, `Gemini Omni 1.2 Flash`). No invented abbreviations.
- **Tables over prose** for anything with three or more attributes.
- **Chinese mirror:** translate meaning, not words. Keep English model names and camera terms in parentheses on first use — Chinese-speaking users search both.

---

## Review

- Corrections: usually within 48 hours.
- New models: within a week, because we verify docs and licence text first.
- If a PR sits longer than a week, ping it — that is a process failure, not a rejection.

## Licence of contributions

By submitting a PR you agree your contribution is licensed under [MIT](LICENSE), same as the repo.
