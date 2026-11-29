# Anatomy + Anatomy Reveal — method note (exploded-view machines & reveal films)

Sources vetted 2026-11-29 (read-only, nothing installed/executed):
- Anatomy skill — Ryan (@wheresryan22), MIT. Site: skills.wheresryan.sh/anatomy;
  repo: github.com/wheresryan22/anatomy (29.7k★, young repo — Oct 2026).
- Anatomy Reveal skill — Ann Nguyen (@annnguyentt), MIT.
  Repo: github.com/annnguyentt/anatomy-reveal-skill (175★, 1 commit, Oct 2026);
  full SKILL.md also reproduced at typingmind.com/skills/annnguyentt-anatomy-reveal.
- Safety summary: method adopted; scripts spot-checked clean (new-project.mjs,
  browser.mjs); full triage in `~/workspace/study/x-wuyi-20-triage.md`.
  Installing/running either skill needs the user's separate go-ahead, plus a full
  re-scan of all bundled scripts at the then-current commit.

## The core discipline (why the output looks "made", not generated)

1. **The object is the explanation.** No boxes-and-arrows diagrams. The thing drawn
   is a real, recognisable object whose moving parts *do* the concept.
2. **Truth first, one model.** Before any geometry: collect the real numbers
   (dimensions in mm, ratios, counts, speeds) into a small explicit model. Parts,
   motion, on-screen readouts, captions and screen-reader text all read from that
   one model — so the figure can never show one thing and say another.
3. **Parts list before geometry.** Minimum ~40 parts (Figure), 100–150 (Hero).
   Group into: base / structure / mechanism / controls / the one lit subject.
   Every part sits on another part; nothing floats.
4. **Convex solids only.** Every panel, screw, dial, shaft is its own convex solid,
   shaded in **four tones** by how its faces meet the light (lighter top). Paint
   order is solved from separating planes (painter's algorithm, back to front).
   If a pair of parts cannot be separated cleanly, the build refuses it — split or
   move the part. This constraint is what makes exploded views physically clean.
5. **One camera.** Isometric, looking down 30° from a corner, no perspective —
   parallel edges stay parallel and printed dimensions stay honest on every axis.
6. **One accent.** Exactly one part is lit (accent colour): the part the viewer
   should watch. Everything else is ink + four-tone shading.
7. **No words inside the drawing.** Titles, hints, legends and readouts live in the
   card/page around the figure (at most one tiny engraved label on the object).
8. **Verify like a critic.** Screenshots and contact sheets at several zoom levels
   and times; an explode sweep from five views (front, back, top, below, side)
   must report zero part pass-throughs; a per-frame scan for the film. Most quality
   comes from "the second look" at 4× size.

## Sizing (set expectations before building)

| Size | Parts | Agent time | Rule |
|------|-------|-----------|------|
| Figure | 40–80 | ~30–90 min | Build without asking |
| Hero | 80–150 | ~2–4 h (+~1 h film) | Announce, then build |
| Epic | whole vehicle/plant | 6 h+ | Never start unasked; propose a Hero first |

A working page should exist within the first hour; the rest is deepening + audits.

## Inputs — from a name or a photo

- **Name only:** research the real product — overall + sub dimensions (mm),
  materials/colourways, every visible control/port/marking, how it opens/moves,
  what's inside (teardown sources are best). Ambiguous name → pick the most common
  variant and say which.
- **Photo:** study silhouette, proportions, materials, controls, markings, movers.
  Estimate scale from a feature of known size and state the assumption. The photo
  is a reference for finish/mood only — **never trace it, embed it, or texture-map
  its pixels**; rebuild everything as geometry.
- Either way, finish with a written spec *before* geometry: dimensions, feature
  list, parts list grouped by assembly, and the 1–2 features that will move in
  the film. Show it to the user if anything is uncertain.

## Build workflow (Anatomy Reveal pipeline)

1. **Scaffold** from the skill's `template/` (a complete working project; its
   worked example is an 82-part dual-boiler espresso machine). Replace the object;
   keep the pipeline.
