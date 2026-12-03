# threejs-game-skills — Method Notes (director pattern + evidence-based QA for browser games)

## Vetting header
- **Repo:** https://github.com/majidmanzarpour/threejs-game-skills (owner: majidmanzarpour — **single author, 13 commits total**)
- **Created:** 2026-06-14 · **Last push:** 2026-11-27 · **Files:** 100 (10 skill folders, ~85% Markdown/TypeScript/Python prompt-and-tooling assets)
- **Stars:** 3,360 · **Forks:** 347 · **License:** MIT · **Stack it targets:** TypeScript + Vite + Three.js, Playwright for QA
- **Verdict: SAFE-WITH-CONDITIONS — method learned; nothing installed or executed.** Full-tree text scan of the local read-only clone found: **no install hooks** (neither `package.json` has postinstall/preinstall; scripts are only validate/test/install-wrappers), **no obfuscation, no fetch-and-execute, no wallet/seed/exfiltration patterns**. The only `subprocess`/`child_process` uses are in the repo's own test files, running its own checker scripts. Outbound endpoints in code are exactly the documented providers (Tripo 3D, Google Gemini, ElevenLabs, OpenAI docs) plus test fixtures (`*.test`, netlify demo links).
  - `install.sh` read in full: it only copies `skills/*` folders into local agent skill dirs (`~/.codex/skills`, `~/.claude/skills`, `~/.gemini/config/skills`) with a managed-manifest for pruning. No network, no downloads. (Still: do not run it — we take the method, not the pack; see below.)
  - `probe_asset_credentials.sh` read in full: sources the user's shell profiles and prints only `KEY=SET` / `KEY=MISSING` for TRIPO/GEMINI/ELEVENLABS keys — never the values, nothing transmitted. Bounded and honest, but know it reads your shell env by design.
  - The three asset scripts take API keys from env vars and send them only as Bearer headers to the providers' own official APIs — expected behaviour for those optional generators.
