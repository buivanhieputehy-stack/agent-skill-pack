# Cinematic Video Skill — narrative explainer films from code, fact-checked, with a synthesized score

Source: https://github.com/mylxsw/cinematic-video-skill — a Claude Code skill
shared in an X post by @Jonnyhlkw (2026-12-01) as one of 3 "code-level video"
projects. Turns a one-line brief into a Remotion motion-graphics film
(company/product history, brand anthem, knowledge explainer) with an original
numpy-synthesized score, a formal fact-checking phase, and automated layout QA.
Vetted + method learned 2026-12-02 at the user's request. **Read-only vetting:
nothing installed, nothing executed.**

## Vetting verdict: SAFE ✅

- **Repo:** mylxsw/cinematic-video-skill — created 2026-09-28, **single commit**
  ("Initial release"), last push = creation day, 40 stars, 4 forks, MIT,
  TypeScript, ~70 KB, 33 files, original (not a fork). Young and small, but
  fully transparent — every file is readable in minutes.
- **Author:** mylxsw — GitHub account since **2012-09-12**, 269 public repos,
  1,009 followers; best known for AIdea (~6,900 stars). A long-standing real
  developer identity (gulu.ai), not a throwaway.
- **Full-tree scan (all 33 files; every code and instruction file read in
  full):** NO install hooks (package.json has only `studio`/`render` scripts;
  deps are Remotion 4 + React + TypeScript only). NO curl|bash. NO binaries,
  NO obfuscated/base64 payloads, NO wallet/seed/credential bait. The only
  network activity anywhere is `setup.sh` downloading 3 fonts from the
  official `github.com/google/fonts` repo (Noto Sans SC, Inter, JetBrains
  Mono) plus standard `npm i` / `uv pip install numpy scipy fonttools brotli
  pillow`. Repo-wide grep for eval/exec/child_process/process.env/fetch/
  axios/WebSocket/environ came back clean — the only `subprocess` use is
  contact_sheet.py calling ffmpeg for its stated purpose, and the only DOM
  access is the QA probe itself. All other URLs in the repo are source
  citations in the example film's timeline document (OpenAI announcement
  pages, Wikipedia, arXiv).
- **Instruction files scanned as code:** SKILL.md + 6 reference files contain
  only video-production workflow scoped to the task (research → story →
  scenes → score → QA → render → report). No prompt injection, no unrelated
  commands, no exfiltration. The skill actively instructs honesty: attribute
  self-reported claims, list deliberate omissions to the user, and admit the
  music was verified by analysis, not by ear.

## The method

**One source of truth:** `timeline.json` (scene id, duration, intensity
level 0–8, act-card flag, progress-bar year) drives BOTH the Remotion scenes
and the music generator, so cuts land on bar lines and the score escalates
exactly when the picture does.

