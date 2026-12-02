# CLAUDE.md

Context for coding sessions in this repo.

## What this is

A personal, local, single-user tool for reviewing candidate tracks one at a time with
arrow keys and appending the accepted ones to a Spotify playlist. Quick and dirty is the
brief. It runs on one laptop, for one person.

## The one invariant

**A keystroke never awaits the network.** Review speed is the entire product. If a change
makes the card advance depend on a `fetch`, the change is wrong regardless of how much
cleaner it looks. Client buffers cards; votes go to an outbox; the server's jobs run on
their own intervals.

## Stack

Node ≥22, zero dependencies. `node:sqlite`, built-in `fetch`, `node:http`. One HTML file
in `static/`, vanilla JS, no framework, no build step.

**Do not add a dependency without being asked.** Not a router, not an ORM, not a test
framework, not React. The constraint is deliberate — see D5 in
[docs/DECISIONS.md](docs/DECISIONS.md).

## Layout

```
server.js        http server, routes, the three interval jobs
lib/spotify.js   auth (PKCE), token refresh, api wrapper with 429 handling
lib/lastfm.js    similarity and tags, cached in sqlite
lib/db.js        schema, migrations, queries
lib/rank.js      feature extraction, sgd, batch composition
static/index.html  the entire ui
data/crate.db    local state — gitignored
```

## Before writing code

Read [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) and the phase you're on in
[docs/PLAN.md](docs/PLAN.md). The phases are ordered so each ends somewhere runnable;
don't skip ahead to phase 6 because it's the interesting one.

## Constraints you'll otherwise trip over

- **Spotify's `/recommendations`, `/related-artists`, `/audio-features`, and
  `/audio-analysis` return 403** for apps created after 2024-11-27, and `preview_url` is
  `null`. Don't reach for them. D1 explains the workarounds.
- **The redirect URI must be `http://127.0.0.1:8888/callback`** — the loopback IP, not
  `localhost`. Spotify rejects `localhost`.
- **Last.fm and Spotify disagree about track titles constantly.** Everything dedupes on
  `normKey()`. If duplicates start appearing in review, that function is the suspect.
- **Cache Spotify search misses, not just hits.** Plenty of Last.fm results aren't on
  Spotify, and re-searching them burns the rate limit forever.

## Working style here

- Prefer editing one file over introducing a new layer.
- Log to stdout; there's no logging framework and doesn't need to be one.
- Never write to `SOURCE_PLAYLIST_ID` unless `DEST_PLAYLIST_ID` is explicitly set to it.
  The seed playlist is real and the user cares about it.
- Schema changes go in `lib/db.js` as additive `CREATE TABLE IF NOT EXISTS` / `ALTER
  TABLE ADD COLUMN`. There is no migration tool and `data/crate.db` holds vote history
  that can't be regenerated.
- When a decision gets made or reversed mid-session, add it to
  [docs/DECISIONS.md](docs/DECISIONS.md). That file exists so the same argument doesn't
  get had twice.

## Testing

There isn't a suite and doesn't need one — a human reviews every decision the tool makes.
The exceptions worth asserting on:

- `normKey()` against remaster/live/feat./accent cases.
- Vote durability: kill the server mid-session, restart, confirm no votes were lost.
- The writer's crash safety: rows stay unwritten until Spotify confirms.

## Finishing a task
When you finish a build or any multi-step task, end your final message with a "Manual steps for the owner" section: a numbered list of anything Mike still has to do (commit, push, deploy, decide, test), or "None".
