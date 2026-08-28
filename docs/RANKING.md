# Ranking and learning

The goal is narrow: given a few thousand pending candidates, put the ones you're most
likely to accept at the front, without collapsing into a single sound.

## What we can't use

Spotify's `/audio-features` (danceability, energy, valence, tempo…) is `403` for apps
created after 2024-11-27. That's the feature set every "learn my taste" tutorial
assumes, and it isn't available. So the model runs on what's free and still open:

| Signal | Source | Why it earns its place |
|---|---|---|
| Tags | Last.fm `track.getTopTags`, `artist.getTopTags` | The workhorse. Crowd-labelled genre, mood, era. Sparse, high-dimensional, exactly what a linear model wants. |
| Artist identity | Spotify | You often accept or reject at the artist level, and it's the single most predictive feature. |
| Era | release year → decade bucket | Road-trip playlists tend to have a temporal centre of gravity. |
| Popularity | Spotify `popularity` (still available) | Separates "deep cut" from "radio staple". You may lean hard either way. |
| Obscurity | Last.fm listener count | Same axis from a second angle; they disagree usefully. |
| Graph position | hops from seed, Last.fm match score | A cheap prior before any of your votes exist. |

## Model

Online logistic regression over hashed sparse features. Accept = 1, reject = 0; skip and
ban don't train (ban is a hard filter, skip is genuinely no signal).

Features, all binary except where noted:

```
tag:<tag>              for each Last.fm tag on the track or artist, weight/100
artist:<artist_id>
decade:<1970|1980|…>
pop:<bucket>           popularity in bands of 20
listeners:<bucket>     log10 of Last.fm listeners, floored
hops:<n>
bias
```

Update rule is plain SGD, `lr = 0.05`, L2 `1e-4`, one pass per new vote plus a short
replay over recent history so early votes don't get forgotten:

```
p = sigmoid(w · x)
w -= lr * ((p - y) * x + l2 * w)
```

Weights persist in the `model` table. Training on a few hundred votes is single-digit
milliseconds; there is no reason to batch it or move it off-thread.

**Why logistic regression and not something bigger.** The dataset is a few hundred to a
few thousand votes with tens of thousands of sparse features. That is exactly where a
linear model is at its best and where anything heavier overfits and becomes
uninspectable. It also means you can read the weights directly — `GET /api/stats`
exposes the top positive and negative features, so "it learned I hate 2010s indie folk"
is a fact you can check rather than a vibe.

## Cold start

Before ~20 votes the model is noise. Until then, rank by prior only:

```
prior = 0.6 * lastfm_match + 0.25 * (1/hops) + 0.15 * (popularity/100)
```

Then blend it out as evidence accumulates, where `n` is the number of training votes:

```
confidence = min(1, n / 50)
score = confidence * model_p + (1 - confidence) * prior
```

## Exploration

Pure exploitation kills the tool. If it only ever serves the highest-scoring track, it
finds the tightest cluster around what you already like and you review 400 songs by
adjacent bands. That's the opposite of "branch out".

So each batch of 20 is built as:

- **14 exploit** — top scorers.
- **4 explore** — sampled from the mid-score band (40th–80th percentile), biased toward
  tags you have *few* votes on. This is where genuinely new territory comes from.
- **2 wildcard** — uniform random from the pool, ignoring score entirely.

Within a batch, no more than 2 tracks by the same artist, and cards are shuffled so the
exploit/explore split isn't visible as a rhythm.

## Hard filters, applied before scoring

These beat the model unconditionally:

1. Artist in `banned_artists` → never.
2. Track already in the source or destination playlist → never.
3. Track already voted on (excluding neutralised undos) → never.
4. `norm_key` already served this session → never (kills remaster twins).

## Feedback into discovery

Ranking reorders what exists; the scout decides what exists at all. Accepts feed back as
expansion seeds, so the frontier grows toward what you're keeping. Rejects don't prune
the graph — an artist you rejected once may still be a useful bridge to something you'd
love — but they do drop that artist's other tracks down the queue via the model, which
is the right strength of signal.

## Evaluating it

The honest test is whether **accept rate rises over a session**. `GET /api/stats`
reports it in blocks of 50 votes. If block 6 isn't beating block 1, the learning isn't
working and no amount of architecture will hide it.

Watch for the failure mode where accept rate rises *because* the pool collapsed into one
artist cluster. Track distinct accepted artists per block alongside accept rate; if
accept rate climbs while artist diversity falls, raise the explore fraction.
