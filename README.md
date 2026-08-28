# spotify-playlist-builder

A one-key-per-track review tool for growing a Spotify playlist.

Seeded from **H-TLM-MAO Road Trip 2026**, it branches out via Last.fm similarity,
shows you one candidate at a time, and you hit **←** or **→**. That's the whole loop.
Accepted tracks get written to Spotify in the background; you never wait on the network.

It learns. Every accept and reject retrains a small on-line model over Last.fm tags,
artists, and eras, and the queue re-sorts itself so the next hour of review is better
than the last.

## Why it looks like this

Spotify deprecated the endpoints this tool would obviously have used. As of
2024-11-27, apps created after that date get `403` on `/recommendations`,
`/related-artists`, `/audio-features`, and `/audio-analysis`, and `preview_url`
returns `null`. So:

- **Discovery** comes from Last.fm, not Spotify.
- **Taste modelling** uses Last.fm tags, not Spotify audio features.
- **Spotify's role** is narrowed to: read the seed playlist, resolve a candidate to a
  track ID, hand back cover art, and append accepts.

See [docs/DECISIONS.md](docs/DECISIONS.md) for the full reasoning.

## Quickstart

```bash
cp .env.example .env   # then fill in the two keys — see docs/SETUP.md
node server.js
```

Open <http://127.0.0.1:8888>, approve the Spotify prompt once, and start reviewing.

Zero dependencies. No `npm install`, no build step, no venv. Node 25's built-in
`node:sqlite`, `fetch`, and `node:http` cover everything.

## Keys

| Key | Action |
|---|---|
| `→` | Accept — queued for the playlist |
| `←` | Reject |
| `↓` | Skip — no signal either way, may resurface |
| `x` | Ban artist — never show this artist again |
| `z` | Undo last vote |
| `?` | Help overlay |

## Docs

- [docs/SETUP.md](docs/SETUP.md) — the two accounts you have to create yourself
- [docs/PLAN.md](docs/PLAN.md) — phased build plan, each phase independently runnable
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) — components and data flow
- [docs/DATA_MODEL.md](docs/DATA_MODEL.md) — SQLite schema
- [docs/RANKING.md](docs/RANKING.md) — how the accept/reject learning works
- [docs/DECISIONS.md](docs/DECISIONS.md) — decision log
