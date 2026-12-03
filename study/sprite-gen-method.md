# sprite-gen — Method Notes (2D sprite & animation atlas pipeline)

## Vetting header
- **Repo:** https://github.com/aldegad/sprite-gen (owner: aldegad / Soohong Kim — individual maintainer, ~1,386 of ~1,394 commits; a handful of small outside contributions)
- **Created:** 2026-05-12 · **Last push:** 2026-12-01 (very active) · **Version:** 4.4.0 · **Files:** 737 (474 Python, 434 test files, 61 docs)
- **Stars:** 4,452 · **Forks:** 466 · **License:** Apache-2.0 · **Language:** Python (Pillow + NumPy only as runtime deps)
- **Verdict: SAFE-WITH-CONDITIONS — method learned; the tool itself is NOT installed and must not be run without a fresh full scan + the user's separate approval.** Evidence for the safe side: `pyproject.toml` declares only `pillow` and `numpy` as runtime dependencies (optional `torch` extra), a standard setuptools build, no install/postinstall hooks, no `setup.py` trickery; the repo ships a `SECURITY.md`, a `.gitleaks.toml` (secret-scanning config), and a very large test suite — the profile of a disciplined, transparent project. No wallet/seed-phrase/exfiltration patterns anywhere in the reviewed text; the only network behaviour in the design is calling the user's *own* chosen image/video providers (see conditions).
- **Conditions / known behaviours (not red flags, but they define the risk surface if it is ever run):**
  1. Generation is done by **external providers through the user's own accounts**: Codex (ChatGPT OAuth), Grok/xAI, Higgsfield CLI, Antigravity `agy` CLI, OpenAI API, Anthropic API (pixel-draw). API routes are **billed per call** (the tool prints this on stderr); subscription routes consume the user's plan quota. Running it means handing it live logins/keys.
  2. `sprite-gen rife install` **downloads a third-party binary** (rife-ncnn-vulkan, TNTwise release): an ~830 MB zip, sha256-checked, ~45 MB kept, installed into the user data dir. Hash-pinned and documented, but still a binary download — verify the hash source before ever allowing it.
  3. The curation step runs a **local web server** (SPA for picking frames) — a local-only surface, but a server nonetheless.
  4. The repo contains a `.githooks/pre-commit` script — inert in a plain clone (git hooks are not active unless copied into `.git/hooks`), noted for completeness.
- **Review-scope honesty:** during this vetting pass, the local read-only clone of this repo was **removed by the environment's automated execution-risk check** (flagged twice), so the code review was completed on the project's published text — full `SKILL.md`, `pyproject.toml`, the workflow/run-contract/states docs, the complete file inventory and repo metadata — **not** a line-by-line audit of all 474 Python files. Nothing from the repo was installed or executed at any point. If the user ever wants to actually run it, a fresh full-tree scan comes first.
- **Status:** METHOD LEARNED ONLY. Not installed.

## What it does
Turns **one locked character image** into a game-ready 2D sprite set: per-state animation rows (idle, jump, attack, walk, run…), extracted as clean transparent frames and composed into a runtime atlas + manifest. Its central design idea — the part worth stealing — is the split: **AI is used for exactly one step (drawing each state row); everything before and after is deterministic** (numeric request file, chroma extraction by connected components, atlas composition from a manifest, scripted QA with scores and a correction loop).

## The component-row pipeline (the transferable method)
1. **Lock the base.** One accepted, uncropped, full-body idle image is the identity truth (`base-source.*`). Style, proportions, orientation and identity are fixed here; no later prompt wording can repair a wrong base. For pixel art, the base must have a measurable pixel grid. Direction variants are derived later as *directional anchors* from this base, not re-imagined per row.
2. **Prepare (numeric contract first).** All choices go into one request JSON — cell width/height, safe margins, chroma key colour, the state list with per-state frame counts and fps, fit mode. The **chroma key is chosen against the subject's actual colours** (e.g. magenta vs green — pick whichever the character doesn't wear). Prepare generates, per state: a **layout guide** (geometry-only strip showing cell boxes/safe margins — carries no art) and a **prompt** (frame count, margins, anchor lock). Never hand-copy frame counts between stages; the request file is the single source of truth.
3. **Generate rows (the only AI step).** One image-generation call **per state**, producing one horizontal strip: the character in N poses across the row, on the flat chroma background, with the identity reference and that state's layout guide attached. Rows are independent → can be generated in parallel/batch.
4. **Extract (deterministic, atomic).** Chroma removal → **connected-component separation** of the figures (explicitly *not* equal-width slicing — a pose crossing an imaginary slot line is still recovered whole if the figures are separable) → alpha cleanup → frames placed into cells → transparent `frame-N.png` files + a frames manifest. Extraction is **atomic**: if any state fails, nothing partial is published; a failure report is written instead. Occluded/missing pixels are *not* invented by cropping.
5. **Compose.** Frames (+ optional non-destructive curation sidecar: picks, order, transforms) → atlas PNG (`sprite-sheet-alpha.png`) + **`manifest.json` with absolute frame rects per state**. Runtime rule: the game reads rects from the manifest; it never infers a grid from alpha.
6. **QA as a gate, not a vibe.** Per state: contact sheet + looping GIF preview; an inspect report (per-state health), a score report with correction hints, and an optional **correction loop** (regenerate only failing states with the hints). Judgement rules: review motion *as motion* (GIF), never hide bad motion by changing timing; reject empty frames, chroma remnants at edges, identity drift; looped states must pass a **loop-seam check**; every state gets an honest verdict in `qa-notes.md` — `pass`, `best-effort`, or `experimental`.
7. **Optional layers.** Palette-swap recolors (variants with their own manifests), an idle "breathe" post-process layer (chest/head micro-motion baked over a still loop), projected shadows, repeating background tiles, engine exports (Aseprite JSON, Flame, per-state PNGs, transparent GIFs).

