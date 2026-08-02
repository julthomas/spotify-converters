# spotify-journey

Shuffle a Spotify playlist into a *journey* instead of a flat random order.

The shuffle is constrained, not free:

- **It builds an arc.** The playlist follows a target intensity curve — an
  inviting opener, a build, a climax, a landing — rather than scattering the
  loud tracks at random.
- **Transitions stay smooth.** Consecutive tracks are chosen to be close in
  intensity, texture and tempo (including half/double-time matches), and in
  compatible keys on the Camelot wheel.
- **A break after a heavy streak is rewarded, not punished.** The sequencer
  carries a "heat" value that rises on hard-hitting tracks and drains on calm
  ones. Once heat is high, a big drop into something quiet stops costing and
  starts paying — and it pays more when the landing track is melancholic,
  acoustic, or a laid-back rap over a downbeat instrumental. Coming back up
  afterwards is done progressively rather than in one slam.

```
  actual    1 │▆▅▄▅▅▅▆▇▆▇██▃▄▅▆▇▇██▆█▂▂▁▁▁▁▁
  target      │▃▄▄▄▅▅▆▆▆▇▇▆▅▃▃▅▇▇██▇▅▃▂▂▂▂▂▂
```

## Setup

### 1. Spotify credentials

Create an app at <https://developer.spotify.com/dashboard>, then copy the
client ID and secret.

```
./spotify-journey --dump-config > ~/.config/spotify-journey.conf
$EDITOR ~/.config/spotify-journey.conf
```

Deezer is queried through its public read-only API for tempo data, which needs
no credentials — unlike `spotify2deezer`, this script never writes to Deezer
and needs **no ARL cookie**.

### 2. Redirect URI (only to write playlists back)

`--dry-run` needs nothing more. To actually create a playlist, the script
needs your user account, so add this redirect URI to your app settings:

```
http://127.0.0.1:8888/callback
```

Spotify rejects `http://localhost`; the `127.0.0.1` literal is required. The
first write opens a browser once, then the refresh token is cached in
`~/.cache/spotify-journey/`.

### 3. Dependencies

```
pip install requests
```

## Usage

```
./spotify-journey <playlist-url-or-id> [options]
```

Preview without touching anything:

```
./spotify-journey https://open.spotify.com/playlist/xxxx --dry-run
```

Create a new playlist with the journey order:

```
./spotify-journey xxxx -o "Road trip"
```

Reorder the original playlist in place (the previous order is backed up to
`~/.cache/spotify-journey/` first):

```
./spotify-journey xxxx --in-place
```

### Arc profiles

| `--arc` | Shape |
| --- | --- |
| `wave` (default) | build, breathe, build higher, land soft |
| `ascent` | one long climb to a late climax |
| `sunset` | start hot, wind down |
| `rollercoaster` | more peaks, deeper valleys |

### Keeping the opener and the closer

```
./spotify-journey xxxx --keep-first --keep-last
```

| Option | Effect |
| --- | --- |
| `--keep-first` | The playlist's current first track stays the opener; everything after it is shuffled. |
| `--keep-last` | The playlist's current last track stays the closer. |

Both are independent, and the pinned tracks are shown with `← kept`.

`--keep-last` does more than pin a position: it stops the arc from winding
down. Normally the journey lands softly at the end, which would leave a calm
closer following an already calm track — no contrast. With `--keep-last` the
arc holds its height right up to the final slot, so the pinned closer arrives
as a deliberate rupture. It is still scored by the ordinary break rule, so
the drop into it is rewarded exactly like an earned breather.

### Tuning

| Option | Effect |
| --- | --- |
| `--seed N` | Same seed = same journey. The seed used is printed after every run. |
| `--peaks N` | Number of peaks (default: one per ~16 tracks). |
| `--smoothness F` | How hard abrupt transitions are punished (default 1.0). |
| `--drama F` | How strongly a break after a heavy streak is rewarded (default 1.0). |
| `--variety F` | Randomness of the shuffle (default 1.0). Raise it if reruns feel too alike. |
| `--restarts N` | Independent attempts, lowest cost wins (default 5 on small playlists). |

Each run prints the seed it used, so a result you like can be reproduced
exactly:

```
Reproduce this exact order with: --seed 812345 --arc wave
```

## Reading the output

```
   #  level         val   bpm  key  track
  20  ████████  ▲ 0.50   150  10B  Just Blaze, Baauer — Higher
  21  █████░░░ ▼▼ 0.66   166   1B  Party Favor — Wait A Minute   ← breather
```

- **level** — intensity *relative to this playlist*. A playlist that lives
  entirely between 0.70 and 0.90 absolute intensity still has a loudest and a
  quietest track, and the arc is matched against that internal range.
- **val** — valence: low is dark/melancholic, high is bright.
- **▲ / ▼** — a rise or fall in intensity. **▼▼** marks an earned breather:
  a deliberate drop after a sustained heavy streak.
- **—** in the bpm or key column means the value is genuinely unknown; it is
  never invented, so those tracks simply skip the tempo and key rules.

## Where the audio features come from

Spotify's `/audio-features` endpoint returns **403 for every app created after
2024‑11‑27**, so the energy, valence and tempo values it used to serve are not
available. The script resolves them through a fallback chain instead:

1. **ReccoBeats** by Spotify track ID — the full Spotify feature set.
2. **ReccoBeats title search** for tracks it did not resolve by ID, confirmed
   against artist name and duration before being trusted.
3. **Deezer** by ISRC — real tempo and loudness only.
4. **Spotify artist genres** — genre priors, as a last resort.

Every result is cached in `~/.cache/spotify-journey/features.json`
(`--no-cache` to bypass).

Coverage is the main limitation. On playlists of established music it runs
around 75–90%; on very obscure or very recent independent releases it can be
far lower, and the run reports the breakdown:

```
Feature sources: 22 exact, 5 matched, 2 partial, 0 estimated.
```

If fewer than half the tracks have real features, the script says so — the
journey is only as good as the data behind it.
