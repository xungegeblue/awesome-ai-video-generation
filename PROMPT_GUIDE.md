<div align="center">

# The Prompt Guide — Camera, Light, and Control

**A working playbook for 2026 video models: the vocabulary they respond to, the templates that survive, and the fixes when they don't.**

[English](PROMPT_GUIDE.md) · [简体中文](PROMPT_GUIDE.zh-CN.md)

</div>

---

## 0. The mental model

A video model does not read your prompt like a brief. It reads it like a **shot list compressed into one paragraph**: who is in frame, what moves, where the camera is, what the light does, and what it should sound like. Every clause you add is a constraint. Every clause you leave out is a decision the model makes for you — usually a generic one.

Three consequences:

- **Specificity beats poetry.** "Melancholy" is a mood; "low-key side light, 85mm, slow push-in" is a shot.
- **One shot per generation.** If your prompt describes four shots, you get four half-shots crammed into eight seconds. Use multi-shot syntax only on models that advertise it (Kling 4.0, Seedance 2.5, Wan 3.0, LTX-2.5).
- **The last 20% is negative prompting.** Most "bad" outputs are the model adding something you didn't ask for: subtitles, a logo, a second person, a camera move.

---

## 1. The six-slot formula

Every reliable prompt in this guide fills the same six slots, in this order.

```
[SUBJECT + WARDROBE/PROP]  +  [ACTION, one beat]  +  [SETTING + TIME]  +
[CAMERA: shot size + angle + movement + lens]  +  [LIGHT + COLOR]  +  [STYLE + AUDIO]
```

| Slot | What to write | Bad | Good |
|---|---|---|---|
| Subject | Age, build, wardrobe, one distinguishing detail | "a woman" | "a woman in her early 30s, cropped denim jacket, silver hoop earrings" |
| Action | One physical beat with a start and end | "she looks happy" | "she lifts the cup, takes a sip, sets it down" |
| Setting | Place, surface, background depth, time of day | "a café" | "a narrow café window seat, rain on the glass, blurred street behind" |
| Camera | Shot size + height + move + lens | "cinematic camera" | "medium close-up, eye level, slow 15 cm push-in, 50mm" |
| Light | Source, direction, quality, color temp | "nice lighting" | "soft window key from camera left, warm 3200K, faint rim from the street" |
| Style/audio | Film stock, grade, sound | "beautiful" | "Kodak Portra palette, fine grain; room tone, cup on saucer, no music" |

**Example, assembled:**

> A woman in her early 30s, cropped denim jacket, sits at a narrow café window seat with rain on the glass. She lifts a white cup, sips, and sets it down without looking away from the street. Medium close-up, eye level, slow 15 cm push-in, 50mm. Soft window key from camera left, warm 3200K, faint cool rim from the street. Kodak Portra palette, fine grain. Audio: room tone, ceramic on saucer, distant traffic, no music.

That is 78 words. It will beat a 300-word poem on every model in this repo.

---

## 2. Camera vocabulary

Models were trained on shot descriptions written by filmmakers. Use the real terms.

### Shot size

| Term | Framing | Use for |
|---|---|---|
| Extreme wide / establishing | Subject tiny, environment dominant | Place, scale, opening |
| Wide / full shot | Full body, headroom | Wardrobe, blocking, dance |
| Medium wide / cowboy | Mid-thigh up | Action with hands |
| Medium | Waist up | Conversation, product in hand |
| Medium close-up | Chest up | Emotion + context |
| Close-up | Face fills frame | Reaction, dialogue |
| Extreme close-up / macro | Eye, lip, texture | Tension, product detail |
| Insert | Object only | Label, button, pour |

### Angle and height

`eye level` · `low angle (hero)` · `high angle (vulnerable)` · `top-down / overhead` · `worm's-eye` · `Dutch angle / canted` · `over-the-shoulder` · `POV` · `profile / side-on` · `behind-the-back`

### Movement

