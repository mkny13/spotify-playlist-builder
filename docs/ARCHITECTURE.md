# Architecture

One Node process, one SQLite file, one HTML page. No build step, no framework, no
dependencies.

```
                 ┌─────────────────────────────────────────┐
   ← / →         │  browser: static/index.html             │
  keystroke ────▶│  • card buffer (20 cards, covers        │
                 │    preloaded via new Image())           │
                 │  • outbox[] of unsent votes             │
                 └───────┬──────────────────────▲──────────┘
                POST /api/votes (batched)  GET /api/cards?n=20
                         │                      │
                 ┌───────▼──────────────────────┴──────────┐
                 │  server.js  (node:http)                 │
                 └───┬─────────────┬──────────────┬────────┘
                     │             │              │
              ┌──────▼─────┐ ┌─────▼──────┐ ┌─────▼───────┐
              │ scout      │ │ ranker     │ │ writer      │
              │ (interval) │ │ (on votes) │ │ (interval)  │
              └──────┬─────┘ └─────┬──────┘ └─────┬───────┘
                     │             │              │
                 Last.fm       (in-process)   Spotify
                 Spotify search                playlist append
                     │             │              │
                 ┌───▼─────────────▼──────────────▼───────┐
                 │  data/crate.db  (node:sqlite, WAL)     │
                 └────────────────────────────────────────┘
```

## The one rule

**A keystroke never touches the network.** Everything else is negotiable; this isn't.
Review speed is the product. If the card advance ever awaits a `fetch`, the tool has
failed at its only job.

This forces the shape of everything below: the client holds a buffer, votes go into an
outbox, and all three server jobs run on their own clocks.

## Client

`static/index.html` — one file, vanilla JS, no framework.

**Card buffer.** Holds ~20 candidates. On load and whenever the buffer drops below 10,
it fetches the next batch in the background. Each card's cover is preloaded with
`new Image()` the moment it enters the buffer, so by the time it renders the image is in
the browser cache and paints in the same frame.

**Keystroke path.** `keydown` → push `{trackId, verdict, ts}` onto `outbox` → advance
`cursor` → render next card from buffer. Synchronous, no `await`, no layout thrash.
Budget is one frame.

**Outbox.** Flushed by `POST /api/votes` every 400ms or when it hits 10 entries,
whichever comes first. Fire-and-forget. On failure the entries stay in the outbox and go
out with the next flush. On `beforeunload` it flushes with `navigator.sendBeacon`, which
survives the page closing.

**Undo.** `z` pops the last entry. If it's still in the outbox it's simply removed and
never happened. If it's already sent, a compensating `{verdict: "undo"}` goes out. The
card is pushed back onto the front of the buffer. You will misfire at speed — undo isn't
a nicety.

**Rendering.** Two stacked card elements that swap, not a re-render. Artist and title
are `textContent` assignments; the cover is a `src` swap to an already-cached URL.

## Server jobs

All three run in the one process on `setInterval`. No queue, no worker threads — SQLite
in WAL mode handles the concurrency, and the work is I/O-bound anyway.

### scout — keeps candidates coming

Runs every 20s, and immediately when the unserved pool drops below 200.

1. Pick expansion seeds: source playlist tracks, plus everything you've **accepted**
   (accepts are the strongest signal about where to dig next).
2. For each unexpanded seed, call Last.fm `track.getSimilar` and `artist.getSimilar` →
   `artist.getTopTracks`.
3. Resolve each result to a Spotify track ID via `/v1/search` with
   `q=track:"…" artist:"…"`. Cache the resolution forever, keyed on normalized
   artist+title — the same candidate arrives from many seeds.
4. Insert into `candidates`, deduped. Mark the seed expanded.

Every Last.fm response is cached in `lastfm_cache` with its URL as the key, so restarts
and re-expansions are free.

### ranker — orders the queue

Runs after every vote batch. Retrains the model (a few ms — see
[RANKING.md](RANKING.md)) and rescores unserved candidates. Scoring the whole pool is a
single pass over a few thousand rows; there's no reason to be cleverer than that.

### writer — appends to Spotify

Runs every 10s. Takes accepted-but-unwritten track URIs, `POST`s up to 100 at a time to
`/v1/playlists/{id}/tracks`, marks them written. Lag here is invisible and explicitly
fine. On `429` it honours `Retry-After` and tries again next tick; rows stay unwritten
until Spotify confirms, so nothing is lost on a crash.

## HTTP surface

| Route | Purpose |
|---|---|
| `GET /` | the review page |
| `GET /api/cards?n=20` | next N candidates, highest-scoring first, marked served |
| `POST /api/votes` | batch of votes; returns immediately, ranker runs after |
| `GET /api/stats` | counts, accept rate, queue depth, unwritten backlog |
| `GET /login` | starts the PKCE flow |
| `GET /callback` | PKCE redirect target; stores the refresh token |

## Auth

Authorization Code + PKCE. No client secret, so nothing worth leaking sits on disk.
Access token is held in memory and refreshed on `401` with a single retry; the refresh
token persists in `token.json` (gitignored).

Scopes: `playlist-modify-public`, `playlist-modify-private`, `playlist-read-private`.

## Failure behaviour

- **Last.fm down** — scout logs and backs off; you keep reviewing the existing pool.
- **Spotify writes failing** — accepts pile up in SQLite as unwritten and drain when it
  recovers. Review is unaffected.
- **Server restart** — every vote is already durable in SQLite. The buffer refills and
  you carry on.
- **Pool exhausted** — the UI says so rather than showing an empty card, and the scout
  widens (deeper Last.fm neighbours, lower similarity floor).
