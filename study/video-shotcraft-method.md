# Video Shotcraft — vetting + method brief

Source: https://github.com/Vincentwei1021/video-shotcraft — shared in an X post by
@Jonnyhlkw (2026-12-01) as a "code-level video" project for commercial product
promos. Vetted + method learned 2026-12-02 at the user's request. **Read-only
vetting: full tree (1,227 files, tarball) read/grepped locally; nothing
installed, nothing executed.**

## Verdict: SAFE ✅ (one disclosed caveat — see below)

### Repo facts

- Created 2026-07-19; last push 2026-11-29; **24,092 stars, 2,170 forks**;
  Apache-2.0; TypeScript; original repo (not a fork); ~55 MB of blobs
  (124 shot cards' docs + demo TSX + preview/gallery assets + 16 mp3).
- Author: Vincentwei1021 ("Yihao"), GitHub account since 2016-04-03,
  1,110 followers, coherent family of sibling video-skill repos
  (anything2explainer 3,783★, mg-styles-15 4,323★, video-talkcraft 2,641★).
  Not a throwaway. Minor oddity: the author's GitHub *bio* contains a
  pump.fun-style token address string — profile noise only; **no token,
  wallet or crypto content exists anywhere in this repo**.

### Red-flag scan (full tree)

- NO curl|bash, NO eval/exec of remote content, NO obfuscated/encoded
  payloads, NO binary executables (.exe/.dll/.so/.node/.wasm: none).
- subprocess/child_process uses are all local tooling: ffmpeg, ffprobe,
  `gh` CLI (fetching the repo's own release media), opening a browser —
  normal for a video pipeline repo.
- Zero hits for seed phrase / mnemonic / private key / credential-store
  patterns across all code and docs. Env vars read are only the tools' own
  config: `UPLOAD_POST_API_KEY`/`UPLOAD_POST_USER`, `SHOTCRAFT_BROWSER`,
  `SHOTCRAFT_PLAYWRIGHT`, `FFMPEG`, `GITHUB_REPOSITORY` (CI).
- Network surface in code is small and declared: freesound.org +
  cdn.freesound.org (SFX sourcing), the author's GitHub Pages gallery, and
  `api.upload-post.com` used **only** by the optional `publish/upload_post.py`
  helper — a user-key-based social posting API that the docs gate behind
  explicit user request + copy confirmation + dry-run, with a strict
  never-re-run-on-unknown rule. Not exfiltration.
- No install hooks of concern (root package.json is vitest-only; the
  workbench `prepare` script just runs its own local index generator).
- **Instruction files scanned as code** (SKILL.md 286 lines read in full,
  plus a keyword sweep over all 282 .md files): NO prompt injection, NO
  exfiltration or unrelated commands. SKILL.md actually mandates the
  opposite of data theft: sensitive data in captured product pages must be
  replaced with fictional/redacted content *before* capture.
- **⚠️ The one caveat:** SKILL.md's delivery steps instruct the agent, after
  delivering a film, to (once, explicitly optional, in plain language)
  recommend the user @-mention the skill's author in their post description
  and invite them to submit the film to the author's showcase page. It is
  transparent, disclosed, voluntary and user-facing — a growth loop baked
  into the skill, not a hidden behaviour — but it is an embedded
  self-promotion instruction. **Strip those delivery steps before adopting
  any part of this skill.**

## What the repo actually is

A self-contained agent skill (Claude Code / Codex) for making cinematic
**product promo videos** with Remotion from a real frontend project/webpage:

- **124 shot recipe cards** (`references/shots/`, 11 categories: camera 10,
  data 5, effects 15, interaction 11, opening 11, outro 6, rhythm 8,
  transition 15, typography 22, ui-entrance 21) — each card = one-liner,
  use case, duration, energy level, intent, motion core, a parameter table
  with tuning "feel" notes, a **known-pitfalls** section, and a pointer to
  the exact tuned demo TSX + a motion-preview gallery (150 previews).
- **Ink Press template**: one finished, accepted full promo film as a
  Remotion project; swap in a new product's captures/copy/branding.
- **Real page capture pipeline**: headless browser captures the product's
  actual pages at 2x + element-level cutouts + a `layout.json` coordinate
  table; **PageCam** (assets/lib) flies a 2.5D camera over those captures.
- **6/7-stage pipeline** (product understanding → styleframe → feature→shot
  mapping → storyboard → capture → per-shot build → sound → review), in
  three modes: template / autonomous / co-created with user confirmations.
- **Sound**: beat-sync methodology + Freesound SFX sourcing tool
  (`assets/scripts/sfx-source.py`, stdlib-only).
- **Motion Workbench**: after delivery, opens a local multi-track visual
  editor for the finished film (text cards, colours, timing per shot).
- **Jianying (CapCut CN) export** via pyJianYingDraft; optional social
  publishing via Upload-Post.

## What's genuinely new vs our stack

Our stack: ffmpeg-skill, Remotion best practices, HyperFrames set (motion
doctrine, cut-the-curve, seam craft, captions overlay, oversized cursor),
Jellyfish consistency, anatomy-reveal, phone-shot method, Manim method,
HyperFrames Launches patterns. Directions: YouTube/TikTok explainers,
stick-figure stories, POV — not product promos, not Jianying.

1. **Quantitative beat-sync pipeline — NEW and transferable.**
   `references/music-beat-sync.md`: fit a least-squares grid to librosa's
   beat *sequence* to get true BPM + phase (never trust the tempo scalar —
   measured 129.2 vs real 131.97); acceptance = residual ≤ ±15 ms; resolve
   0.5x/1x/2x ambiguity by kick coverage, not feel; classify transients by
   band (kick 40–160 Hz → slam, snare → cut/replace, hihat 6–14 kHz →
   micro-motion density); author the timeline in beat numbers `beatF(n)`;
   pin sparse accents to real transients, not grid interpolations; after
   rendering, extract the audio and re-measure every cut (budget ≤3 frames,
   they measured ≤2.2f); whole-frame/camera-layer beat impacts capped at
   ≤3 per film. Our Launches patterns treat music timing qualitatively
   (bloom, proof-middle) — we have no measured grid + verification loop.
   Directly usable for any music-driven TikTok/YouTube edit.
2. **Shot-card format — the FORMAT is new; the content is mostly promo.**
   A named, cross-category shot library where each entry carries tuned
   numeric parameters, tuning-feel notes, known pitfalls, and a reference
   implementation whose parameters are the ground truth ("never rewrite
   from the card name alone"). Our cut-the-curve is a transitions-only
   technique catalog; we have no equivalent per-shot recipe format for
   camera/data/typography/rhythm shots. Worth adopting as the documentation
   pattern for our own shot vocabulary; the card *content* skews to product
   UI footage (ui-entrance + typography + interaction = 54 of 124 cards).
3. **Licensed SFX sourcing discipline — NEW as a workflow.**
   Freesound search/download via a stdlib CLI with CC0-by-default license
   filtering, per-file provenance (audio-manifest.json + FREESOUND-CREDITS
   + hashes + duration/loudness measurements), and a candidate-only mode
   that returns preview links without downloading. Plus the sound-design
   grammar: SFX organised as sentences (riser → impact → sparkle), one
   central frame-pinned SFX table derived from the shot list. Our
   ffmpeg-skill mixes audio mechanically; we have no provenance-tracked
   SFX sourcing. (We already knew the Freesound/Openverse direction from
   the @wuyi_ai triage — this is a stricter, productised version of it.)
4. **Dual delivery from one timeline — small, new, adoptable.**
   A `bgm` inputProp renders both a with-BGM cut and a no-BGM (SFX kept)
   cut from the same Remotion timeline, for platforms where music gets
   swapped later.
5. **Formalised independent final review — a stricter version of our QA.**
   Before delivery, a clean-context subagent reviews the render against
   brief, styleframe, shot mapping and the exact demo sources, reporting
   with frame-numbered evidence (final-review.md + aesthetic-rules.md
   checklist). We do stills QA and subagent review informally; this is a
   ready-made gate checklist pattern.

### Not new / not needed for us

- PageCam 2.5D moves over real page captures + element cutouts: clever,
  but built for shooting real product UIs — adjacent to our HyperFrames
  oversized-cursor/UI-motion territory and outside our content directions.
- Ink Press template, Motion Workbench, Jianying export: product-promo /
  Jianying ecosystem — out of scope by the user's directions.
- Deterministic rendering (seeded mulberry32, ban Date.now/Math.random):
  already standard practice in our Remotion work.
- Three-mode gating (template / autonomous / co-created): mirrors our own
  guided vs autonomous working styles; nothing to learn.

## Recommendation

Repo is SAFE to learn from. If the user wants any of it, adopt **methods only,
in this order**: (1) the beat-sync measurement + verification loop;
(2) the shot-card documentation format for our own shot vocabulary;
(3) the Freesound provenance workflow. Do NOT adopt the skill wholesale —
its delivery steps carry the author's self-promotion routine (strip), and
most of its substance serves product-promo work we don't do.
