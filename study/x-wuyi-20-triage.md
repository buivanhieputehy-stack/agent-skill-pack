# Triage: @wuyi_ai — "20 GitHub repos cho Muse làm video" (X post 2126550152257077505, 28/11/2026)

Vetted & learned 2026-11-29, per the user's approval for exactly 3 items (Openverse API, librosa, anatomy/anatomy-reveal).
Method: read-only. Nothing installed, nothing executed. Reputation + red-flag scan per the user's standing rule.

## One-line verdicts — all 20

| # | Item | Verdict |
|---|------|---------|
| 01 | /motion-design-skill (LottieFiles) | Đã có tương đương — motion-design skill (từ list HeLi8866). Không học lại. |
| 02 | Motion (motiondivision) | Đã có — custom skill `motion`. |
| 03 | Remotion Skills (remotion-dev) | Đã có — remotion-best-practices; runtime Remotion vẫn chờ the user duyệt cài. |
| 04 | /hairline (hairline.lucasmarkes.com) | Bỏ qua kỳ này — line-art animation, niche, chưa cần; trang skill cá nhân, chưa vet sâu. |
| 05 | /anatomy (skills.wheresryan.sh) | **HỌC — phương pháp an toàn** (xem mục sâu bên dưới). |
| 06 | /anatomy-reveal (annnguyentt) | **HỌC — phương pháp an toàn, có lưu ý** (xem mục sâu bên dưới). |
| 07 | Blender | Bỏ qua — phần mềm 3D nặng, không phải skill agent; chưa có nhu cầu. |
| 08 | Three.js | Đã dùng cho game (make.fun entries); không cần học thêm dạng skill video. |
| 09 | react-three-rapier | Bỏ qua — vật lý 3D cho web, niche. |
| 10 | react-postprocessing | Bỏ qua — hậu kỳ 3D web, niche. |
| 11 | three.quarks | Bỏ qua — hạt (particles) three.js, niche. |
| 12 | Tweakpane | Bỏ qua — thư viện UI debug tham số, không phải kỹ năng video. |
| 13 | GSAP | Đã biết — thư viện animation timeline chuẩn (giờ miễn phí hoàn toàn); dùng khi cần web animation. |
| 14 | Remotion | Đã có (xem #03). |
| 15 | Manim | Bỏ qua — animation giải thích toán/công thức, niche so với nội dung hiện tại. |
| 16 | Lottie | Đã biết — định dạng/thư viện vector animation nhẹ của Airbnb; không cần học thêm kỳ này. |
| 17 | Openverse API | **HỌC — an toàn, dùng ngay được dạng tra cứu** (xem mục sâu bên dưới). |
| 18 | librosa | **HỌC — an toàn; chỉ ghi phương pháp, chưa cài** (xem mục sâu bên dưới). |
| 19 | WhisperX | Đã học phương pháp (triage e1genqq); engine vẫn chờ the user duyệt cài. |
| 20 | FFmpeg | Đã có — ffmpeg-skill. |

---

## Deep dive 1 — Openverse API (api.openverse.org/v1/)

**What it is.** Openverse is the WordPress project's search engine/API over openly
licensed media (successor of CC Search). The audio index holds ~5.2M files aggregated
from Freesound, Jamendo and Wikimedia Commons (count verified Oct–Nov 2026 by several
independent checkers against `/v1/audio/stats/`). It is a *search + metadata* API: files
themselves are downloaded from the original hosts, and every result carries its own
license, creator and a ready-made `attribution` string.

**Safety verdict: SAFE — it's an official public API, no code to run.**
- No key, no account, no executable component on our side: plain HTTPS GET → JSON.
- Nothing to install; no scripts, no hooks. The only "risk" class is legal, not
  security: Openverse does **not** verify that upstream licensing metadata is correct
  (its own Terms say so), so check the item's landing page/license before commercial use.

**How it works (verified from official docs + live-response headers reported by
multiple independent checkers, Oct–Nov 2026):**
- Search audio: `GET https://api.openverse.org/v1/audio/?q=<keyword>` (images: `/v1/images/`).
  Add `&format=json` when a client might otherwise get the HTML browser view.
- Anonymous limits: **20 requests/min burst, 200 requests/day**, page_size max 20;
  over-limit → HTTP 429. Optional free OAuth2 registration (`POST /v1/auth_tokens/register/`,
  then `/v1/auth_tokens/token/`) raises limits ("standard" tier); `GET /v1/rate_limit/`
  shows your own usage/tier. Docs' own tier model: standard / enhanced / exempt.
- License filtering: `license=cc0` (or `by`, `by-sa`, `by-nc`…), or
  `license_type=commercial` / `license_type=modification`. Each result includes
  `license`, `license_version`, `license_url`, `creator`, `foreign_landing_url`,
  `url` (direct file), `duration`, and a paste-ready `attribution` field.
- Useful extra filters: `source=freesound` (richest SFX source), `extension=mp3/wav`,
  `category=sound_effect`/`music` (sparse — keyword search is more reliable).

**How it plugs into our FFmpeg video workflow (the gap it fills):**
Until now, clip sound came from TikTok's in-app library or synthesised audio. Openverse
gives us *downloadable, license-clean* real recordings:
1. For each planned sound moment in a clip (whoosh, click, engine, rain, crowd…),
   search `q=<sound>&license=cc0` first; widen to `license_type=commercial` if needed.
2. Download the chosen file(s) into the project (e.g. `audio/sfx/`), and write
   title/creator/license/landing URL into `audio/CREDITS.md` at download time —
   the API's `attribution` string makes this a copy-paste.
3. Mix/place with the existing ffmpeg-skill (adelay/amix/volume envelopes) on the
   video timeline; for YouTube/TikTok posts, paste the credits into the description
   when the license is CC BY. CC0 needs no credit but we log it anyway.
4. Cache search results — 200 anonymous requests/day is plenty for a few clips but
   not for bulk scraping (also forbidden by the Terms).

---

## Deep dive 2 — librosa (github.com/librosa/librosa)

**What it is.** The standard open-source Python library for audio/music analysis
(music information retrieval), from the academic MIR community (McFee et al.,
SciPy 2015). Our use case: detect a track's beats so cuts and motion land on the beat.

**Safety verdict: SAFE (reputation top-tier). Documented only — NOT installed.**
- Repo created 2012-10-20; ~9,243 stars; 1,166 forks; 3,679 commits; 49 releases;
  active, not archived. License: **ISC** (permissive).
- Standard PyPI/conda-forge distribution; no install hooks beyond normal Python
  packaging; nothing in the repo asks agents for credentials, wallets or file access.
- Per the user's rule, installing the runtime still needs a separate go-ahead. This brief
  records the method only.

**The beat-tracking method (from official docs, librosa 0.10/0.11):**
`librosa.beat.beat_track` is a dynamic-programming beat tracker (Ellis 2007) in 3 stages:
1. **Onset strength** — `librosa.onset.onset_strength(y, sr)` measures energy novelty
   (spectral flux) per frame; precompute it and pass as `onset_envelope` for control.
2. **Tempo estimation** — autocorrelation of the onset envelope → global BPM
   (override with `start_bpm=` hint or `bpm=` if known).
3. **Beat picking** — DP picks onset peaks spaced consistently with the tempo
   (`tightness=` controls how strictly).
- Key calls:
  - `y, sr = librosa.load(path)` (mono, sr=22050 default)
  - `tempo, beat_frames = librosa.beat.beat_track(y=y, sr=sr, units='time')`
    — `units='time'` returns beat **timestamps in seconds** directly; otherwise
    convert with `librosa.frames_to_time(beats, sr=sr, hop_length=512)`.
  - For hits/transients rather than the beat grid, use onset times from
    `librosa.onset.onset_detect(onset_envelope=..., units='time')`.
- Gotchas: if no onsets are found it returns 0 BPM + empty list; electronic music with
  a steady grid tracks best; rubato/live recordings drift — sanity-check the first
  and last beat timestamps against the track by ear before cutting a whole video.

**How it plugs into our editing:**
1. (Once install is approved) run one small analysis pass per music track →
   `beats.json`: `{bpm, beats: [t0, t1, …], onsets: […]}`.
2. **FFmpeg path:** choose segment boundaries at beat timestamps (trim/concat on
   beats), time speed-ramps so the action peak lands on a downbeat.
3. **Remotion/HyperFrames path:** feed the same timestamps as frame numbers
   (`round(t × fps)`) to schedule scale/position keyframes, caption pops and
   transitions exactly on beats — this is the "Cut the Curve"/motion-doctrine
   workflow, now driven by measured beats instead of eyeballing.
4. Pairs with the Suno workflow: analyse a Suno-generated track's beats before
   cutting its lyric video.

---

## Deep dive 3 — Anatomy + Anatomy Reveal (exploded-view method)

Full method note: `~/workspace/study/anatomy-reveal-method.md`. Summary here.

**What they are.** Two composing Agent Skills (plain Markdown + local Node scripts):
- **Anatomy** by Ryan (@wheresryan22) — invents/builds a real object as an interactive
  isometric figure of many small convex parts; "the object is the explanation".
  Repo `github.com/wheresryan22/anatomy`: 29,698 stars, 2,521 forks, 153 commits,
  MIT, SECURITY.md + CI present, advertises "No dependencies, no API keys" (kit uses
  only Node built-ins). Caveat: repo is **young** (created 2026-10-08, ~7 weeks) —
  popularity is explosive but history is short.
- **Anatomy Reveal** by Ann Nguyen (@annnguyentt) — builds on Anatomy's 3D kit to
  produce (1) an interactive dissection page and (2) a reveal **film** (MP4 30 fps;
  9:16/4:5/1:1/16:9; 3–60 s, default 10 s): tumble-in → macro detail shots → one
  feature working → exploded view → snap back, with adaptive motion blur, ink-on-paper
  look. Repo `github.com/annnguyentt/anatomy-reveal-skill`: 175 stars, 18 forks,
  **1 commit**, created 2026-10-15, MIT. Worked example: 82-part espresso machine.

**Safety verdict: ADOPT THE METHOD. Do not install/run yet (needs the user's go-ahead,
same as any runtime).**
Evidence from full-text reads on 2026-11-29:
- Read the **complete SKILL.md** of anatomy-reveal (via its TypingMind page, which
  reproduces it in full) and the full Anatomy showcase page. The instructions are
  purely constructive and local: research real dimensions, build geometry, render
  locally, verify frames. **No** instruction to fetch remote code at runtime, send
  files/credentials anywhere, disable safeguards, or hide actions. Trademark rule is
  conservative (generic labels by default; logos only on explicit user request).
- Spot-checked the two highest-risk bundled scripts in the reveal repo:
  `scripts/new-project.mjs` (copies `template/` locally, runs a plain
  `npm install --no-audit --no-fund` — default registry, no custom URLs — then builds
  the example) and `template/scripts/browser.mjs` (finds a local Chrome/Chromium/Edge
  path, launches it headless via puppeteer-core; reads only `CHROME_PATH`/standard
  install-path env vars). Both benign.
- Coverage honesty: 2 of 34 bundled files were line-read; the rest are described in
  SKILL.md's file table (geometry/motion/render/encode scripts driving local Chrome +
  ffmpeg + ImageMagick). No red-flag patterns in the instructions or file inventory,
  but a future install should re-scan all scripts at the then-current commit first.