| Move | Phrase to use | Effect |
|---|---|---|
| Push-in | "slow dolly-in, 20 cm over 4 seconds" | Focus, intensity |
| Pull-back | "dolly-out to reveal the room" | Context, ending |
| Pan | "pan left to follow her hand" | Reveal, connect |
| Whip pan | "fast whip pan right, motion blur" | Energy, transition |
| Tilt | "tilt up from shoes to face" | Status, reveal |
| Truck | "truck right, parallel to the counter" | Geography |
| Pedestal / crane | "crane up and back" | Scale, finale |
| Arc / orbit | "30° arc around the subject, subject centred" | Product, hero |
| 360 orbit | "full 360 orbit, constant radius" | Showcase (needs refs) |
| Handheld follow | "handheld, slight breathing, follows behind" | Documentary, UGC |
| Steadicam | "smooth Steadicam walk-through" | Real estate, corridors |
| Snorricam | "camera locked to the chest, background swings" | Panic, subjective |
| FPV drone | "FPV drone dives through the window" | Spectacle |
| Crash zoom | "crash zoom into the label" | Comedy, impact |
| Rack focus | "rack focus from cup to her eyes" | Direct attention |
| Locked-off | "static camera, no movement" | Control, lip-sync |

**Rules that hold across models:**

- Quantify the move: *how far, how fast, over what duration*. "Slow push-in" is vague; "15 cm over 4 seconds" is a shot.
- State the subject's relationship to frame: "subject stays frame-left", "centred, symmetrical".
- If you don't want a move, write `static camera, locked-off tripod` — otherwise the model invents one.
- Combine at most **two** moves. Three moves in eight seconds reads as a glitch.

### Lens and format

`14mm ultra-wide` · `24mm` · `35mm documentary` · `50mm natural` · `85mm portrait, compressed background` · `135mm long lens` · `anamorphic 2.39:1 with oval bokeh and horizontal flares` · `tilt-shift miniature` · `probe lens, macro` · `split diopter` · `deep focus` · `shallow depth of field, f/1.8`

Frame rate language: `slow motion 120 fps`, `real-time`, `timelapse`, `speed ramp from 24 to 120 fps`.

---

## 3. Light and color

Light is the single biggest quality differentiator between a prompt that looks AI-generated and one that looks shot.

| Category | Phrases |
|---|---|
| **Time of day** | golden hour, blue hour, overcast noon, hard midday sun, dusk with practicals on, pre-dawn haze |
| **Direction** | key from camera left / right, backlit, side-lit 90°, top light, underlight, rim light from behind |
| **Quality** | soft diffused window light, hard single-source shadow, bounced fill, book light, bare bulb |
| **Style** | Rembrandt (triangle on cheek), chiaroscuro, low-key 80% shadow, high-key beauty, split lighting |
| **Color** | warm 3200K tungsten, cool 5600K daylight, mixed color temperature (warm interior / cool exterior), sodium-vapour orange, neon cyan+magenta, fluorescent green |
| **Atmosphere** | visible haze, dust motes in the beam, volumetric god rays, smoke, steam, rain on glass, lens flare, anamorphic streak |
| **Grade** | Kodak Portra 400 palette, Kodachrome, bleach bypass, teal-and-orange (use sparingly), desaturated Nordic, high-contrast monochrome |

Two habits worth keeping:

1. **Name the source, not the vibe.** "A single bare bulb above the table" gives reproducible shadows; "moody lighting" gives mush.
2. **Pick one palette and hold it.** Two color schemes in one prompt = the model picks neither.

---

## 4. Sound prompting

Native audio is standard in 2026, but it is prompted differently from picture: it wants a **list**, not adjectives.

```
Audio: diegetic only — room tone, footsteps on concrete, a chair dragging,
muffled voices through a wall. No music. No subtitles.
```

| Want | Write |
|---|---|
| Dialogue | `She says, in a low, tired voice: "You're late."` — quotes, speaker, delivery |
| Lip-sync | `Close-up, static camera, speaking directly to lens, natural mouth movement` (static camera protects sync) |
| Ambience | `quiet apartment room tone, fridge hum, distant traffic` |
| SFX | `ceramic clink, steam hiss, single door click` |
| Music | `sparse piano, slow tempo, low in the mix` — or `no music` |
| Silence | `no audio, silent clip` (then add sound in the edit) |

**Caveats.** Voice identity is still the weakest link: the same character across shots will not sound like the same person without a voice-clone pass. Music generation inside video models is serviceable but generic; for anything with a brand, score it separately.

---

## 5. Negative prompting

Most models accept a negative field; some only honour negations inside the prompt. Either way, keep it short and concrete — 6–10 items, not 30.

```
no text, no subtitles, no captions, no watermark, no logo,
no extra fingers, no duplicate limbs, no deformed hands,
no jump cuts, no camera shake, no speed ramping
```

Add only what you actually saw fail. A bloated negative list flattens motion and detail.