- **Conditions / caveats:**
  1. **Popularity outruns maturity:** 3,360 stars but one author and 13 commits. Treat the pack as one experienced practitioner's opinionated workflow, not a battle-tested standard. The *patterns* below are sound and self-consistent; the pack itself is young.
  2. The pack is written for **Codex / Claude Code / Antigravity** skill directories. It does not drop into Muse as-is — adopt the workflow patterns into our own game process instead of importing the folders.
  3. Its "premium" pipeline assumes paid external generation (Tripo/Gemini/ElevenLabs keys) for hero assets. That whole branch is optional and out of scope for us (money rule: no keys/credits without the user's approval).
- **Status:** METHOD LEARNED ONLY. Not installed.

## What it is
A 10-skill pack for building Three.js browser games with an agent: one **director** skill that routes work across specialists — gameplay systems, AAA graphics, AAA VFX, UI design, debug/profiler, QA/release, and three asset generators (3D, image, audio). Two ideas in it are worth far more than the Three.js specifics: **(1) the director/specialist phase pattern with a written design contract before code, and (2) evidence-based QA — a game is "done" only when a declared manifest of captures + a scripted bot playtest prove it renders and plays.** Those transfer directly to our 2D canvas games.

## The director pattern (transferable workflow)
- **Scope is set by the user's words.** A small arcade request gets the good small version; only explicit "premium / polished / release-ready" language unlocks the heavy pipeline. A narrow edit to a big game stays a narrow edit. (Mirrors our own careful-over-fast rule.)
- **Phase-gated loading:** don't dump every specialist into context. Load gameplay first, graphics when the loop exists, UI once state is stable, debug on defects, QA at the end. For narrow changes, load only the affected specialist + the exact reference rows.
- **Lead + at most two workers**, each with separate file ownership, an input/output contract, and acceptance criteria; the lead owns shared interfaces, integration, and **one consolidated verification pass**. One independent review for substantial changes — asked for concrete defects, not endorsement.
- **Continuity file:** substantial builds keep `artifacts/game-progress.md` current — intent, constraints, decisions, completed work, pending job IDs/checkpoints, defects, next actions — re-read after any interruption; user corrections update pending work, completed assets are preserved.
- **Design before code — three short artifacts:**
  1. **Design brief:** player promise (one sentence) · target feeling · primary verb · what the player repeats every 5–30 s · what changes across 1–5 min · how they lose, learn, restart · rewards vs risks · what a better player does differently · non-goals.
  2. **Core-loop contract:** "Player does [verb] to achieve [objective] while [pressure] creates risk; success gives [reward], failure causes [cost/retry]" — then *prove each clause in code* (verb mapped to real input, objective visible, pressure inside the first minute, reward changes state not just visuals, failure teaches, restart is fast).
  3. **Level/encounter plan:** spatial format, camera visibility, first decision/threat/reward, escalation every 20–60 s, recovery beats, telegraphed hazards, modular pieces.
- **Scaffold architecture:** small ownership folders (`core/ game/ entities/ systems/ assets/ ui/ tests/`), deterministic update order, allocation-light hot paths, **all gameplay randomness routed through a seeded RNG** (prerequisite for the QA below), gameplay code emits typed events (impact, pickup, fail…) that VFX/audio consume.

## Evidence-based QA (the most valuable part — adopt this)
### Test hooks contract (build these into the game from day one)
- `window.__GAME_DIAGNOSTICS__` — published every frame: frame count, score/objective, complete/fail state, player position.
- `window.__GAME_TEST_HOOKS__` — at least `seed(n)` and `setState(name)`; for screenshots also `setPausedForScreenshot(bool)` which freezes simulation while rendering continues. Hooks must be real (a named capture fails if the hook's acknowledgement doesn't match the requested state) — never fake acknowledgements.

### The evidence manifest (declare before you capture)
Before a QA pass, write `artifacts/evidence.json`: a fresh `runId`, the exact list of `{mode: desktop|mobile, state, report path}` captures this pass must produce, plus required artifact files. Rules: captures must be non-empty and distinct; **never drop a failing slot to make the manifest pass**; a new run ID whenever code/assets change (old reports are not evidence for new code). A checker script then verifies only the declared set: run ID match, viewport/state fields, non-blank inspection success, zero recorded browser errors, non-trivial artifact files. The manifest proves *coverage and freshness* — not beauty or correctness; you still look at the pictures.

### Canvas inspector (measured rendering evidence)
A Playwright script visits each declared viewport/state, freezes via the pause hook, waits for visual stabilisation, screenshots, and computes **pixel metrics** (non-blank, visual variety, budget rows) + console/page/network error counts; blank canvas or errors exit non-zero. Headless caveats that matter:
- Playwright's default headless shell renders WebGL on **SwiftShader (CPU)** — ~4× slower, FPS meaningless. Use full Chromium (`channel: 'chromium'` / `playwright install --no-shell chromium`) and check the report's GPU block before citing any FPS number; if `softwareRendered: true`, pixel/functional checks still hold, performance numbers don't.
- Run WebGL suites with **one worker** — parallel contexts contend for the GPU and timed phases flake.
- Headless FPS is a desktop signal only; mobile performance needs real hardware.

### Bot playtest (prove it *plays*, not just renders)
A Playwright bot drives the game with **scripted real input** (adapted per genre: a runner bot holds forward + changes lanes on a cadence; an arena bot sweeps the space) and reports metrics JSON:
- `framesAdvanced` — loop survived the whole run (a stall = crash/freeze).
- `distanceTravelled` — input responsiveness (≈0 under held keys = broken input mapping).
- `scoreAfter − scoreBefore`, `stepOfFirstScore` — objective is reachable and findable by a naive player.
- `softlockWindows` — windows where frames advanced but held input produced no motion/progress (stuck geometry, dead input states, unrecovered fail states).
- **Time-to-first-fail:** a scripted "reckless" run that seeks hazards — the fail state must trigger, and retry must restore play. A game that can't be failed has no pressure; a fail that can't be retried is a release blocker.
- Console/page errors must be **empty for the full run**.
- **Difficulty check:** run the bot at two skill levels (e.g. 0 ms vs 300 ms reaction delay). Delayed bot surviving as long as the fast one ⇒ difficulty is decorative; fast bot dying to the first threat ⇒ the opening is unfair.
- Hooks may set up later states, but always *also* exercise real player controls, so hooks can't hide broken input.

### Visual regression harness (only when worth it)
Screenshot baselines pay off for premium/UI-heavy/generated-asset work, not for prototypes or unseedable randomness. Determinism contract before any baseline: unpause → seed → apply state → freeze immediately → stabilise particles/noise → disable camera shake/hitstop/time-based post → hide debug overlays → wait for fonts + rendered frames. Fixed viewport profiles; mask only dynamic UI that isn't part of the acceptance criteria. For animated work, add **motion evidence**: a short unpaused capture covering anticipation → impact/contact → aftermath, not just stills.

### Release pass
Build + typecheck → preview the *production* build on a static server → check base path/public assets for the target host → gate debug UI/logging/test helpers out of the build → re-check target viewports on the built output → review bundle size and large assets → write down deploy command, host assumptions, residual risks. QA report leads with the result and unresolved defects; detail lives in the project's evidence file.

### The quality scorecard (for "premium" claims)
10 categories scored against written anchors + the inspector's measured metrics; premium = **no category below 2 and average ≥ 2.3**. The transferable principle: judge against pre-written anchors and measured numbers, not the builder's own impression — the same anti-self-grading discipline as our make.fun gates.

## How it applies to the user's work
- **Acorn Rush & future portal games:** our games are 2D canvas, not Three.js — but the QA stack transfers almost 1:1. Add the diagnostics/test-hooks contract to the next game from the start (seeded RNG, `seed()`/`setState()`, per-frame diagnostics), declare an evidence manifest per QA pass (desktop + mobile active-play captures), and run a simple bot playtest (hold-run + jump cadence for a runner) measuring distance, score progression, softlocks, and time-to-first-fail. This is precisely the kind of objective evidence that would have caught problems before the CrazyGames quality rejection — and it makes "the game works" a checked claim, not a hope.
- **Director pattern** maps onto how we already build (parent agent + builder subagents): keep the phase gates, the two-worker cap with file ownership, and the `game-progress.md` continuity file for any multi-session game build.
- **Design brief + core-loop contract** are cheap and directly raise game quality — adopt the three-artifact start for the next game, scaled down for small games.

## What NOT to adopt
- The Three.js/Vite/TypeScript stack itself — our portal games are dependency-light single-file HTML5 by design (CrazyGames/itch.io/Telegram constraints); don't migrate.
- The AAA graphics/VFX specialist skills and the 10-category scorecard at full weight — calibrated for 3D showcase games; overkill for 2D portal titles. Keep the *principle* (anchors + measured metrics), not the apparatus.
- The Tripo/Gemini/ElevenLabs asset-generation branch — paid API keys, against the money rule without the user's explicit approval; we already have an image pipeline.
- `install.sh` and the skill folders themselves — written for Codex/Claude Code/Antigravity directories; importing them wholesale would also import one author's defaults over our own vetted conventions.
