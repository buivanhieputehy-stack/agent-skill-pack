# Triage: @0xSilver_Time — "14 công cụ làm video miễn phí cho Muse" (X post 2126925940173553702, 30/11/2026)

Vetted & learned 2026-11-30, per the user's standing workflow: skip what we already have, learn what's needed.
This round: 3 items learned deeply (Piper, auto-editor, Chrome DevTools MCP).
Method: read-only. Nothing installed, nothing executed. Reputation + red-flag scan per the user's standing rule.

## One-line verdicts — all 14

| # | Item | Verdict |
|---|------|---------|
| 01 | Remotion Skills | Đã có — remotion-best-practices; runtime Remotion vẫn chờ người dùng duyệt cài. |
| 02 | Remotion | Đã có (xem #01). |
| 03 | FFmpeg | Đã có — ffmpeg-skill. |
| 04 | HyperFrames | Đã có — bộ hyperframes-* skills. |
| 05 | GSAP | Đã biết — thư viện animation timeline chuẩn, miễn phí hoàn toàn. |
| 06 | Three.js | Đã dùng cho game (make.fun entries); không cần học thêm dạng skill video. |
| 07 | Blender | Bỏ qua — phần mềm 3D nặng, không phải skill agent; chưa có nhu cầu. |
| 08 | Openverse API | Đã học 2026-11-29 — xem `x-wuyi-20-triage.md`. |
| 09 | Impeccable | Bỏ qua — chồng lấn taste-skill đã có. |
| 10 | MoviePy | Bỏ qua — workflow FFmpeg hiện tại đã bao phủ nhu cầu. |
| 11 | faster-whisper | Họ hàng của WhisperX — cùng họ Whisper (bản CTranslate2 chạy nhanh); phương pháp đã học qua WhisperX (triage e1genqq); engine vẫn chờ người dùng duyệt cài. |
| 12 | Piper | **HỌC — an toàn** (xem mục sâu bên dưới). |
| 13 | auto-editor | **HỌC — an toàn** (xem mục sâu bên dưới). |
| 14 | Chrome DevTools MCP | **HỌC — an toàn, chính chủ Google** (xem mục sâu bên dưới). |

---

## Deep dive 1 — Piper (github.com/OHF-Voice/piper1-gpl)

**What it is.** A fast, fully local neural text-to-speech engine (VITS models exported to
ONNX, run on CPU via onnxruntime — no GPU, no network after the voice is downloaded).
Text is phonemized by an embedded espeak-ng, then a per-voice `.onnx` + `.onnx.json` pair
synthesizes WAV faster than real time. Interfaces: CLI
(`echo "text" | piper --model voice.onnx --output_file out.wav`), a Python API
(`PiperVoice.load(...).synthesize(...)`), and an HTTP server. Controls that matter for
narration: `length_scale` (speaking speed), `noise_scale` / `noise_w` (expressiveness),
and `--speaker` for multi-speaker models. Maintained by the **Open Home Foundation**
(the Home Assistant organisation); it is the continuation of the rhasspy/piper lineage
and is used in production by Home Assistant and NVDA.

**Safety verdict: SAFE.**
- Repo created 2025-03-28 (the GPL re-release of the multi-year rhasspy/piper project);
  ~6,461 stars, 657 forks, 424 commits, 9 releases, active, not archived.
- Distribution is the standard PyPI package `piper-tts` plus source on GitHub; voice
  models come from the official Hugging Face repo `rhasspy/piper-voices`. No install
  hooks beyond normal Python/C++ packaging, no credential/wallet/file-access requests,
  no obfuscation or fetch-and-execute patterns.
- **Licensing, stated plainly:** the engine is **GPL-3.0** (it embeds GPL espeak-ng).
  Invoking the CLI as a separate program to produce audio does not put our scripts or
  the generated audio under GPL; embedding `libpiper` inside a distributed product
  would trigger copyleft — we would use it as a standalone tool, so this is a note,
  not a blocker. **Voice models are licensed separately, per voice** — Piper grants
  nothing over them; each voice's `MODEL_CARD` names its dataset license, and Piper's
  own LICENSING.md warns that fine-tune chains can carry extra obligations, so check
  the card of the exact copy before commercial use.

**Vietnamese voices — the specific answer.**
Yes, Vietnamese is officially supported (vi_VN in the catalog). Three official voices
in `rhasspy/piper-voices`:
- **`vi_VN-vais1000-medium`** — the one to use. Medium quality, single speaker, trained
  on the VAIS-1000 corpus; model card license **CC BY 4.0** (attribution; the fine-tune
  chain caveat above applies — re-check its MODEL_CARD before monetised use).
- **`vi_VN-25hours_single-low`** — low quality, single speaker, 25-hour dataset. Backup only.
- **`vi_VN-vivos-x_low`** — x_low quality only, trained on the VIVOS corpus,
  **CC BY-NC-SA 4.0 → non-commercial only**. Do not use for monetised videos.

Community option (not in the official catalog): **CakeByVPBank's Piper v3 Vietnamese**
(Hugging Face `CakeByVPBank/piper-v3-vietnamese-5speakers`) — one medium multi-speaker
model, 5 voices (Ngọc Lan ♀ North = default, Minh Anh ♀ North, Quang Huy ♂ North,
Thu Hà ♀ North, Yến Nhi ♀ South), weights under **MIT**, trained on 257 h of synthetic,
ASR-verified speech. Caveats: it needs a Vietnamese text normalizer in front (numbers,
dates, currency are otherwise read as literal characters), and quality is bounded by
its teacher models.
**Avoid:** the NGHI-TTS voice packs circulating on Hugging Face (e.g. `congchualong/piper-voices`,
`doof-ferb/nghitts-copy`) include voices named after real celebrities (Trấn Thành,
Mỹ Tâm, Ngọc Ngạn…) — cloned-voice/personality-rights risk for anything published.

**How it plugs into our workflow.** Today narration comes from the built-in spoken-audio
TTS (zero setup, limited voice choice) and Suno (sings; does not narrate). Piper fills
the missing slot: **unlimited, free, offline Vietnamese voiceover with one consistent
voice across a whole series** — script → per-line WAVs with vais1000-medium → place/mix
with the existing ffmpeg-skill (adelay/amix) against the beat map and subtitles.
Honest quality note: medium Piper voices are clear and serviceable but flatter than
good cloud TTS; fine for explainers and product/teaching clips, not a replacement for
an expressive human read.

---

## Deep dive 2 — auto-editor (github.com/WyattBlue/auto-editor)

**What it is.** A command-line tool (Nim, drives FFmpeg) that automatically removes
"dead space" — silence and stillness — from video/audio. The boring first pass of an
edit, automated.

**Safety verdict: SAFE (reputation long-standing).**
- Repo created 2020-04-30; ~6,221 stars, 792 forks, 2,899 commits, 161 releases,
  active. License: **Unlicense (public domain)**.
- Long public track record, docs at auto-editor.com, no red-flag patterns: no
  credential access, no network exfiltration, no suspicious install behaviour.
  (The README's `npx skills add` line is just agent-skill distribution of its docs.)

**The method (from the README/docs):**
1. **Analyse, then cut.** The `--edit` expression defines what counts as *active*
   (label `1`, kept) vs *inactive* (label `0`, cut by default). Default:
   `audio:threshold=0.04,stream=all` — samples louder than 4 % of peak are active.
   Thresholds also accept editor units: `--edit audio:-19dB`.
2. **More than silence.** `motion:threshold=0.02` cuts sections with < 2 % frame
   motion; methods combine boolean-style, e.g. `--edit "(or audio:0.03 motion:0.06)"`,
   and can differ per stream/track. Up to 255 label classes (`--edit:N` / `--when:N`)
   allow tricks like "keep speech, cut silence, speed the loud parts up 1.5×".
3. **Margin keeps it human.** `--margin` (default `0.2s`, asymmetric form `0.3s,1.5s`)
   pads kept segments with a little of the surrounding "silence" so words aren't clipped.
4. **Two ways out.** Direct render to a finished file, **or** timeline export for
   human finishing: `--export premiere | resolve | final-cut-pro | shotcut | kdenlive |
   edl | clip-sequence`.

**How it plugs into our workflow.** It is the automated version of the FFmpeg
`silencedetect` first pass we would otherwise hand-script. Fit: raw recorded footage —
talking-head/explainer recordings, screen captures, POV ride clips with long dead
stretches — gets a fast auto-editor first pass (cut dead air, keep margin), then our
normal FFmpeg polish (captions, beat cuts, mix). Use `--export clip-sequence` or `edl`
when we want the cut list inside our own pipeline instead of its render. It does not
replace the editor's judgement: it removes dead space, it does not choose good takes.

---

## Deep dive 3 — Chrome DevTools MCP (github.com/ChromeDevTools/chrome-devtools-mcp)

**What it is.** Google's official MCP server (also usable as a CLI) that gives a coding
agent control of a live Chrome through Puppeteer + the DevTools protocol: record
**performance traces** and extract insights, take **screenshots**, read **console
messages** (with source-mapped stack traces), and inspect **network requests**. It
ships bundled agent skills (chrome-devtools, a11y-debugging, memory-leak-debugging,
debug-optimize-lcp, cookie-debugging, troubleshooting).

**Safety verdict: SAFE — official Google project, with documented caveats.**
- `ChromeDevTools` organisation repo, created 2025-09-11; ~59,824 stars, 4,850 forks,
  1,712 commits, 66 releases, **Apache-2.0**, SECURITY.md present. No red flags.
- Caveats are disclosed in its own README, and we record them as adoption conditions:
  (1) **usage statistics are collected by default** → run with `--no-usage-statistics`;
  (2) performance tools may query the **CrUX API** with trace URLs → `--no-performance-crux`
  keeps it local; (3) by design it **exposes the controlled browser's full content to
  the MCP client** → never point it at a browser profile holding logged-in personal
  accounts; (4) the standard install line uses `npx chrome-devtools-mcp@latest`
  (always-newest) → **pin a version** when eventually wiring it up.

**How it would upgrade our render QA.** Our HTML/headless-Chrome video work (e.g. the
anatomy-reveal film: puppeteer-core + headless Chrome, frames checked by eye from
contact sheets) currently fails *silently* — a missing asset or JS exception shows up
only as a wrong-looking frame, and the 2026-11-29 render lost time to exactly this
class of problem (stalls, a closed target mid-render). With DevTools MCP in the QA
step, the agent could, before committing to a full render:
- load the animation page and **read console errors directly** (exceptions, failed
  resources) instead of inferring them from frames;
- **screenshot chosen states** on demand rather than rendering blind;
- record a **performance trace during playback** to catch long tasks/jank that would
  become dropped or frozen frames;
- check the **network log** to prove every asset (fonts, images, data files) loaded.
Method documented only — wiring it up is a separate, approval-gated step, same as any
runtime adoption.