---

## 6. Model-specific recipes

### Gemini Omni 1.2 Flash / Veo 3.1

Google's models reward **structured natural language** and punish ambiguity. Paragraph form, one shot, explicit audio.

```
A medium close-up of a ceramicist's hands shaping a bowl on a wheel, clay
slurry running between her fingers. Static camera, 85mm, shallow depth of
field. Soft north-facing window light from camera right, cool 5600K, dust
in the air. Documentary style, fine grain.
Audio: wheel hum, wet clay, quiet breathing. No music, no voiceover.
No text overlays.
```

- Put duration and aspect in the UI, not the prompt.
- For dialogue, quote the line and describe delivery; keep the camera static.
- Use `first frame` / `last frame` when you have both — it removes an entire class of drift.

### Kling 4.0

Kling handles **long, structured prompts** (up to ~8k tokens) and explicit multi-shot blocks. Number the shots.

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

- Use **Omni Reference** for character/scene consistency: upload 3–5 clean angles, refer to them as "the woman in reference image 1".
- Keyframes: describe what changes *between* keyframes, not what each frame looks like.
- 30 s shots drift at the end — plan the emotional beat for seconds 20–30.

### Seedance 2.5

Reference-driven. The prompt should **assign roles to references** rather than describe them again.

```
Use image 1 as the model's face and hair, image 2 as the jacket, image 3 as
the studio backdrop. The model walks three steps toward camera, turns her
head to camera left, and smiles. Medium shot, eye level, slow push-in, 50mm.
Soft beauty-dish key from camera left, gentle fill, clean white background.
Audio: quiet studio room tone, heel clicks on concrete.
```

- Up to 30 image refs + video/audio refs — but 3–6 well-chosen refs beat 30 noisy ones.
- For edits: `Change only the jacket colour to olive. Keep face, hair, lighting, camera move and background unchanged.`
- For extension: `Continue from the last frame, same camera direction, same speed.`

### Wan 3.0

Accepts **documents and slides** as input, and takes multilingual dialogue well.

```
Using the attached deck as the visual source, animate a 20-second product
explainer: slide 2 pans in as a floating card, then transitions to slide 3
with a wipe. Camera: slow parallax, 35mm. Lighting: clean studio, soft top
light, subtle blue gradient background. Voiceover in Mandarin, warm female
voice, measured pace. Audio: light electronic bed, low.
```

- Multimodal refs: up to 10 images, 5 videos, 5 audio clips — state which is which.
- Native 30 fps output; ask for `30fps, smooth motion` if you see judder.

### Runway Gen-4.5

Split the work: **camera in the UI, content in the prompt**. If you write "camera pushes in" while the camera panel is set to static, you get a fight.

```
Content: a glass of iced espresso on a marble counter, condensation beading,
a hand enters frame and lifts it.
Look: soft morning light from a window at camera right, warm highlights,
shallow depth of field, 50mm.
Do not add: text, logos, extra hands.
```

- Use Motion Brush for one moving region instead of describing motion in words.
- Gen-4.5 is silent; write the sound design into your edit, not the prompt.
- Iterate at Gen-4 Turbo, finish at Gen-4.5 — same prompt, 60% cheaper.

### LTX-2.5 (local)

Audio and multi-shot in one pass, but short prompts work better than long ones.

```
Multi-shot: a cyclist rounds a corner (wide), then a close-up of the chain
and pedals, then a low angle as she stands on the pedals. Early morning,
low sun, long shadows. Audio: chain whir, wind, birds.
```

### MAGI-2

Built for long, scripted prompts (up to ~20k characters) with explicit timings, up to 20 references, and shot cuts you place on a timeline. Write it like a shot list for a 30-second take, not like a mood paragraph.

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

- **Timecode every cut.** "Cut at 14s" lands; "then we cut" does not.
- Up to 10 images + 5 videos + 5 audio clips — assign each a single role.
- Native audio is generated in the same pass; state `no music` if you will score it later.

---

## 7. Twenty paste-ready templates

Replace `{braces}`. Keep the structure; change the nouns.

### Product & commerce

**1 · Hero product, slow orbit**
```
A {product} on a {surface}, centred. Camera: 30-degree arc orbit, constant
radius, macro 100mm, shallow depth of field. Light: large softbox from camera
left, thin rim light from behind, subtle gradient {colour} backdrop. {Material}
texture visible, no dust. Static product, no hands. Audio: none.
```

