# HyperFrames Launches — Method Study

## Vetting verdict: ✅ SAFE — read-only study approved source

- **Repo:** github.com/heygen-com/hyperframes-launches — official HeyGen org
  (GitHub-verified org, account created 2020-05-15, 34 public repos, heygen.com).
- **Stats (2026-12-01):** created 2026-04-22 · 722 stars · 80 forks · Apache-2.0 ·
  last push 2026-10-04 · language HTML · ~2.2 MB text (media assets in Git LFS).
- **Red-flag scan (text only, nothing installed or executed):**
  - All 14 `package.json` files: scripts are only `hyperframes preview/check/render/publish`
    invocations. **No preinstall/postinstall/prepare hooks anywhere.**
  - No `curl | bash`, no `eval()` / `new Function()` / `atob()`, no long base64 blobs,
    no `process.env` / credential access in any JS/HTML (one hit was a `<redacted>`
    placeholder drawn inside a fake terminal scene — a visual prop, not code).
  - Only outbound domains: jsdelivr / cdnjs / Google Fonts (standard library CDNs),
    HeyGen's own domains, GitHub, npm registry. No webhooks or unknown endpoints.
  - The single shell script (`website-to-hyperframes/audio/vo/regenerate-vo.sh`)
    calls HeyGen's own speech API with the user's own key from an env var — its
    documented purpose, nothing else.
  - The two `.zip` files are Git LFS pointer text, not archives.
  - One Python file (`gen.py`) imports only stdlib + PIL and generates HTML.
- **Caveat:** code is Apache-2.0, but bundled brand assets (logos, fonts, footage)
  carry HeyGen's rights — learn the patterns, don't lift their assets.

## What the repo is

20 standalone HyperFrames projects behind HeyGen's real launch films
(33–64 s each): product launches (Figma integration, Cloud Render, Inspector,
Timeline, Variables), a HeyGen × Stripe partner film, and four re-brandable
templates (`heygen-apple-motion/`). Several projects ship their production
docs — `STORYBOARD.md`, `HANDOFF-*.md`, `ledger.json` — which expose the
*reasoning*, not just the code. That reasoning is the valuable part.

---

## Pattern 1 — The launch-film skeleton (pick one of two shapes)

**Shape A — Narrated partner/product film (~39 s, HF × Stripe):**

| Beat | Dur | Job |
|---|---|---|
| A-roll open: presenter in a framed window over animated brand bg | 5.4 s | Human hook, 2 short VO lines |
| Lockup: "Introducing X + Y", slow growth, speed-ramp exit | 3.9 s | Name the thing |
| Interactive beat: cursor/orb clicks through the headline features | 4.6 s | Show the entry surface |
| **Music-only middle: terminal + step cards, NO narration** | 13.7 s | Proof — the product working |
| Rotary verb list rolling in sync with the VO words | 5.3 s | Compress the value prop into verbs |
| A-roll close: window rises, last frame freezes | 3.3 s | Human bookend |
| End card: fade-to-white over the frozen frame | 3.7 s | Logo + hold |

**Shape B — Capability film (~50 s, HyperFrames launch):**
long branded intro (~18 s) → **rapid-fire capability montage** (see Pattern 2)
→ thesis text beat (~4 s) → one deep "engine" demo (~9 s) → CTA (~4.5 s) →
branded close (~3.8 s).

Other films confirm the grammar: scenes of 2.5–6 s, **one** long demo scene
(9–14 s) placed mid-film, a short punctuation beat (1.6 s) allowed between
longer scenes, total runtime 33–64 s.

## Pattern 2 — Lists are montages, never scenes

When the script lists capabilities, each item gets a **0.15–1.7 s flash**,
not a scene (HyperFrames launch: CSS 1.71 s, GSAP 0.67 s, shader 1.20 s,
three.js 1.21 s, drop 0.36 s, music 0.58 s, sfx 0.93 s, footage 0.83 s,
culminating in a 0.33 s "all" frame and a 2.2 s compose beat). The viewer
reads rhythm and abundance, not detail. If a beat deserves >2 s it must
*demonstrate*, not enumerate.

## Pattern 3 — Narration comes in blocks; music carries the middle

VO is recorded/placed in an opening block and a closing block with a
**silent, music-only middle** (~35 % of runtime) where the product proves
itself on screen. Word-level timings are taken from a transcript and
corrected with silence detection (Whisper word-end times over-extend).
Every audio chunk gets ~0.05 s edge fades to kill concatenation pops.
A shorter all-VO cut can be derived from the same beats later.

## Pattern 4 — Seams are engineered: the ledger + two transition families

Before building, every cut is written into a **seam ledger**: exit scene +
vector, entry scene + vector, the *carrier element* that crosses the seam,
and the technique. Rules that recur:

- **Cut-the-curve:** the next scene enters *mid-motion* on a matched vector
  (left, up); the exiting scene leaves mid-flight. No scene starts or ends
  at rest — every scene also names its "sustained-motion route" (slow bg
  drift, camera move, typing) so there is no dead time.
- **Zoom-through / inverse zoom-through:** a card, window or player frame
  physically grows/shrinks through the cut into the next scene's layout.