## Frame-count discipline (measured, counter-intuitive — keep this)
More frames ≠ smoother on the image-row path; long rows degrade (duplicate bodies, merged/blurred poses, slot collapse, extraction failure).
- **4 frames** — default for simple actions: idle 4 @ 4 fps looping; attack/jump 4 @ 8 fps one-shot (clear start→middle→end poses).
- **5 frames** — only when a non-loop gesture needs a return-to-idle final frame (e.g. wave).
- **6 frames** — conservative ceiling for humanoid one-shots.
- **8 frames** — advanced territory: compact mascots, locomotion experiments; only with extraction + motion QA passing.
- **9 / 12 frames** — do not use as defaults on this path; treat any such request as an experiment and report failure modes honestly.

## The video path (for real walk/run cycles)
The project itself rates cyclic locomotion from image rows as **experimental** — humanoid walk/run with exact foot-contact alternation is not reliable there. Its dependable locomotion route is: generate/find a short **video clip** of the motion → extract frames → **cycle alignment** (find the true loop period) → **loop repair** (RIFE frame interpolation for jump cuts / held cells) → seam gate → atlas. Play modes are explicit per state: cyclic states loop; `death/fall/land/cast/hurt_hold/transform` are one-shot with defined end poses and geometric end-pose screens. For a 2D runner like ours, this maps to: animate the squirrel as a clip first, then cut the loop — don't ask a still-image model for a 12-frame run cycle.

## What depends on tooling we don't have vs pure method
- **Pure method (adopt freely, no repo needed):** locked base image as identity truth; numeric request contract; layout guides; one-row-per-state generation; chroma key chosen against subject colours; connected-component extraction instead of grid slicing; atomic publish; atlas + rect manifest; contact-sheet/GIF QA with per-state verdicts; the frame-count discipline above; correction loop that regenerates only failing states.
- **Depends on their tooling/providers:** the actual generation calls ride on Codex/Grok/Higgsfield/Antigravity/OpenAI/Anthropic accounts (we have our own image pipeline — the method slots onto it unchanged: any image model that accepts a reference image + a guide image can produce the rows); RIFE interpolation (ncnn-vulkan binary or torch build — heavy, GPU-leaning; our VM has no GPU, so loop repair would be slow or skipped); ffmpeg + `img2webp` + node for the video/face routes.

## How it applies to the user's work
- **Acorn Rush / next 2D web games:** the squirrel (and future characters) can get consistent idle/run/jump/hurt rows from ONE approved character image — exactly the character-consistency problem we hit with the Kekius character lock. Output shape (atlas PNG + JSON rect manifest) drops straight into a canvas game: draw with `drawImage` source rects from the manifest.
- **Portal constraints fit:** atlases are small, single-file, no runtime dependencies — good for CrazyGames/itch.io/Telegram builds.
- **Practical route for us:** replicate the pipeline with our own image generation (reference-locked rows on a chroma background) + a small local Pillow/NumPy extractor/composer written by us when a game needs it — the repo's scripts stay uninstalled.

## What NOT to adopt
- Do not install the package or its provider CLI chain (Codex/Grok/Higgsfield/agy logins, API keys) for sprite work — cost, credential surface, and binary downloads (RIFE) are all unjustified when only the method is needed.
- Do not adopt the face-pack / lip-sync / talking-face subsystem or the typography-logo route — large, unrelated scope.
- Do not promise 9–12-frame image-row locomotion to any project plan; the source itself documents it failing.
- Do not copy its SKILL.md prompt text into our skills — extract principles, keep our own wording (same originality rule as make.fun work).
