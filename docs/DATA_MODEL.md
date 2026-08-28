# Data model

One SQLite file: `data/crate.db`. Opened with `node:sqlite`, WAL mode, `synchronous =
NORMAL`. Gitignored — it's local state, and it holds your taste history.

```sql
PRAGMA journal_mode = WAL;
PRAGMA synchronous  = NORMAL;

-- Every track we know about, whether from the seed playlist or discovered.
CREATE TABLE IF NOT EXISTS tracks (
  id            TEXT PRIMARY KEY,        -- spotify track id
  uri           TEXT NOT NULL,
  title         TEXT NOT NULL,
  artist        TEXT NOT NULL,           -- primary artist, display form
  artist_id     TEXT,                    -- spotify artist id
  album         TEXT,
  cover_url     TEXT,                    -- 300px image from the track object
  release_year  INTEGER,
  popularity    INTEGER,                 -- spotify 0-100, still available post-2024
  norm_key      TEXT NOT NULL,           -- normalized "artist|title" for dedupe
  in_source     INTEGER NOT NULL DEFAULT 0,
  added_at      INTEGER NOT NULL
);
CREATE UNIQUE INDEX IF NOT EXISTS tracks_norm ON tracks(norm_key);
CREATE INDEX        IF NOT EXISTS tracks_artist ON tracks(artist_id);

-- Last.fm tags, the feature space for the model.
CREATE TABLE IF NOT EXISTS tags (
  entity_type TEXT NOT NULL,             -- 'track' | 'artist'
  entity_key  TEXT NOT NULL,             -- track id, or normalized artist name
  tag         TEXT NOT NULL,
  weight      INTEGER NOT NULL,          -- last.fm 0-100
  PRIMARY KEY (entity_type, entity_key, tag)
);
CREATE INDEX IF NOT EXISTS tags_tag ON tags(tag);

-- The review pool.
CREATE TABLE IF NOT EXISTS candidates (
  track_id    TEXT PRIMARY KEY REFERENCES tracks(id),
  source_seed TEXT,                      -- which track/artist surfaced it
  hops        INTEGER NOT NULL DEFAULT 1,-- graph distance from the seed playlist
  lastfm_match REAL,                     -- last.fm similarity 0-1
  score       REAL,                      -- model output, set by the ranker
  served_at   INTEGER,                   -- NULL = never shown
  discovered_at INTEGER NOT NULL
);
CREATE INDEX IF NOT EXISTS cand_queue ON candidates(served_at, score DESC);

-- Your verdicts. Append-only; undo writes a row rather than deleting one.
CREATE TABLE IF NOT EXISTS votes (
  id         INTEGER PRIMARY KEY AUTOINCREMENT,
  track_id   TEXT NOT NULL REFERENCES tracks(id),
  verdict    TEXT NOT NULL,              -- accept | reject | skip | ban | undo
  ts         INTEGER NOT NULL,
  ms_on_card INTEGER,                    -- dwell time; a weak confidence signal
  written_at INTEGER                     -- accepts only: when spotify confirmed
);
CREATE INDEX IF NOT EXISTS votes_track   ON votes(track_id);
CREATE INDEX IF NOT EXISTS votes_pending ON votes(verdict, written_at);

-- Artists you never want to see again.
CREATE TABLE IF NOT EXISTS banned_artists (
  artist_id TEXT PRIMARY KEY,
  name      TEXT,
  ts        INTEGER NOT NULL
);

-- Seeds the scout has already expanded, so it doesn't redo work.
CREATE TABLE IF NOT EXISTS expanded (
  seed_type TEXT NOT NULL,               -- 'track' | 'artist'
  seed_key  TEXT NOT NULL,
  ts        INTEGER NOT NULL,
  PRIMARY KEY (seed_type, seed_key)
);

-- Raw Last.fm responses, keyed by request URL. Makes re-runs free.
CREATE TABLE IF NOT EXISTS lastfm_cache (
  url      TEXT PRIMARY KEY,
  body     TEXT NOT NULL,
  fetched_at INTEGER NOT NULL
);

-- Spotify search results, keyed by normalized artist+title.
-- Negative results cached too: track_id NULL means "not on Spotify, stop looking".
CREATE TABLE IF NOT EXISTS resolutions (
  norm_key  TEXT PRIMARY KEY,
  track_id  TEXT,
  resolved_at INTEGER NOT NULL
);

-- Learned model weights, so restarts don't start cold.
CREATE TABLE IF NOT EXISTS model (
  feature TEXT PRIMARY KEY,
  weight  REAL NOT NULL
);
```

## Notes

**`norm_key` is what stops duplicates.** Lowercase, strip accents, drop everything in
brackets (`(Remastered 2011)`, `- Live at Wembley`, `(feat. …)`), collapse whitespace,
join as `artist|title`. Last.fm and Spotify disagree constantly about track titles, and
without this you'd review the same song five times in different masterings.

**Votes are append-only.** Undo writes an `undo` row rather than deleting the original.
The effective verdict for a track is its latest non-`undo` row, with an `undo`
neutralising the row before it. This keeps the write path a pure insert, so a vote batch
can never lose to a race with the ranker.

**Negative resolution caching matters.** Plenty of Last.fm results simply aren't on
Spotify. Without caching the misses, the scout re-searches the same dead ends forever
and burns the rate limit.

**Dwell time is recorded but starts unused.** If sub-400ms verdicts turn out to be noisy
misfires, it's there to downweight them. Don't build on it until the data says so.
