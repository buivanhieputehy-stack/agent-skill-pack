# Video Motion Craft — vetting + method brief

Source: https://github.com/vibegameengine/video-motion-craft — shared in an
X post (@Jonnyhlkw, 2026-12-01) as a "full-chain automated video editing
workflow" bridging Remotion + FFmpeg. Vetted + method learned 2026-12-02
at the user's request. **Read-only vetting: nothing installed, nothing executed.**

## Vetting verdict: SAFE ✅ (young/small repo — reputation thin but transparent)

- **Repo:** created 2026-09-07, all pushes same day (single release burst),
  32 stars, 6 forks, MIT, Shell, ~120 KB, 20 files, all text. Original
  (not a fork). It is openly an **assembly of four other open skills** with
  per-file attribution in THIRD-PARTY-NOTICES.md: video-shotcraft
  (Vincentwei1021), claude-remotion-skill (haidrrrry), video-editing-skill
  (6missedcalls), claude-code-video-toolkit (digitalsamba).
- **Author:** vibegameengine — GitHub account since 2025-12-13, 36 public
  repos (game-engine/graphics hobbyist work, one 31-star starter kit),
  8 followers. Young account, real project history, no red-flag repos.
- **Full-tree scan:** all 7 shell scripts + gen-sfx.mjs + theme.ts read in
  full; SKILL.md, beat-sync.md, game-capture.md read in full; the other 5
  reference docs structure-skimmed + whole-tree pattern grep. Findings:
  NO install hooks (no package.json at all), NO network calls anywhere
  (zero curl/wget in code), NO credential/env/SSH/wallet access, NO
  obfuscation/base64 payloads, NO prompt injection (the only "upload"
  hit is "master for upload" encoding advice). Scripts only run local
  ffmpeg/ffprobe/whisper on user-supplied files; `rm -rf` appears only
  as EXIT traps on the scripts' own mktemp dirs. gen-sfx.mjs writes WAVs
  only to a caller-chosen dir or `<cwd>/public/sfx`.
- **Caveat:** social proof is thin (32 stars, ~3 months old). Nothing in
  the content depends on trusting the author — it is documentation and
  plain shell, fully readable, and we adopt methods, not binaries.

## What the repo is

A Claude Code skill with two halves:
- **Build** (Remotion): 12 non-negotiable motion rules (no linear easing,
  entrances animate 2–3 properties, stagger 3–6f, exits faster than
  entrances, 5-layer scenes, Ken Burns on every still, idle breathing,
  one theme.ts, deterministic seeded randomness, render→extract
  frames→LOOK→fix loop) + a component pattern library + motion-laws
  case law (R/Q/T/C/P rules with precedents) + shot vocabulary.
- **Edit** (FFmpeg + Whisper): edit.sh orchestrator chaining trim →
  silencedetect jump-cut → speed (atempo chaining) → transcribe+burn
  captions (3 ASS force_style presets) → drawtext overlays. Notable
  guard: after any `-c copy` cut, verify the video track survived
  (keyframe-less ranges silently produce video-less files) and fall
  back to re-encode automatically.

## What's new for us (vs our existing stack)

Most of the repo is a **re-bundle of what we already have**:
Remotion patterns ≈ remotion-best-practices + HyperFrames motion
doctrine; motion laws ≈ HyperFrames doctrine/Launches stillness rules;
FFmpeg scripts ≈ ffmpeg-skill (+ auto-editor silence-cut method);
caption presets are cruder than our HyperFrames captions overlay;
shot vocabulary is a digest of the sibling repo video-shotcraft.

Three items are genuinely new and worth adopting:

### 1. Beat-sync measurement protocol (references/beat-sync.md) — ADOPT
For music-driven cuts (Shorts/TikTok edits, trailers):
- Never trust librosa's scalar BPM (measured 129.2 vs true 131.97).
  **Least-squares fit an even grid** `t_i = t0 + i·T` to the beat_track
  sequence; accept only if residual ≤ ±15 ms, else piecewise fit.
- Half/double-tempo check by data: on the correct grid, kicks land on
  integer beats; test 0.5×/1×/2× candidates by attack coverage
  (match ≥98%, mean err <10 ms, drift <5 ms) before storyboarding.
- Classify hits in 3 bands (kick 40–160 Hz → impact; snare → subject
  switch; hats 6–14 kHz → micro-motion density). The hit table is a
  candidate pool: only the 2–3 strongest become full-frame hits
  (≤3 per video, ≥16 beats apart); other beats move elements only.
- Timeline is written in beat numbers (`beatF(n)`), seconds stay float
  until one conversion at the Remotion boundary.
- **Measure back from the rendered file**: re-fit the grid on the
  render's own audio; report audio-truth error and quantisation error
  separately; a systematic offset is AAC priming — fix it with ONE
  constant (`OUTPUT_AUDIO_OFFSET_SEC`, found by cross-correlating
  render audio vs source BGM), never by nudging cuts or the source t0.

### 2. Audio offset compensation rule (sound-design §4.7–4.8) — ADOPT
- SFX peaks land 2–3 frames BEFORE the visual hit (early reads as sync).
- `Sequence.from = target peak frame − sample's own peak lag − output
  track offset`. The output offset is pipeline-specific (≈1.28 frames
  at 48 kHz in one pipeline, 4 in another) — measure per pipeline by
  cross-correlation and record the measurement. Uncompensated worst
  case measured: 0.27 s late.
- Also: ship BGM videos in two versions (with music / SFX-only),
  frame-identical picture, same timeline.

### 3. Game-capture clean-plate playbook (references/game-capture.md) — ADOPT
Directly applicable to trailers/store material for the user's own web games:
- Capture gameplay **without HUD** by injecting CSS `opacity: 0`
  (never `display:none` — layout must not shift; never
  `pointer-events:none` — input must keep working). UI/text are
  composited as layers in the edit → ONE recording serves every
  language version (self-check: re-shoots needed for a new language = 0).
- WebGL games: **headed browser only** (headless yields flat frames,
  no errors). Viewport chosen by the CSS layout you want, THEN device
  pixel ratio for the required pixel size.
- Animated buttons: `click({force:true})` + blur after (kills focus
  ring in frame). Probe that the match actually started before
  recording; record with margin, hero never dies in the take; pick
  edit windows from an ffmpeg contact sheet, not guessed timecodes.
- Browser capture is silent by nature → synthesise SFX in the edit
  (their gen-sfx.mjs: whoosh/pop/tick/bass/pad as pure-Node WAV
  synthesis, zero downloads — a handy recipe on its own).

## Bottom line

SAFE to learn from; do NOT install as a skill (it would duplicate our
Remotion/HyperFrames/ffmpeg skills). Adopt the three method items
above into our own notes: the beat-sync measurement protocol, the
audio-offset compensation rule, and the game-capture clean-plate
playbook (the last one feeds straight into game-trailer work for
Acorn Rush / the territory game).
