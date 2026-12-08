# Scene-Locked: The Milo Animation Formula

A production formula for keeping **Milo the Orange Cat** and **the Rain Lantern** identical — design, sound, and look — across every scene of an AI-animated short, and across episodes. Written so a studio can hand it to a model (or a new team member) and get the same cat, the same street, the same glow, every time.

The core principle: **consistency is not a prompt trick, it is an asset discipline.** You lock three bibles first — Character, Scene, Sound — and every generation is a *reference-driven variation inside the bibles*, never a fresh invention.

---

## Lock 1 — The Character Bible (Milo)

Fixed descriptors, used verbatim in every prompt, never paraphrased:

> Milo: small adult orange tabby cat, warm amber-orange coat (#E8912D range), darker marmalade stripes on forehead in an "M" pattern, three dark rings on the tail tip, cream-white chest and front paws, round green eyes, pink nose, slightly chubby cheeks, one small notch on the left ear. No collar, no clothing.

Asset set (built once, reused forever):
1. **Character sheet** — front / side / back three-view + full-body, neutral background, photoreal-3D render style. This is the single source of truth.
2. **Expression sheet** — 6 expressions (calm, curious, startled, sleepy, proud, sad) generated *from* the character sheet as image reference, never from text alone.
3. **Scale card** — Milo next to the lantern and a door frame, fixing relative sizes (Milo's shoulder = 1/3 of the lantern's height).

Generation rules:
- Every shot is **image-to-video or image-conditioned**, seeded from the character sheet. Text-to-video from scratch is forbidden for any shot where Milo's face is visible.
- ComfyUI chain: character sheet → **IP-Adapter (weight 0.75–0.85)** for identity + **ControlNet OpenPose/depth (0.6)** for pose → same checkpoint, same sampler for the whole production (see Tool Chain).
- **Paraphrase ban:** prompt text for Milo is copy-pasted from the bible. Rewording descriptors is the #1 cause of drift.
- QC gate per shot: extract frames at 1s / mid / last; check 5 points — stripe pattern, tail rings, ear notch, eye color, chest patch. Any miss = regenerate that shot only, never "fix in post."

## Lock 2 — The Scene Bible (The Rain Lantern)

One location, fully specified once:

> Setting: a narrow old-town street at night in light rain. Wet cobblestones with mirror reflections. One paper rain lantern on a wooden stand at frame-right, warm amber glow (2700K feel), the only warm light source. Background: dark teal-blue shadows (#16303A range), shuttered shopfronts, soft mist. Rain: fine, diagonal, backlit by the lantern.

Locked visual parameters:
- **Palette card:** warm amber (lantern) vs teal-blue (night) — a two-color grade. Every scene is graded against this card; no third dominant color is allowed in.
- **Lighting rule:** the lantern is always the key light. Milo is always lit warm from the lantern side, cool from the street side. If the lantern is off-screen, its glow direction is still respected.
- **Camera grammar:** only three shot sizes (wide street / medium Milo / close lantern-or-face), eye-level with the cat (low camera), slow push-ins only. No handheld shake, no drone shots — the calm is part of the look.
- **Rain continuity:** rain density and angle are a named preset ("Rain-1: fine diagonal, backlit") reused in every prompt block; puddle reflections are mandatory in any street-level frame.
- **Master frame rule:** one approved wide shot of the street is the spatial master; every closer angle is generated conditioned on it (image reference or depth), so the lantern never migrates across the street between shots.

## Lock 3 — The Sound Bible

Sound drifts as easily as faces do, so it is locked the same way:

- **Rain bed:** one single rain loop file for the entire series, −24 LUFS under everything, never swapped. Thunder: one distant roll, used at most once per episode, always the same sample.
- **Lantern motif:** a soft wooden wind-chime / paper-rustle sound tied to the lantern; it sounds whenever the lantern enters frame or flares — the audience learns it as the lantern's "voice."
- **Music:** one theme, solo piano + soft strings, fixed key (D minor) and tempo (72 BPM), composed as a 30s loopable cue. Variations are arrangement-only (piano alone for sad beats), never a new melody.
- **Milo's sounds:** real-cat recording set (one meow, one purr loop, paw-steps on wet stone) — the same samples every episode. No voice acting, no lip-sync: Milo communicates by expression and body, story carried by visuals + captions.
- **Mix template:** dialogue-free mix — music −16 LUFS, rain −24, SFX peaks −10, exported at −14 LUFS integrated. The template file is reused, not rebuilt.

## The Prompt Template (copy-paste block)

```
[CHARACTER — verbatim from bible] Milo: small adult orange tabby cat, ... (full descriptor block)
[POSE/ACTION — the only variable block] Milo {sits under the lantern / pads across the wet cobblestones toward camera / looks up at the lantern, ears forward}
[SCENE — verbatim from bible] narrow old-town street at night in light rain, wet cobblestones with mirror reflections, paper rain lantern on wooden stand at frame-right, warm amber glow, dark teal-blue shadows, soft mist
[STYLE — verbatim] cinematic 3D animation, soft volumetric light, shallow depth of field, low camera at cat eye-level, slow push-in, 24fps
[NEGATIVE — verbatim] extra cats, extra limbs, changed fur pattern, collar, clothing, text, watermark, dry street, daylight
```

Only the POSE/ACTION block changes between shots. Everything else is locked text — that is the formula's spine.

## Workflow (per episode, ~30–60s)

1. **Script to beats:** split the story into 4–6 shots, each ≤10s, one action per shot. Write the action block for each.
2. **Keyframe stills first:** generate each shot's first frame in ComfyUI (IP-Adapter from the character sheet, scene block verbatim). Approve stills against both bibles *before* any video is generated — stills are cheap, video is not.
3. **Image-to-video:** animate approved stills (Seedance or equivalent), motion kept small and slow (head turns, steps, ear flicks) — big motion is where identity breaks.
4. **Frame QC:** extract 1s / mid / last frames of every shot; run the 5-point character check + palette check. Regenerate failures individually with the same seed family.
5. **Sound pass:** lay the locked rain bed, lantern motif, and music cue from the templates; add Milo samples from the fixed set.
6. **Grade & export:** apply the two-color grade preset; export 1080×1920 (vertical) or 1920×1080 per platform, −14 LUFS.

## Tool Chain & Settings (reference build)

- **Stills:** ComfyUI, one locked checkpoint for the whole series; IP-Adapter weight 0.8; ControlNet depth 0.6 when pose matters; CFG 6.5; steps 28; fixed seed per scene (seed changes only when a shot is intentionally re-rolled, and the new seed is logged).
- **Video:** Seedance image-to-video, 24fps, per-clip ≤10s, low-to-mid motion strength; first frame always the approved still.
- **Edit/grade:** any NLE + the saved two-color grade preset; frame extraction with FFmpeg for QC.
- **Asset log:** a one-page sheet per episode listing each shot's still, seed, and QC result — so any shot can be re-created identically months later.

## Scene-by-Scene Application — "Milo and the Rain Lantern" (pilot, ~45s)

- **Scene 1 — The rainy street (wide):** Empty street, lantern glowing frame-right, rain backlit. Milo enters from the left edge, small against the street (scale card in action). *Locks used: scene bible, palette, Rain-1, rain bed + first chime as the lantern flares.*
- **Scene 2 — Milo close (medium):** Milo stops at the lantern's light pool, lit warm from the right, cool from the left; he looks up. Ear flick, one blink — tiny motion only. *Locks: character bible verbatim, lighting rule, expression sheet "curious."*
- **Scene 3 — The lantern (close):** Paper lantern close-up, rain beading on it, glow breathing slightly. Milo's silhouette crosses the glow. *Locks: lantern as key light, chime motif, palette (amber dominates this one shot, by design).*
- **Scene 4 — The gift (medium):** Milo drags a dry leaf under the lantern's shelter and sits on it, out of the rain, purring (fixed purr sample). *Locks: pose block varies, everything else verbatim; music drops to piano alone.*
- **Scene 5 — Loop-back (wide):** Same framing as Scene 1. Milo asleep under the lantern, street empty, rain still falling. The episode can loop seamlessly — and tomorrow's episode opens on this exact frame. *Locks: full bible, all three.*

## Why This Holds

Faces drift when prompts are re-invented; sound drifts when assets are re-picked; looks drift when grades are re-decided. This formula removes all three decisions from the daily workflow: the bibles decide once, the template copies, the QC gate catches what slips. What remains variable — pose, action, story — is exactly what *should* vary.