**Pipeline (7 phases):**
1. **Brief** — pin subject, end date (= today, not the model's cutoff), tone,
   language, brand palette (looked up, not guessed), length/density,
   deliverables (1080p master + 720p copy <50 MB + sourced timeline doc).
2. **Research & fact-check** — seed list from memory, each item marked
   `sure / check / unknown after cutoff`; verify every on-screen date and
   number against a trust order (official announcements → Wikipedia → major
   press; aggregators are leads only); search the post-cutoff gap; use only
   defensible precision (month `2015.12` when sources disagree on the day);
   attribute self-reported claims in the copy; decide omissions deliberately
   and report them. Deliverable: a timeline table (film timecode | event
   date | on-screen claim | source URL) with timecodes **generated from
   timeline.json by script** so they can never drift from the cut.
3. **Story** — cold open (a typed question) → title → 4–6 acts, each act an
   *idea* not a date bucket, with 4 s act cards → finale trilogy (impact
   grid → recap curve → manifesto) → outro. One scene = one message: date
   eyebrow, headline with a picture in it, 2–3 sentences, and one animated
   **proof visual** (chat UI, code typing, chart, interface). Intensity
   levels only rise; picture energy and music density both follow the level.
4. **Scenes** — 7 archetypes (cold open, title, act card, split, grid, hero,
   outro) built from layout primitives (Split/Stack/Card/Window, reveal
   wrapper, typewriter that never reflows, count-up numbers) on a safe-area
   grid (1920×1080, content box with a reserved HUD band). Every readable
   block carries a `data-qa` attribute. Fonts are **subset to the characters
   actually used** and re-subset after every copy change.
5. **Score** — `music.py` is a complete numpy synth (no samples): 120 BPM
   (bar = 2 s, so even-second durations land on downbeats), vi–IV–I–V loop,
   synthesized kick/snare/hats/toms, 3-3-2 syncopated arp, offbeat pumping
   bass, snare-roll builds into act cards, fills on cuts, sidechain ducking,
   noise-IR reverb, per-level loudness automation. `audio_check.py` verifies
   objectively what the agent cannot hear: per-scene RMS climbs act by act,
   crest factor ≥ ~9 dB in loud sections, band balance, transients folded
   onto the 16th grid.
6. **Layout QA — two gates, both mandatory.** (a) An in-page probe
   (`QAProbe`) renders 2 stills per scene (55% mid-reveal; 1 s before the
   cut) and logs `OUT` (outside safe frame), `CLIP` (overflow cut), `SPILL`
   (child text pokes out of its box), `OVERLAP` (unrelated boxes intersect);
   the build **hard-fails unless FAILS = 0**. (b) A contact-sheet eye pass
   hunting what geometry can't see: orphaned single character on the last
   line, number split from its unit, cursor off the baseline, decorative
   line crossing text, unequal paired cards, empty half-screens.
7. **Render & deliver** — background render waited on by PID (with an
   explicit warning never to `pgrep -f` a pattern that matches your own
   shell), mux, 720p copy, then pull 6–8 frames from the *final file* and
   look at them. Revisions: versioned backups, bumped output names, full QA
   re-run even for one-character copy changes.

**Pacing numbers worth keeping:** all reveals finish by **40–60%** of the
scene, then a **3–5 s hold** (reading speed ≈7 CJK chars/s; this was
calibrated from a real failure — 12–16 s holds were judged too slow, ~2 s
trimmed per scene); content scenes 10–14 s, act cards 4 s, finale grid 16 s;
typing 12–14 chars/s for body, 4–5 chars/s for dramatic questions; durations
are even integers locked to the 120 BPM bar grid.

## What's new vs our stack

- **Automated layout QA probe — GENUINELY NEW, the strongest item.** Our
  Remotion best-practices + HyperFrames set (motion doctrine, cut-the-curve,
  seam craft, captions overlay) cover how scenes should move and join, but
  nothing we have *measures* rendered frames and fails the build on
  cropped/clipped/overlapping text. The probe concept (tag readable blocks,
  render stills at reveal checkpoints, geometric checks, hard gate) plus the
  eye-pass defect checklist are directly adoptable into our Remotion and
  HyperFrames builds.
- **Fact-check as a formal phase with a sourced deliverable — NEW AS A
  SYSTEM.** We already verify facts ad hoc (the user's no-guessing rule; the
  Tsushima sample carried a source list in its script). This repo formalizes
  it: sure/check/unknown triage, source trust order, defensible precision,
  attribution for self-reported claims, an omissions list reported to the
  user, and the script-generated timecode↔claim↔source table. Adopt the
  discipline and the artifact shape for fact-heavy explainers.
- **Timeline-driven synthesized score + objective audio QA — NEW AS A
  PACKAGE.** We have TTS (Piper) and hand-synthesized ambient beds (Jōmon
  sample), but no procedural full-score generator and no audio-metrics
  check (loudness climb, crest factor, band balance, beat-grid fold). The
  design pattern — one intensity integer driving picture energy, music
  layers and loudness together — is the transferable idea.
- **Pacing formalism — overlaps our format studies, but sharper at scene
  level.** Last Brain Cell gave us beat cadence and the Launches brief gave
  montage timing; the 40–60%-reveal + 3–5 s hold rule and bar-locked
  durations are concrete additions for explainer scenes. The narrative
  structure itself (chronological anthem: acts-as-ideas → impact grid →
  recap curve → manifesto) is a *different genre* from the what-if
  simulation (Last Brain Cell) and serialized story (Milo) formats — a
  complement, not a replacement.
- **Font subsetting discipline — small, concrete, reusable.** Subset fonts
  to used characters after every copy change; a missing glyph silently
  falls back. Relevant to our CJK/Japanese subtitle work.
- **Not new:** Remotion archetypes, brand-token palette swap, safe-area
  grid, typewriter/count-up atoms — equivalents already in our skills.

## Caveats

- Single-commit repo, 40 stars: social proof is thin; the verdict rests on
  the author's long history and the full read, not on adoption.
- Remotion carries its own license (free for individuals/small teams,
  company license for larger orgs) — the README flags this itself; relevant
  if a film is ever commercial.
- The example film's timeline includes a few unsourced rows (estimates) —
  consistent with the skill's own attribution rule, but a reminder that the
  fact-check is a discipline the operator must actually run, not a property
  of the template.
- Method adoption only, per the user's rule: nothing installed or executed; if
  we ever build with this template for real, that needs his separate
  go-ahead like any other install.
