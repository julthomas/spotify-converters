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

## How the ordering is scored

The sequencer assigns a **cost** to every candidate ordering and searches for
the lowest one. Each criterion is one term of that sum, and they fall into
three families.

| Criterion | Weight | Kind | What it looks at |
| --- | --- | --- | --- |
| `smooth` | 3.20 | pair | intensity gap between two consecutive tracks |
| `artist` | 2.50 | window | artist/album repetition across 5 tracks |
| `drop` | −1.30 | pair | **bonus** for a break after a heavy streak |
| `relaunch` | 1.10 | pair | climbing back too abruptly after a calm passage |
| `arc` | 1.00 | position | fit to the journey curve |
| `texture` | 0.60 | pair | change of instrumentation |
| `tempo` | 0.55 | pair | BPM compatibility |
| `valence` | 0.35 | position | fit to the mood curve |
| `key` | 0.22 | pair | harmonic compatibility |

### Position criteria — "does this track belong *here*?"

**`arc` (1.00)** — The heart of the journey. Cost is `(level − target[i])²`,
where *level* is intensity rescaled onto the playlist's own range. Squaring
tolerates small deviations and punishes large ones hard. It is multiplied by
the track's feature *confidence*, so a track whose intensity was guessed from
genre is constrained less — it floats instead of being forced into a slot.

**`valence` (0.35)** — Same idea on the dark ↔ bright axis. The target curve
stays neutral around the peaks, but in the valleys it alternates between 0.24
(melancholic) and 0.68 (warm) so the rest points don't all feel alike. Also
weighted by confidence.

### Pair criteria — "does B follow A well?"

**`smooth` (3.20)** — The dominant term: `max(0, |Δlevel| − 0.13)²`. That
**0.13 is a dead zone** — any gap below 13% of the range costs nothing at all;
beyond it the penalty grows quadratically. Scaled by `--smoothness`.

**`drop` (−1.30)** — The only **negative** term in the model, and the one that
implements the break rule. It fires only when intensity falls *and* heat is
above 0.75, i.e. after roughly three sustained tracks. Value is
`−1.30 × fall × hotness × (0.5 + rest_quality)`. Two things matter here: a
steeper fall pays more (capped at 0.7), and when this fires the `smooth`
penalty above is **not applied at all** — the break is exempt from the
smoothness rule. `rest_quality` blends calm, melancholy, acousticness and
laid-back rap, so a melancholic landing pays more than a merely quieter one.
Scaled by `--drama`.

**`relaunch` (1.10)** — The guard on the way out of a rest. If heat has drained
to zero (a calm passage) and the rise exceeds +0.40, the cost is
`1.10 × (Δ − 0.40)` — linear, not squared. This is what stops the sequence
jumping straight from a ballad to a peak; it climbs back in steps.

**`tempo` (0.55)** — Relative BPM gap, taking the best of seven ratios: 1, 2,
½, 3/2, ⅔, ¾, 4/3. A 75 BPM track and a 150 BPM one therefore count as
matched (double time), as does a 3-against-2 relationship. Capped at 0.4, and
**skipped entirely** when either BPM is unknown.

**`texture` (0.60)** — `max(0, |Δacousticness| − 0.45)`. The dead zone is very
wide, so only a genuinely brutal change of instrumentation (wall of synths →
lone acoustic guitar) is penalised. In practice this term rarely fires.

**`key` (0.22)** — Camelot wheel distance (see *Reading the output*). The
weakest term in the model.

### Window criterion

**`artist` (2.50)** — Looks back over the previous 5 tracks. For each one that
shares an artist: `2.50 × weight`, where the weight is 1.0 for the adjacent
track and decays to 0.2 at five tracks away. A shared album with different
artists costs 40% of that. This is the second-strongest term, and it is what
stops tracks by the same artist from clustering.

### What the weights actually amount to

The weights are **not directly comparable**, because the dead zones and the
squaring change the scale completely. In practice:

| Situation | Effective cost |
| --- | --- |
| Two tracks by the same artist side by side | **2.50** |
| An intensity jump of 0.40 | 3.20 × (0.27)² = **0.23** |
| Sitting 0.30 off the journey curve | 1.00 × (0.30)² = **0.09** |
| Maximally incompatible keys | **0.22** |
| An intensity jump of 0.20 | 3.20 × (0.07)² = **0.016** |

So despite its 3.20 weight, `smooth` stays mild on ordinary gaps — its dead
zone makes it permissive. The real tyrant of the model is `artist`: repeating
an artist costs more than any musical awkwardness, which is deliberate.

### Outside the cost: exploration

`topk = 6` and `temperature = 0.09` penalise nothing. They make the
construction draw at random among the 6 best candidates at each position
(softmax) instead of always taking the first. That is what makes this a
*shuffle* rather than a deterministic sort, and it is what `--variety`
controls.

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
