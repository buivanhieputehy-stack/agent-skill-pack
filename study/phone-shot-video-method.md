# Phone-Shot Video Method — making AI video look shot on a real phone

Source: `video/phone-shot-video` in https://github.com/nanbada/muse-creative-skills
(vetted + learned 2026-12-01 at the user's approval; method credited in the skill to
@_creatorzz_ "intentional imperfection", X 2026-10-07.)

## Vetting verdict: SAFE ✅

- **Repo:** nanbada/muse-creative-skills — created 2026-10-09, last push
  2026-11-27 (actively maintained), MIT license, ~28 MB (mostly sample images).
- **Social proof is thin:** 1 star, 0 forks. Author account is old though
  (GitHub since 2013, 85 public repos) — not a throwaway. Trust rests on the
  content being fully transparent, not on popularity.
- **Red-flag scan of the whole repo (223 files):** 85 Markdown skill files +
  sample images + 10 small Python files (~2,400 lines). NO shell scripts, NO
  binaries, NO install hooks, NO curl|bash, NO eval/exec/subprocess, NO
  obfuscated/base64 blobs, NO webhook/exfil endpoints, NO credential or
  seed-phrase bait. The only network code (`social_fetch.py`) is stdlib-only
  and GETs public read APIs (FxTwitter, Arctic Shift) for post sourcing; all
  other Python is stdlib + PIL (captions, image text). API-key mentions are
  benign cost notes ("paid path needs the user's own key + approval first").
- Read-only learning only — nothing installed or executed.

## Core principle

Never prompt "realistic" vaguely. **Decompose WHO shoots, WITH WHAT, HOW** —
then specify deliberate imperfections. Believability comes from *breaking
down, not dressing up*: a real phone clip is believable because of its flaws,
so you add the flaws on purpose.

## The method (prompt-level, append blocks AFTER scene/character description)

### 1. Shooter lock (1st-person, continuous)
Declare one unbroken shooting setup for the whole clip: the subject herself
holds the phone at arm's length, front-facing camera, the entire time.
Explicitly ban the "AI look" sources: no third-person camera, no tripod, no
cinematic shots, no professional camera movement, no external filming.
Identity lock comes FIRST and is never traded away for believability: attach
reference → identity block → main prompt (reference = identity only, never
copy its layout/background/pose; start-frame and identity reference are
different roles — don't conflate them).

### 2. Imperfection spec (the heart of it — paste-ready block)
Ask for, by name:
- **Mild handheld shake + natural arm motion** (continuous, small amplitude)
- **Small framing imperfections** — subject slightly off-centre, occasional tilt
- **Occasional autofocus adjustments / hunting** — a brief soft-focus breath
  and re-lock somewhere in the clip
- **Natural exposure fluctuations / drift** — auto-exposure breathing when
  light changes
- **Realistic front-camera lens distortion** (slight wide-angle/barrel feel)
- **Natural smartphone colours** — explicitly NO beauty filter, NO skin
  smoothing, NO cinematic colour grading
- Soft natural light (e.g. morning window light) rather than studio lighting

### 3. Beat structure with "tiny natural moments"
Don't script only the main actions — sprinkle in small unscripted-feeling
beats: fixing hair, glancing away from camera, checking a mirror, realising
she forgot something, a short laugh, briefly turning the camera away and
back. (The skill's template is a 30 s GRWM arc: wake → talk to camera →
turn camera to closet → makeup/hair → outfit → walk around → grab bag →
closing line → smile and lower the phone slightly as it ends.) If too many
actions fail in generation, simplify the beats rather than adding more.

### 4. Audio: diegetic only
Sound that exists inside the scene only — room tone, fabric movement,
footsteps, drawers, faint street ambience. **No background music.** Music is
one of the fastest "produced content" tells.

### 5. Dialogue fully localised
Dialogue in the target language only, never mixed (the skill ships EN/JP
default open/close lines per locale; replace per locale, keep one language).

### 6. Imperfection QC checklist (reshoot only if "too perfect")
- [ ] Visible mild hand shake / arm motion
- [ ] At least one framing imperfection or tilt
- [ ] Autofocus or exposure breathing somewhere in the clip
- [ ] No beauty-filter look, no cinematic grade
- [ ] Identity identical from first frame to last

Failure checkpoints before generating: confirm target length and that
voice/audio is actually available on the generation screen.

## Applying it to our pipeline

- **POV-style clips (the pending POV project):** the shooter-lock maps
  directly — one continuous first-person viewpoint, no cuts to external
  angles; add micro-shake, a focus breath when looking from road to mirror,
  exposure drift when passing between shade and sun, and diegetic sound
  (engine, wind, fabric) instead of a music bed.
- **General AI clips (TikTok/Shorts):** paste the imperfection block after
  the scene description in the video prompt; keep colours ungraded.
- **Post-processing equivalents (our FFmpeg step, our adaptation):** where
  the generator won't add flaws, fake them in post — tiny random crop/pan
  jitter for hand shake, a short defocus pulse for AF hunting, ±few-% luma
  drift for exposure breathing, very slight barrel distortion. Keep
  amplitudes SMALL: the skill's flaws are "mild/occasional", not effects.
- **Guardrail (from the skill itself):** don't use this to pass an AI
  persona off as a real human deceptively (fake reviews, undisclosed
  identity) — AI content keeps its AI label per platform policy.

## Also in the repo (not learned in depth)

`video/ad-video-automation`: a 9-step pipeline for 15–20 s vertical product
ads — concept research → copy → hero image as product identity lock →
low-res block drafts → human review gate → finals → code overlay
(subtitles/graphics/BGM) → assembly/QC, with paid API paths gated behind
explicit user approval. Worth revisiting only if we do product ads.