- Anatomy's README advises Codex users how to loosen sandbox settings if headless
  Chrome checks are blocked — that's documentation for another tool; **we do not
  adopt that advice** (we never weaken our own safeguards; we'd run checks in a
  normal terminal instead).
- One secondary source (lukezhang.si) claimed Ann's reveal skill "is not public" —
  outdated: the GitHub repo and TypingMind listing both exist and were read today.

**Method learned (condensed; full version in the method note):**
Truth-first single-model discipline: (1) collect the object's real dimensions/numbers
into one small model; (2) parts list ≥40 (Figure) / 100–150 (Hero), grouped by
assembly; (3) build every part as a convex solid, four-tone shading, paint order
solved from separating planes — the build *refuses* part pairs that can't separate,
which is what makes the explode physically clean; (4) one isometric camera, exactly
one lit "hero" part, no words inside the drawing; (5) film beats on a timeline file:
tumble-in → whip (0.24 s) to macro shots → feature working → explode (outer
assemblies lead) → snap back, adaptive motion blur (more sub-frames on fast moves);
(6) verify like a critic: explode sweep from 5 views + per-frame scan for
pass-throughs, frame extraction + contact sheet of the final MP4.

**Fit for the user:** a two-roll mixing mill is an ideal subject — frame, two rolls,
drive train, gear reducer, safety devices as assemblies; roll gap adjustment as the
"one working feature"; exploded view for workplace product/teaching content
on YouTube/TikTok (9:16 available natively). Requires (future, approval-gated):
Node 20+, headless Chrome, ffmpeg (already have), ImageMagick 7.
