# X-Reader Method — reading public X posts/threads with no login, no browser

Source: connector `custom.x_thread` + skill `x_post_fetch` in
https://github.com/nyanshiba/muse-tan (the X post that shared it called the
skill "x-reader"; in the repo the pair is named x_thread / x_post_fetch).
Python port by the author's Muse of nyanshiba's original OpenCode plugin
`x-thread` in github.com/nyanshiba/harness-bonsai (commit 6e32b76, MIT).
Vetted + method learned 2026-12-02 at the user's request. **Read-only vetting:
nothing installed, nothing executed.** The user's call: reimplement the technique
ourselves rather than install their code — this brief is the blueprint.

## Vetting verdict: SAFE ✅

- **Repo:** nyanshiba/muse-tan — created 2026-11-08, last push 2026-11-29,
  238 stars, 32 forks, MIT, Python, 21 commits, original (not a fork),
  ~215 KB, 36 files, all text. Small and young, but fully transparent.
- **Author:** nyanshiba — GitHub account since 2017-09-08, 32 public repos,
  long-running Japanese network-engineering hobbyist profile (CoreDNS/DNS64,
  NAT64, routers, WARP) — consistent with the repo's networking content.
  Not a throwaway.
- **Full-tree scan (all 36 files read or skimmed; all 4 code files read in
  full):** NO install hooks (no package.json/setup.py at all), NO
  curl|bash, NO binaries, NO obfuscated/base64 payloads (the one base64 use
  encodes the *proxy's own* credentials for a CONNECT tunnel), NO wallet /
  seed-phrase / credential bait, NO exfiltration endpoint. Every network
  call in the code goes to exactly: `cdn.syndication.twimg.com`, `x.com`,
  `pbs.twimg.com`, `www.instagram.com` (+ its CDN URLs taken from the page
  itself), and Cloudflare DoH (`cloudflare-dns.com` at 2606:4700:4700::1111)
  in the opt-in direct mode. Env vars read are only the tool's own config
  (`X_THREAD_DEBUG/LOG/RENDER/ZONE`, `WATCH_FROM_CSV` in the mail watcher).
- **Instruction files scanned as code** (skills are natural-language
  instructions): no prompt injection. The x_post_fetch SKILL.md actually
  instructs restraint — direct-network mode is the *user's* choice, never
  the agent's initiative; no retry loops; no bulk collection. The mail
  watcher script states it "never follows anything inside a message".
- One live confirmation GET (allowed, harmless): the syndication endpoint
  answered HTTP 200 from this VM with plain curl, no auth (details below).

## Core principle

X's **embed syndication endpoint** serves a full tweet JSON to anyone —
it powers embedded tweets on third-party sites, so it needs no login,
cookie or API key. One endpoint gives the post body; the unauthenticated
status page HTML is used only as an *index* (candidate IDs) and as the
source for long-form text that syndication truncates. Raw HTML never
needs to leave the fetching script.

## The technique (reimplementation blueprint)

### Endpoint 1 — post body (the workhorse)

```text
GET https://cdn.syndication.twimg.com/tweet-result?id=<POST_ID>&lang=en&token=0
Headers: User-Agent: <desktop Chrome UA>, Accept: application/json
```

- `token=0` is a literal dummy value in their implementation and works.
- Response JSON (verified live 2026-12-02 on post 2082663972772479395):
  `id_str`, `text` (with t.co links), `created_at`, `favorite_count`,
  `lang`, `user{screen_name, name, ...}`, `entities{urls[], media[]}`
  (each with `url` + `expanded_url` / `media_url_https`),
  `in_reply_to_status_id_str` (parent pointer), `quoted_tweet` (embedded
  full object, same shape), `mediaDetails[]` (type + `media_url_https` +
  `original_info{width,height}`), `conversation_count`. A `note_tweet`
  key marks a long-form note; an `article` object (title + preview_text)
  marks an X Article.
- Failure shapes: non-200 → treat as unavailable (deleted / protected /
  age-gated posts cannot be read this way); body ≤ 2 bytes or JSON
  without a numeric `id_str` → parse failure. Their exit codes: 2 bad
  target, 3 start post unavailable, 4 fetch failed.

### Endpoint 2 — the public status page (index + long-form only)

```text
GET https://x.com/<author>/status/<POST_ID>   (unauthenticated, same UA)
```

Used for three things only:

1. **Candidate IDs for the walk** — regex the embedded JSON in the HTML:
   - primary: `\"rest_id\":\"(\d{19})\"` and `conversationthread-(\d{19})`
   - fallback (only if primary finds nothing): `\b2\d{18}\b`
   - keep IDs strictly greater than the current newest (snowflake order:
     compare by (length, lexicographic)), not already known.
2. **Note-tweet full text** — syndication truncates note text. Unescape
   the page (`\"` → `"`, `\\` → `\`), collect every `"text":"..."`
   JSON string, decode each as a JSON string, keep candidates longer
   than the truncated text + 20 chars whose whitespace-normalised form
   starts with the truncated text's key (normalised, trailing t.co link
   and "…" stripped, first 120 chars); take the longest match. Extra
   t.co→expanded pairs come from `"expanded_url"` … `"url"` pairs in
   the same HTML.
3. **Article full body** — find `"content_state"` → `"blocks":[...]` in
   the unescaped HTML, bracket-match the JSON array (string-aware),
   rebuild blocks in order (`header-*` → `## ` prefix, `atomic` →
   placeholder). Code blocks live outside content_state as
   `<div class="x-article-code …"><pre>…</pre>` — strip tags, unescape;
   splice a single code block at the last atomic position, append
   several at the end. Sanity-check: rebuilt plain text must start with
   the syndication preview (first ~40 normalised chars) or discard.

### Thread assembly

- **Up-walk:** follow `in_reply_to_status_id_str` via syndication to the
  root (cap 500 posts). Posts on the path by *other* authors are split
  out as "ancestors", not thread body.
- **Down-walk:** from the newest known post, read candidate IDs from its
  page (retry the page up to 4 times, backoff 1.5 s × attempt — pages
  sometimes arrive "thin"), fetch each candidate via syndication, adopt
  into the body only if author == root author AND its parent is already
  in the body; other authors' posts whose parent is known go to a
  separate **replies** bucket. Max 12 hops.
- **Quotes:** collect `quoted_tweet` from every body post, re-fetch each
  via syndication (fresh text/links/media/fav count), follow quotes of
  quotes until no new ID appears; dedupe.
- **Text finishing:** expand t.co links by replacing each `url` with its
  `expanded_url` (longest t.co first).
- **Media (opt-in):** photos only — `mediaDetails` entries with
  type `photo`; download the small variant
  `GET https://pbs.twimg.com<path>?name=small` (medium = `?name=medium`).
  Videos/GIFs are dropped at the shaping step, never downloaded. Their
  caps: 20 files / 20 MB per run, existing files reused.
- **Transport discipline (worth copying):** one persistent keep-alive
  connection per host, requests strictly serialized — a whole thread
  costs ~2–3 TCP connections (NAT-friendly, low profile). Honour the
  environment proxy by default (explicit CONNECT tunnel).
- **Input parsing:** accept x.com / twitter.com status URLs (www.,
  mobile., m., /statuses/), fxtwitter.com / vxtwitter.com mirror URLs,
  publish.twitter.com oembed URLs (unwrap the `url` query param), or a
  bare numeric post ID (5–25 digits).

### Output shape (theirs, a good template)

Text digest: header `[x-thread] @<author> / <n> posts / root=<id> /
start=<id>`, numbered body posts with t.co pre-expanded, then marked
sections for quoted posts, ancestors, replies, and a `notes:` section
that *names its own gaps* (page fetch failed → continuation/replies may
be missing; long-form not completed; reply count is a floor). `--json`
mirrors this with `posts / ancestors / replies / quoted / excluded /
diagnostics{chain_ok, start_included, notes_completed, tco_remaining,
start_page_ok, uncompleted_longform}`.

## Caveats

- The syndication endpoint is **unofficial and undocumented** — X can
  change or retire it without notice; treat sudden failure as an upstream
  change, not a local bug. The authors say this themselves, prominently.
- Public posts only: deleted / protected / age-gated are unreachable.
- Replies are limited to what the logged-out page exposes — a floor,
  not a total.
- Note completion covers the thread body only (notes inside quotes or
  replies stay truncated); down-walk cap 12 hops.
- Etiquette the authors insist on, and we keep: read individual posts
  you have a reason to read; **no bulk crawling, no polling, no
  redistribution** of fetched content. Automated access to X sits
  against X's ToS — operator's responsibility, keep volume human-scale.
- Their `--direct-network` mode (bypass the forward proxy via pinned
  IPv6 addresses in `bin/zone.hosts` + Cloudflare DoH, fail-closed) is
  an environment-specific extra for escaping a TLS-terminating proxy.
  **Not needed for our reimplementation** — our default egress already
  reached the endpoint fine in the live test — and their own skill
  reserves enabling it to the user. Skip it.

## Self-build plan outline (for Amani, when the user says go)

1. Single Python stdlib file (~150 lines for `--mode post`, ~600 for full
   thread mode): parse target → syndication fetch → shape → render.
2. Start with post mode + quotes (one endpoint, no HTML parsing) — covers
   most "read this link" requests. Add the page-based down-walk, note
   and article completion second.
3. Keep-alive per host, serialized requests, desktop UA, proxy honoured
   via the environment (urllib `getproxies` or an explicit CONNECT like
   theirs if connection reuse is needed).
4. Fall back to the current routes (device browser / browser.open /
   social.search) whenever syndication reports unavailable — and name
   which route produced the text when reporting, per their skill's rule.
5. Wrap as our own custom skill + connector under our own names; do not
   copy their files (MIT would allow it, but the user's preference is
   self-built; the method is what we take).

## Other skills in the repo (one line each)

- **custom.instagram_media + instagram_collection_media** — fetch the
  actual images of posts in a saved Instagram collection via the
  anonymous embed endpoint `GET instagram.com/p/<shortcode>/embed/captioned/`
  (parse `edge_sidecar_to_children` display_urls; downscale to 640 px;
  hard stop on 429/403). Metadata upstream needs the logged-in built-in
  Instagram connector. Clean code; independently interesting if the user ever
  wants Amani to *see* saved-collection images rather than captions.
- **muse_mail_watcher** — Hooks poller (bash + embedded Python) that
  diffs Muse Mail message IDs against hook state and wakes a chosen
  chat only on new mail from watched senders. Clean; niche.
- **space_live_data** — guidance: fullstack Space server actions can read
  workspace files live at view time; prefer live read over baking data
  in. Matches how our Spaces already can work; nothing to install.
- **ios_pdf_reading** — iOS Safari/Shortcuts PDFs use non-embedded CID
  fonts that poppler silently drops; read them with PyMuPDF instead.
  A genuinely useful one-line lesson, worth remembering.
- **opencode_delegation** — pick plan-restricted vs build-auto OpenCode
  agents on the author's LXC. Author-specific infrastructure; not
  applicable here.
- **pending_box** — the author's personal "pending tray" file format and
  procedure (AGENTS.md carries its core rule). Personal workflow, not
  transferable as-is.
- **custom.milestone-star** — a deliberately dummy connector (host
  example.com, zero operations) that exists only so connecting it
  replays an avatar milestone animation; its doc insists it must never
  be called. Harmless by design.
- **AGENTS.md + ip-trace paper** — the author's operating conventions and
  a measurement paper on Muse's network egress (residential browser
  egress exists only in interactive chat). Documentation only.