**2 · 360 rotation sheet**
```
Full 360-degree orbit around a {product} on a turntable, constant speed,
constant radius, seamless loop, {colour} seamless background, even studio
lighting, soft shadow beneath. Product label sharp and readable. No camera
shake, no cuts.
```

**3 · Texture macro**
```
Extreme close-up of {cream/liquid/fabric} as it {spreads/pools/folds}.
Probe lens, 120 fps slow motion, raking side light to reveal texture,
{fragrance/serum} droplets catching highlights. Neutral palette. Audio: soft
viscous sound, no music.
```

**4 · Food pour**
```
Close-up, 120 fps: {sauce} pours over {dish}, steam rising, droplets on the
rim. Hard side light from camera right, deep shadows, dark wood surface.
85mm, shallow focus on the pour. Audio: sizzle, pour, no voice.
```

**5 · Fashion try-on walk**
```
A {model description} wearing {garment} walks three steps toward camera and
turns slightly to camera left. Medium full shot, eye level, gentle handheld
follow, 50mm. Soft overcast daylight, neutral background, fabric movement
visible. Consistent face and outfit throughout. Audio: room tone, footsteps.
```

**6 · Unboxing POV**
```
POV, top-down: hands open a {box}, lift out {product}, turn it to camera.
Static overhead camera, 35mm, soft window light from the left, clean {colour}
desk. Natural hand motion, realistic fingers. Audio: cardboard, tissue paper,
quiet room tone.
```

### People & performance

**7 · UGC selfie testimonial**
```
Selfie video, arm's length, slightly unsteady handheld. A {age} {gender} in a
{setting} talks directly to camera, natural expression, small head movements.
Front-facing phone camera look, 24mm, mild lens distortion, indoor mixed
lighting. They say: "{line}" Audio: room tone, slight echo. No music.
```

**8 · Interview close-up**
```
Medium close-up, eye level, static camera, 85mm, shallow depth of field. A
{person} speaks calmly to someone off camera left, occasional blink, subtle
head tilt. Soft key from camera left, cool fill, warm practical lamp in the
blurred background. Audio: quiet room, faint hum.
```

**9 · Emotional reaction**
```
Extreme close-up of {person}'s face, static camera, 135mm. They hold still,
eyes glisten, then a single tear moves. Low-key side light, deep shadow on
the far cheek, cool 4300K. No dialogue. Audio: breath, silence.
```

**10 · Dance / movement**
```
Full shot, locked-off wide, 35mm: a dancer performs {move} in a {space}.
Continuous single take, no cuts, fabric and hair follow the motion. Hard
top light, long shadow on the floor, {colour} backdrop. Audio: footsteps,
breath, no music.
```

### Place & atmosphere

**11 · Drone establishing**
```
FPV drone shot: rises from a {foreground} and pulls back to reveal {landscape}
at {time of day}. Smooth accelerating arc, 16mm wide, deep focus. {Weather},
{haze/clouds}, natural colour grade. Audio: wind, distant {sound}.
```

**12 · Real-estate walkthrough**
```
Steadicam walk-through: enters a {room} through a {door}, pans right across
{key feature}, continues to a window with {view}. Eye level, 24mm, smooth
constant speed, no cuts. Daylight balanced, warm interior practicals on.
Audio: footsteps, room ambience.
```

**13 · Rainy street, cinematic**
```
Wide, low angle: a {street} at night in heavy rain, neon signs reflecting on
wet asphalt, steam from a vent. Slow dolly-in, 35mm anamorphic, oval bokeh,
horizontal flares. Cyan and magenta practicals, deep shadows. Audio: rain,
tyres, distant chatter.
```

**14 · Golden-hour portrait**
```
Medium close-up, backlit by a low sun, 85mm, f/1.8. {Subject} turns their head
toward camera, hair rimmed with light, lens flare across the top of frame.
Warm 3000K, soft bounce fill from the front. Shallow focus, creamy background.
Audio: birds, light wind.
```

### Stylised & genre

**15 · Anime transformation**
```
Medium shot: {character} stands in {setting} as {effect} sweeps over them —
hair lifts, clothes shift, eyes glow. Camera holds static, then a 10-degree
arc. Cel-shaded 2D animation, bold line art, {palette} palette, speed lines
on impact. Audio: whoosh, energy hum.
```