- **Direction changes must be caused:** a cursor click "spends the force"
  that justifies the camera changing direction.
- **Only two transition families per film.** Variety comes from carriers
  and vectors, not from adding effect types.
- **Crossfade-dip law:** crossfading two full scenes darkens/muddies the
  midpoint and reads as a flash. For same-background cuts use a **hard cut
  on a media-aligned background** (the bg loop's media-start is set to the
  scene's film start, so the exact same frame shows on both sides of the
  cut and only the foreground swaps). Reserve true crossfades for the
  fade-to-white end card and deliberate colourway changes.
- **Freeze-frame endings are baked, not declared:** append a cloned-frame
  tail to the video file itself (`tpad=stop_mode=clone`) — the framework
  won't hold a last frame for you.

## Pattern 5 — The oversized cursor is the protagonist

In UI-led films an oversized OS cursor does the storytelling: it enters
from off-screen, walks to the target, and **clicks cause the morphs** —
button → prompt box (shared-element morph: the pill grows into the card
while its label dissolves), video-in-player → full frame (the frame itself
is the carrier; chrome falls away, only a hairline progress bar survives),
player → full-frame final output. A compressed **reprise beat** repeats the
whole flow at ~half duration later in the film: "the film teaches by
repetition, not narration."

## Pattern 6 — Typography does scenes, not decoration

- **Mega-type:** headlines at 85–170 px on a 1080p canvas (≈4–7 vw),
  weight 700, letter-spacing −0.02…−0.025 em. Three-font system: grotesque
  sans for headlines (Inter / Hanken Grotesk / TT Norms Pro), **mono for
  terminal and labels** (JetBrains Mono / Spline Sans Mono), serif italic
  as the accent voice (Newsreader).
- **Thesis beat:** one sentence, full-bleed on a plain ground, words enter
  in a waterfall; the **keyword lands last, in the accent colour** — and
  the music is arranged to bloom exactly there.
- **Rolling verb lists:** a 3D rotary cylinder rolls verbs
  (discovers / provisions / generates / pays) so each verb lands *on* its
  spoken word in the VO.
- **Text-only beats are legitimate scenes** ("textbeat", bare serif text
  on paper, no UI) — used as palate cleansers between dense UI scenes.
- **Captions are a separate full-length overlay composition:** lower-third,
  white, timed to VO word timings — never baked into scene comps.
- **Stillness before climax:** a deliberate ~0.4–0.5 s hold right before
  the payoff click/reveal.

## Pattern 7 — Product UI: real beats fake, framed beats raw

- The credibility scene uses the **real product UI captured live**, not a
  mockup; simplified UI is fine only for early, fast beats.
- UI and presenter alike live inside a **framed window over an animated
  brand background plate** (slow GSAP scale/drift). The window swipes,
  slides up, and docks — it is a physical object in the film's space.
- **Claim/proof alternation:** a step card states the step ("Step 2 —
  Install the agent"), then the terminal shows it happening, ×3. Never
  claim two steps without a proof shot between them.
- **Scale proof without narration:** a wall of full app windows, straight
  masonry tiling, rows cropped at the frame edges so it reads as extending
  beyond the frame, slow camera drift, 2–3 windows visibly playing.
- **Beats are slots, not screens** (template doctrine): lockup → entry
  surface → a number that matters → nav → an action taken. Re-branding =
  mapping the new product's real surfaces onto the slots and capturing its
  real logo/colours/fonts — never recolouring blindly, and never changing
  the frame numbers, easings, or cuts (each template ships a `ledger.json`
  contract the re-brand must still satisfy).

## Pattern 8 — Motion defaults worth copying

GSAP `power2.out` is the workhorse ease, `power2.in` for exits,
`expo.out` for hero entrances, `sine.inOut` for drifts, plus a custom
`springSoft` for UI arrivals; CSS standard `cubic-bezier(.4,0,.2,1)`.
Background plates always drift slowly. Render masters at 4K even when
footage is 1080p — text and graphics stay crisp.

## Pattern 9 — Production discipline (from their handoff docs)

1. Storyboard with per-scene motion routes **before** any composition.
2. Static design-pass contact sheet → seam ledger (`ledger.json`) → comps
   → seam check → audio last.
3. Verify motion/audio/lip-sync **only in real renders** with pulled
   frames — never from snapshots or seek previews (framework `onUpdate`
   freezes on seek).
4. Check hard cuts with per-frame luma at the seam to prove no dip/flash.
5. Animate wrapper elements, never the `<video>` element itself; every
   media element needs an `id` + timed attributes or it renders frozen.

---

## How we'll apply this

- Default launch skeleton = Shape A at ~35–40 s for product/feature
  announcements; Shape B when the story is "many capabilities".
- Adopt the seam ledger + two-transition-families rule in our storyboard
  step, and the hard-cut-on-aligned-background rule in place of default
  crossfades.
- Capability lists become sub-2-second montage flashes.
- VO scripts written as two blocks with a music-only proof middle.
- Thesis line: waterfall words, keyword last in accent colour, music
  bloom synced; 0.5 s stillness before the payoff.
- End on a baked freeze-frame + fade-to-white/logo card (~3.5 s).
