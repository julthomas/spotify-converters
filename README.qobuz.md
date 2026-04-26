# spotify2qobuz

Copy a Spotify playlist to Qobuz.

Fetches tracks from a Spotify playlist, searches for each one on Qobuz
(by ISRC first, then by artist + title as fallback), creates a new Qobuz
playlist, and adds all matched tracks. Tracks not found on Qobuz are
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

### 2. Qobuz credentials

You need an **app_id** and a way to authenticate (either a token or your login credentials).

#### Option A: Extract from the web player (recommended)

1. Open <https://play.qobuz.com> in your browser and log in
2. Open Developer Tools (F12) -> **Network** tab -> filter requests on `qobuz.com/api`
3. Click on any API request and inspect the headers:
   - **`app_id`**: found in query parameters or the `X-App-Id` request header (a numeric string like `123456789`)
   - **`user_auth_token`**: found in the `X-User-Auth-Token` request header (a hex string)

#### Option B: Use email + password

Instead of extracting the token manually, you can put your Qobuz **email** and
**password** in the config file. The script will call the Qobuz login API to
obtain a token automatically.

### 3. Configuration file

Generate a config template:

```bash
./spotify2qobuz --dump-config > ~/.config/spotify2qobuz.conf
```

Then edit `~/.config/spotify2qobuz.conf` and fill in your credentials:

```ini
[spotify]
client_id = your_spotify_client_id
client_secret = your_spotify_client_secret

[qobuz]
app_id = your_qobuz_app_id

# Option A: token from browser dev tools
user_auth_token = your_token_here

# Option B: login credentials (used if user_auth_token is empty)
#email = your@email.com
#password = your_password
```

## Usage

```bash
# From a Spotify playlist URL
./spotify2qobuz https://open.spotify.com/playlist/MjUgnq3OBDbuSgxOLk0fu0

# With a custom name for the Qobuz playlist
./spotify2qobuz https://open.spotify.com/playlist/MjUgnq3OBDbuSgxOLk0fu0 "My Playlist"

# Dry run: check what's available on Qobuz without creating the playlist
./spotify2qobuz --dry-run https://open.spotify.com/playlist/MjUgnq3OBDbuSgxOLk0fu0
```

You can also pass a bare playlist ID or a Spotify URI instead of a full URL.

## How it works

1. Authenticates with Spotify using the Client Credentials flow
2. Fetches all tracks from the specified playlist (handles pagination)
3. Authenticates with Qobuz
4. For each track, searches Qobuz by **ISRC** (exact cross-platform match), then falls back to **artist + title** search
5. Creates a new Qobuz playlist and adds all matched tracks
6. Reports tracks that could not be found on Qobuz