2. **Geometry** (`object/geometry.mjs`): hollow shell of convex panels; explode
   assemblies whose outer parts lead; feature groups (hinges, turns, slides);
   camera anchors for every planned shot; markings as face planes (SVG drawn on
   the face, or raised convex pieces — decoration is geometry, never an image).
3. **Describe once** (`object/film.mjs`): title, scene radius (~0.8 × largest
   dimension), bounds, page legend/caption, and each moving feature's channel:
   how feature values map to part groups and how far each part travels
   (`featureValues` / `featureTravel`).
4. **Iterate visually:** test page → posed stills (assembled + `apart: 1`) →
   five-view explode scan until zero pass-throughs and zero forced picks.
5. **Interactive page:** drag to rotate, hover to take apart, keys work the
   features; idle tour when untouched; still under reduced-motion.

## The reveal film (the "highlight moment" half)

- Output: MP4, 30 fps; ratios 9:16 (1080×1920, default), 4:5, 1:1, 16:9;
  length 3–60 s (default 10 s). For >12 s, add beats — don't just stretch.
- **One continuous take.** Beat structure (timeline file, keys + eases):
  1. **Tumble-in** — object rotates into frame, settles.
  2. **Whip to macro** — ~0.24 s whip pan/zoom to a detail (a dial, a gauge, a knob).
  3. **Feature working** — the chosen feature actually operates (portafilter
     unlocks, gauge needle climbs…).
  4. **More macro beats** as length allows.
  5. **Exploded view** — assemblies separate along their real axes, outer parts
     leading; hold briefly.
  6. **Snap back** — reassembly; only the last ~0.5 s of the film is fully still.
- **Adaptive motion blur:** sub-frame count per frame scales with picture velocity
  (whips up to ~40 sub-frames, holds 1) — fast moves smear, stills stay crisp.
  Budget ~2 min render per 1 s of film; render in background.
- **Paper look:** warm white background, ink outlines, four-tone fills (the kit's
  light theme). Keep unless asked otherwise.
- **Markings neutral by default:** generic part labels (SoC, crown, battery…);
  a maker's logo/trademark only when the user explicitly wants a faithful replica.
- **Final QA on the MP4 itself:** extract frames with ffmpeg, contact-sheet ~12,
  look at them. The film is silent — offer to cut it to a user-supplied track
  (or a beat map from librosa; see triage brief).

## Application: exploded view of a two-roll mixing mill (the user's machines)

Why it fits: a mill is assemblies all the way down, and the user knows the true numbers
from work — exactly what step 2 (truth first) needs.

- **Assemblies for the parts list (Hero, ~100–150 parts):**
  frame/stands (left+right), two rolls (front/rear, Ø6–26″ range — use the actual
  model being drawn), roll bearings + housings, nip-gap adjustment (handwheels/
  screws + scale), drive: motor, coupling, reduction gearbox, gear pair to rolls,
  lubrication lines, stock guides, tray, emergency stop bar / safety devices,
  control panel.
- **The one working feature:** roll-gap adjustment — handwheel turns, housings
  slide, the nip visibly opens/closes and the readout shows the gap in mm from
  the same model. (Runner-up: rolls counter-rotating at their friction ratio.)
- **Explode order:** guards/panel → stock guides + tray → drive covers → gear
  pair → gearbox → bearing housings → rolls lift out → frame. Outer-leads rule
  matches real disassembly order, which is also how the user would service it.
- **Deliverables this yields:** a 10 s 9:16 reveal film for TikTok/YouTube Shorts
  (workplace product/teaching content), an interactive dissection page
  for the web, and printable A4 poster/handout (Anatomy's print mode: parts list,
  spec, lit stills) — useful for training material.
- **Inputs we'd need from the user when he says go:** which mill model/size to draw,
  a few photos of a real unit (finish/proportions reference only), and any true
  numbers he wants shown (roll Ø/length, gap range, motor power, ratio).

## Prerequisites (future, approval-gated)

Node.js 20+, a local Chrome/Chromium/Edge for headless rendering, ffmpeg
(already in our stack), ImageMagick 7 (`magick`). Puppeteer-core is the template's
only npm dependency (installed by the scaffold script from the default registry).
