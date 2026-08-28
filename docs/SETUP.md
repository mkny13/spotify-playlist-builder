# Setup

Two things only you can do. Both take about five minutes total.

## 1. Spotify app

1. Go to <https://developer.spotify.com/dashboard> and log in as **mkny13**.
2. **Create app**. Name and description don't matter.
3. **Redirect URI** — this must be exactly:

   ```
   http://127.0.0.1:8888/callback
   ```

   Spotify rejects `http://localhost:8888/callback` as of 2025. It has to be the
   loopback IP literal. If you change `PORT` in `.env`, change it here too.
4. Under **APIs used**, tick **Web API**.
5. Save, then copy the **Client ID** into `.env` as `SPOTIFY_CLIENT_ID`.

You do **not** need the client secret. The app uses Authorization Code + PKCE, which
is designed for exactly this case — a local app that can't keep a secret. Leave the
secret in the dashboard and don't paste it anywhere.

The app stays in **development mode**, which is fine: development mode allows up to 25
users and you are the only one. Do not request a quota extension; it triggers a review
process you don't need.

## 2. Last.fm API key

1. Go to <https://www.last.fm/api/account/create>.
2. Fill in anything for name and description. Callback URL can be blank.
3. Submit. The key is issued instantly — no approval queue.
4. Copy the **API key** into `.env` as `LASTFM_API_KEY`.

Ignore the shared secret. The endpoints used here (`track.getSimilar`,
`artist.getSimilar`, `artist.getTopTracks`, `track.getTopTags`) are all unauthenticated
read methods that need only the key.

## 3. Destination playlist

While testing, point `DEST_PLAYLIST_ID` at a throwaway playlist so a bug can't scribble
on the real one:

1. In Spotify, create an empty playlist called something like `zz-test-sink`.
2. Copy its ID out of the share URL — the part after `/playlist/` and before `?`.
3. Put it in `.env` as `DEST_PLAYLIST_ID`.

Once the write path has proven itself, set
`DEST_PLAYLIST_ID=0I09L4sCprfY1uLZ2etb4a` to append straight into the road trip
playlist. The tool re-reads the destination's existing tracks on startup, so flipping it
over will not produce duplicates.

## 4. First run

```bash
node server.js
```

On first launch the browser opens a Spotify consent screen requesting
`playlist-modify-public`, `playlist-modify-private`, and `playlist-read-private`.
Approve it once. The refresh token lands in `token.json` (gitignored) and you won't be
asked again.

## Rate limits worth knowing

- **Last.fm**: roughly 5 requests/second per key is safe. The candidate worker throttles
  itself well under this and caches every response in SQLite, so a re-run costs nothing.
- **Spotify**: rate limits are computed over a rolling 30-second window and are not
  published as a number. Search calls during resolution are the hot path; they're cached
  permanently by normalized artist+title. A `429` carries a `Retry-After` header, which
  the client honours rather than guessing.
