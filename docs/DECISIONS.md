# Decision log

Short entries. What was decided, and what it rules out.

---

### D1 — Spotify's discovery and analysis endpoints are unavailable

On 2024-11-27 Spotify restricted a set of Web API endpoints to apps that already had
extended quota access. Apps created after that date get `403`:

- `/v1/recommendations`
- `/v1/artists/{id}/related-artists`
- `/v1/audio-features`, `/v1/audio-analysis`
- algorithmic and editorial playlists, featured playlists, category playlists
- `preview_url` returns `null` on track objects

**Consequence:** the obvious build — seed Spotify's recommender, model taste on audio
features — is impossible. Discovery moves to Last.fm and the taste model runs on tags.

**Still available and load-bearing:** search, playlist read/write, track and artist
objects, cover art (`album.images`), and `popularity`.

**Verify before building anything on it.** This is the assumption most likely to have
moved since these docs were written. Phase 1 should include a one-line probe against
`/v1/audio-features/{any_id}`; if it returns 200, revisit [RANKING.md](RANKING.md),
because audio features would materially improve the model.

---

### D2 — Last.fm for discovery, not ListenBrainz

Last.fm's `track.getSimilar` is the best free similarity data available, and its tag
corpus is what makes the learning loop work at all. ListenBrainz needs no key but has
sparser similarity outside indie/rock and much weaker tags.

**Cost:** an API key you have to create. Sixty seconds, no approval queue.

---

### D3 — No audio playback

Review is text plus cover art. Chosen for speed: a 30s preview sets a floor of several
seconds per track, and the target here is sub-second.

**Consequence:** the tool only works for music you can judge by name and reputation.
That's the right trade for this playlist. If it turns out you're rejecting things you'd
have liked on hearing, iTunes Search API gives free previews with no auth and can be
added without touching anything else.

---

### D4 — Append to the source playlist, after proving the write path

Accepts ultimately go into **H-TLM-MAO Road Trip 2026** itself (`0I09L4sCprfY1uLZ2etb4a`).
Until phases 1–5 have run clean, `DEST_PLAYLIST_ID` points at a throwaway.

**Consequence:** the playlist is both seed and destination, so the frontier drifts toward
what you keep. That's desirable — it's the compounding effect — but it means exploration
has to be deliberate, which is why the batch reserves 6 of 20 cards for it.

---

### D5 — Zero dependencies, Node 25

`node:sqlite` is built in and stable from Node 22; `fetch` and `node:http` cover the
rest. Result: `node server.js` runs on a fresh clone with no install step, no
`node_modules`, no lockfile, no venv.

**Rejected:** Python + FastAPI (needs a venv and pip, and `uv` isn't installed here);
anything with a bundler (a build step for a single HTML page is a bad trade).

**Consequence:** pinned to Node ≥22. Fine — this machine has 25.

---

### D6 — PKCE, no client secret

Authorization Code + PKCE. Nothing worth stealing sits on disk, and the repo can be
public without care.

**Consequence:** access tokens are short-lived and refresh on `401`. Every Spotify call
goes through one wrapper that handles the retry, rather than each call site remembering.

---

### D7 — Keystrokes never touch the network

The client holds a buffer and an outbox; the server's three jobs run on their own
intervals. This is the constraint the whole architecture is arranged around.

**Consequence:** accepts land in Spotify seconds later, in batches. Stated up front as
acceptable. It also means votes must be durable client-side until acknowledged — hence
the outbox and the `sendBeacon` flush on unload.

---

### D8 — Logistic regression, not embeddings

A few hundred to a few thousand votes over sparse tag features is where linear models
are strongest, and the weights are directly readable — you can check what it learned
instead of trusting it.

**Rejected:** audio embeddings (needs the audio), matrix factorisation (one user, no
co-occurrence matrix), an LLM scorer (a network call per candidate, for a job a dot
product does).

---

### D9 — Public repo

No secrets are committed: `.env`, `token.json`, and `data/` are all gitignored. The repo
does disclose playlist IDs and, once `data/` exists locally, your taste history stays
local only.
