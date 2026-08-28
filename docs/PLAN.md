# Build plan

Six phases. Every phase ends with something you can actually run, and each is a sane
stopping point — if you lose interest at phase 3 you still have a working tool.

Ordering principle: **prove the write path before building the fun part.** The thing
most likely to waste an evening is Spotify auth, so it goes first, on a throwaway
playlist.

---

## Phase 0 — Repo skeleton
*Done. This commit.*

Docs, `.gitignore`, `.env.example`. No code yet.

---

## Phase 1 — Auth and a proven write
**Ship:** `node server.js`, approve the consent screen, and a hardcoded track appears in
the test playlist.

- PKCE flow: `/login` builds the challenge, `/callback` exchanges the code.
- Persist the refresh token to `token.json`; refresh on `401` with one retry.
- `GET /api/whoami` returns your display name — the "auth works" smoke test.
- A `--smoke` flag that appends one known track URI to `DEST_PLAYLIST_ID` and exits.

**Check:** the track is in `zz-test-sink`. Kill the server, restart, and confirm it
doesn't ask you to log in again.

**Watch for:** the redirect URI must be `http://127.0.0.1:8888/callback` in both the
dashboard and the code, character for character. This is the single most common
time sink in the whole build.

---

## Phase 2 — Seed ingest and schema
**Ship:** the seed playlist is in SQLite with covers and tags.

- Create `data/crate.db` and apply the schema from [DATA_MODEL.md](DATA_MODEL.md).
- Page through `/v1/playlists/{SOURCE}/tracks` (100 at a time) into `tracks`, with
  `in_source = 1`.
- Implement `normKey()` and unit-check it against the nasty cases: `(Remastered)`,
  `- Live`, `feat.`, accents, `&` vs `and`.
- Pull Last.fm top tags for every seed track and artist into `tags`.

**Check:** row counts match the playlist length, and `SELECT tag, count(*) … GROUP BY
tag ORDER BY 2 DESC LIMIT 20` reads like an honest description of the playlist. If it
doesn't, tag fetching is broken and everything downstream inherits the problem.

---

## Phase 3 — Scout
**Ship:** a few thousand resolved candidates in the pool.

- Last.fm `track.getSimilar` and `artist.getSimilar` → `artist.getTopTracks` per seed.
- Resolve to Spotify via `/v1/search`, caching hits *and* misses in `resolutions`.
- Dedupe on `norm_key`; drop anything already `in_source`.
- Cache every Last.fm response body in `lastfm_cache`.
- Throttle: ≤4 req/s to Last.fm, and honour Spotify's `Retry-After` on `429`.

**Check:** `SELECT count(*) FROM candidates` is in the low thousands after one pass, and
spot-checking 10 rows shows plausible neighbours, not noise. Re-running should issue
almost no network calls — if it does, the cache isn't working.

---

## Phase 4 — The review UI
**Ship:** the actual tool. This is the phase that matters.

- `GET /api/cards?n=20` — score-ordered, marks rows served.
- `static/index.html` — card buffer, cover preloading, keydown handler, outbox.
- `POST /api/votes` — batch insert, returns immediately.
- Undo on `z`, ban on `x`, skip on `↓`.
- `beforeunload` → `sendBeacon` flush.

**Check:** hold `→` down. Cards must blur past with no stutter, no flash of missing
cover, no dropped votes. Then verify `SELECT count(*) FROM votes` matches how many times
you actually pressed a key. Getting this to feel instant *is* the product; if it feels
laggy, fix it here rather than moving on.

**Watch for:** key repeat firing faster than render. Guard on the buffer, not on a
timer.

---

## Phase 5 — Background writer
**Ship:** accepts land in Spotify without you noticing.

- Every 10s, take unwritten accepts, `POST` up to 100 URIs, stamp `written_at`.
- Honour `Retry-After`; leave rows unwritten on failure so nothing is lost.
- Show unwritten backlog in the UI corner — small, non-intrusive.

**Check:** review 30 tracks fast, watch them appear in the test playlist within ~10s,
and confirm the review loop never stuttered while writes were in flight. Then kill the
server mid-batch and restart: the pending accepts should still go out.

---

## Phase 6 — Learning
**Ship:** the queue gets better as you use it.

- Feature extraction per [RANKING.md](RANKING.md).
- SGD logistic regression, weights persisted to `model`.
- Ranker reruns after each vote batch.
- Batch composition: 14 exploit / 4 explore / 2 wildcard, max 2 per artist, shuffled.
- `GET /api/stats`: accept rate per 50-vote block, distinct accepted artists per block,
  top ±20 model features.

**Check:** review 200 tracks. Accept rate in the last block should beat the first, with
artist diversity holding steady. If accept rate climbs while diversity falls, the pool
has collapsed — raise the explore fraction.

---

## Then: flip the destination

Once phases 1–5 have run clean for a full session, set
`DEST_PLAYLIST_ID=0I09L4sCprfY1uLZ2etb4a` and review straight into the road trip
playlist. Startup re-reads the destination's existing tracks, so the switch won't
duplicate anything.

---

## Explicitly not building

Recording these so they don't get relitigated mid-session:

- **No audio playback.** Decided: text and cover only, for speed.
- **No accounts, no deploy, no Docker.** It runs on your laptop, for you.
- **No React/Vite/bundler.** One HTML file. A build step would cost more than it returns.
- **No test suite** beyond `normKey()` sanity checks. This is a personal tool with a
  human in the loop on every decision.
- **No genre taxonomy of our own.** Last.fm tags are messy and good enough; curating them
  is a project in itself.