**16 · Horror corridor**
```
Wide, symmetric one-point perspective down a {corridor}. A single flickering
fluorescent tube at the far end. Camera: very slow push-in, 24mm, static
otherwise. Cold green-grey grade, heavy shadow, visible haze. Something moves
at the edge of frame — never fully revealed. Audio: hum, drip, distant scrape.
```

**17 · Sports slow motion**
```
Low angle, 240 fps: {athlete} {action}, sweat and dust suspended, muscles
tense. Long lens 200mm, compressed background, hard side light, rim
separation. Shallow depth of field. Audio: impact, breath, crowd far away.
```

**18 · Pet portrait**
```
Close-up, eye level, static camera, 50mm: a {breed} {animal} tilts its head,
ears twitch, blinks slowly. Soft window light from camera left, warm interior
tones, blurred {background}. Natural fur detail, no anthropomorphism.
Audio: quiet room, collar tag.
```

### Multi-shot & transitions

**19 · 30-second three-shot ad**
```
Shot 1 (0-10s): Wide, {product} on a {surface} in {environment}, slow push-in,
35mm, {light}.
Shot 2 (10-20s): Macro, {detail action}, 100mm, raking light, 120 fps.
Shot 3 (20-30s): Medium, {person} uses the product and reacts, static camera,
50mm, {light}. Same palette and lens character in all shots.
Audio: {ambience}, {sfx}, no music.
```

**20 · Match-cut transition**
```
Shot 1: close-up of a {round object} filling frame, centred. Camera pushes in
until the frame is filled.
Shot 2: the same framing continues as a {different round object} — a match cut
on shape and position. Same lens, same lighting direction, same colour
temperature.
```

---

## 8. The iteration ladder

Do not spend a 30-second generation on an idea you have not tested in five.

| Step | Cost | What you're testing |
|---|---|---|
| 1. Still frame | 1 image | Composition, wardrobe, palette |
| 2. 5 s draft, 480–720p | cheapest tier | Motion direction, camera move |
| 3. 5 s at target res, 2 seeds | mid tier | Physics, identity, hands |
| 4. Full length | top tier | Pacing, ending, audio |
| 5. Extend / edit | per-shot | Fix the one bad beat, don't re-roll everything |

**Lock what works.** Keep the seed, the reference set and the prompt text in a note. The single biggest waste in AI video is re-rolling a shot you already solved because you didn't save the prompt.

If you would rather not juggle five API keys while iterating, the templates in §7 paste as-is into a browser workspace such as [SentenceVideo](https://sentencevideo.com) — same prompt grammar, one credit balance, no local setup.

---

## 9. Failure modes and fixes

| Symptom | Cause | Fix |
|---|---|---|
| Face changes between shots | No reference lock | Use 3–5 clean reference angles; name them in the prompt |
| Extra fingers / fused hands | Hands occupy too little frame | Keep hands out of frame, or go macro with one hand only |
| Text is garbled | Diffusion cannot spell | Add text in post; never rely on in-model lettering |
| Motion is too fast / mushy | Too many actions in one beat | One action per clip; add `slow, deliberate` |
| Camera ignores instruction | Move conflicts with subject action | Remove the move, or state it first and quantify it |
| Jitter / warping on edges | Long duration + complex background | Shorten the clip; simplify background; static camera |
| Everything looks over-smoothed | Generic "cinematic" prompt | Add film stock, grain, lens, a specific light source |
| Audio doesn't match action | No SFX list | List diegetic sounds explicitly; static camera for dialogue |
| Identity drifts at 25–30 s | Autoregressive decay | Plan the key beat before 20 s; or cut to a second shot |
| Output is a montage, not a shot | Prompt describes multiple shots | Use `single continuous shot, no cuts` or proper multi-shot syntax |

---

## 10. Pre-flight checklist

Before you spend a credit:

- [ ] One subject, one action, one shot.
- [ ] Shot size, angle, movement and lens all named.
- [ ] Movement quantified (distance + duration).
- [ ] One light source named, with direction and color temperature.
- [ ] Duration and aspect ratio match the platform you're posting to.
- [ ] Audio either specified as a list, or explicitly `no audio`.
- [ ] Negative list contains only failures you've actually seen.
- [ ] Reference images chosen for the *role* they play (face / wardrobe / set / style).
- [ ] Prompt saved somewhere you'll find it again.

---

*Templates are model-agnostic by design. If one works unusually well on a specific model, add a note in a PR — see [CONTRIBUTING.md](CONTRIBUTING.md).*
