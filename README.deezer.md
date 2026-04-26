# spotify2deezer

Copy a Spotify playlist to Deezer.

Fetches tracks from a Spotify playlist, searches for each one on Deezer
(by ISRC first, then by artist + title as fallback), creates a new Deezer
playlist, and adds all matched tracks. Tracks not found on Deezer are
listed at the end so you know what's missing.

## Requirements

- Python 3.6+
- `requests` library

```bash
pip install requests
```

## Setup

### 1. Spotify credentials

You need a **Client ID** and **Client Secret** from the Spotify Developer Dashboard.

1. Go to <https://developer.spotify.com/dashboard> and log in with your **Premium** account
2. Click **"Create app"** -- use any name/description, set Redirect URI to `https://localhost`
3. Once created, go to **Settings** -- you'll find the **Client ID** and **Client Secret**

> **Note:** In Dev Mode (the default for new apps), you can only read playlists
> **you own or collaborate on**. Reading arbitrary public playlists requires
> Extended Quota Mode, which Spotify only grants to commercial apps with at
> least 250,000 monthly active users -- not available for personal projects.

### 2. Deezer ARL cookie

No developer app registration is needed. The script uses Deezer's internal API
authenticated with your **ARL cookie** -- a session token extracted from your
browser.

To get your ARL:

1. Open <https://www.deezer.com> in your browser and **log in**
2. Open Developer Tools (**F12**) -> **Application** tab (Chrome) or **Storage**
   tab (Firefox)
3. In the left panel, expand **Cookies** -> `https://www.deezer.com`
4. Find the cookie named **`arl`** -- it's a long string (~192 characters)
5. Copy its value

> **Note:** The ARL cookie expires after approximately 3 months. If the script
> reports an authentication error, extract a fresh ARL from your browser.
> Do not log out of deezer.com in the browser, as this invalidates the ARL
> immediately.

### 3. Configuration file

Generate a config template:

```bash
./spotify2deezer --dump-config > ~/.config/spotify2deezer.conf
```

Then edit `~/.config/spotify2deezer.conf` and fill in your credentials:

```ini
[spotify]
client_id = your_spotify_client_id
client_secret = your_spotify_client_secret

[deezer]
arl = your_arl_cookie_here
```

## Usage

```bash
# From a Spotify playlist URL
./spotify2deezer https://open.spotify.com/playlist/MjUgnq3OBDbuSgxOLk0fu0

# With a custom name for the Deezer playlist
./spotify2deezer https://open.spotify.com/playlist/MjUgnq3OBDbuSgxOLk0fu0 "My Playlist"

# Dry run: check what's available on Deezer without creating the playlist
./spotify2deezer --dry-run https://open.spotify.com/playlist/MjUgnq3OBDbuSgxOLk0fu0
```

You can also pass a bare playlist ID or a Spotify URI instead of a full URL.

## How it works

1. Authenticates with Spotify using the Client Credentials flow
2. Fetches all tracks from the specified playlist (handles pagination)
3. For each track, searches Deezer by **ISRC** (exact cross-platform match via
   the public API), then falls back to **artist + title** search (strict first,
   then fuzzy)
4. Authenticates with Deezer using the ARL cookie (internal gateway API)
5. Creates a new private Deezer playlist and adds all matched tracks
6. Reports tracks that could not be found on Deezer
