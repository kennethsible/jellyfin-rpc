<!-- markdownlint-disable MD033 MD041 -->
<div align="center">
  <img alt="Jellyfin RPC Banner" src="https://raw.githubusercontent.com/kennethsible/jellyfin-rpc/refs/heads/main/images/docs/jellyfin_rpc_banner.svg" width="600">
</div>
<p align="center">
<img src="https://github.com/kennethsible/jellyfin-rpc/actions/workflows/pyinstaller.yaml/badge.svg" alt="PyInstaller Release" />
<img src="https://img.shields.io/github/downloads/kennethsible/jellyfin-rpc/total?label=GitHub%20Downloads&color=34cf58&labelColor=555" alt="GitHub Downloads" />
</p>

Jellyfin RPC updates your Discord status with what you're watching or listening to on your Jellyfin server. Make sure your desktop client for Discord is running and your [Activity Sharing](https://support.discord.com/hc/en-us/articles/7931156448919-Activity-Sharing-on-Discord-FAQ) settings are enabled.

<p align="center">
  <img src="images/docs/jellyfin_rpc_series.png" alt="Discord Episode Activity" width="300" />
  <img src="images/docs/jellyfin_rpc_music.png" alt="Discord Music Activity" width="300" />
</p>

## Installation

### Desktop GUI (Windows, macOS, Linux)

Download the executable for your platform from the [GitHub Releases](https://github.com/kennethsible/jellyfin-rpc/releases) page. A [Homebrew](https://brew.sh/) Cask is also available for macOS users. If [Gatekeeper](https://github.com/orgs/pyinstaller/discussions/8976) blocks the application on macOS, you might need to strip the quarantine attribute. Similarly, if SmartScreen blocks the application on Windows, select "More info" and then "Run anyway."

#### macOS (Homebrew)

```bash
brew install --cask kennethsible/tap/jellyfin-rpc
xattr -rd com.apple.quarantine "/Applications/Jellyfin RPC.app"
```

> [!NOTE]
> For Linux users, [AppImageLauncher](https://github.com/TheAssassin/AppImageLauncher) can automatically create a desktop shortcut and place Jellyfin RPC into your system's application launcher.

### Command-Line Interface (CLI)

Install the Python package via [pip](https://pip.pypa.io/en/stable/installation/) and then download [`jellyfin_rpc.ini`](https://github.com/kennethsible/jellyfin-rpc/blob/main/jellyfin_rpc.ini) to configure the CLI tool. Refer to the [CLI usage](#cli-usage-headless) section for more details.

```bash
pip install git+https://github.com/kennethsible/jellyfin-rpc.git
```

## Configuration

Jellyfin host can be either a public or local URL for your server. However, posters and album covers won't be retrievable from your Jellyfin server with a local URL (requires HTTPS and must be publicly accessible by Discord). In that case, Jellyfin RPC includes support for public metadata providers such as [TMDB](https://www.themoviedb.org/) and [MusicBrainz](https://musicbrainz.org/) (via the [Cover Art Archive](https://coverartarchive.org/)).

After entering your Jellyfin host, click **Connect** and use [Quick Connect](https://jellyfin.org/docs/general/server/quick-connect/) to authenticate with a user access token. To generate an API key instead, go to the server dashboard and select **API Keys** under **Advanced**.

<p align="center">
  <img src="images/docs/jellyfin_rpc_gui.png" alt="Jellyfin RPC GUI" />
</p>

If running in headless/CLI mode, configuration is loaded from an INI file. If you encounter any issues, set the log level to `DEBUG` (via the GUI or INI file) and include the log output when opening a [GitHub issue](https://github.com/kennethsible/jellyfin-rpc/issues).

> [!NOTE]
> TMDB can *optionally* be used to fetch posters for movies and TV shows. However, you must create a [TMDB account](https://www.themoviedb.org/signup/) and generate an [API key](https://developer.themoviedb.org/docs/getting-started). The Cover Art Archive can be used to fetch album covers without an API key.

| Key | Default | Description |
| :--- | :--- | :--- |
| `JELLYFIN_HOST` | — | Jellyfin server address (e.g., `https://jellyfin.example.com` or `http://localhost:8096`). |
| `JELLYFIN_API_KEY` | — | Jellyfin API key. Generated automatically when authenticating with Quick Connect. |
| `JELLYFIN_USERNAME` | — | Jellyfin username whose playback sessions are displayed in Discord. |
| `LIBRARY_FILTER_MODE` | `Denylist` | Filter behavior for selected libraries. Controls whether these libraries are allowed or blocked (`Allowlist` or `Denylist`). |
| `SELECTED_LIBRARIES` | — | Comma-separated list of Jellyfin library IDs to allow or block. Found as the `topParentId` parameter in the web client URL. |
| `TAG_FILTER_MODE` | `Denylist` | Filter behavior for selected tags. Controls whether these tags are allowed or blocked (`Allowlist` or `Denylist`). |
| `SELECTED_TAGS` | — | Comma-separated list of Jellyfin tags to allow or block. Matches tags on active media along with any parent items (such as seasons, series, or collections). |
| `TMDB_API_KEY` | — | TMDB API key. Required for posters if your Jellyfin server is hosted locally. |
| `TMDB_LANGUAGES` | — | Comma-separated list of languages or [two-letter codes](https://en.wikipedia.org/wiki/ISO_639-1) for TMDB posters. Uses TMDB's default image order when unset. |
| `ALWAYS_USE_TMDB` | `false` | Uses TMDB as the primary source for posters. Serves as a fallback for missing artwork in Jellyfin when disabled. |
| `SEASON_OVER_SERIES` | `false` | Prioritizes season posters over series posters for TV shows. |
| `TEXTLESS_POSTERS` | `false` | Prioritizes textless TMDB posters over language-specific posters. |
| `POSTER_PADDING` | `Off` | Pads posters to a 1:1 square using [wsrv.nl](https://wsrv.nl/) so that Discord displays the full image (`Off`, `Black`, or `Transparent`). |
| `SEARCH_MUSICBRAINZ` | `true` | Searches MusicBrainz by artist and album title when IDs are missing in Jellyfin. |
| `ALWAYS_USE_COVERART` | `false` | Uses the Cover Art Archive as the primary source for album covers. Serves as a fallback for missing artwork in Jellyfin when disabled. |
| `RELEASE_OVER_GROUP` | `false` | Prioritizes [release](https://musicbrainz.org/doc/Release) artwork over [release group](https://musicbrainz.org/doc/Release_Group) artwork for music. |
| `MEDIA_TYPES` | `Movies, Shows, Music, LiveTV` | Comma-separated list of enabled media types. Ordered from highest to lowest display priority (`Movies`, `Shows`, `Music`, `LiveTV`). |
| `SHOW_JELLYFIN_LOGO` | `true` | Shows a small Jellyfin logo in the bottom right of the poster or album cover. |
| `SHOW_SERVER_NAME` | `false` | Shows your Jellyfin server name as the activity name instead of "Jellyfin". |
| `SHOW_GENERIC_STATUS` | `false` | Shows a generic Discord status for Jellyfin instead of the playing media. |
| `MUSIC_STATUS_FIELD` | `Track` | Controls which metadata field is shown in your Discord status for music (`Track`, `Artist`, or `Album`). |
| `IMDB_EXTERNAL_LINKS` | `false` | Prioritizes IMDb for external links over other metadata providers. |
| `POLLING_RATE` | `5` | Interval in seconds to poll Jellyfin sessions, or the minimum delay between WebSocket events (if your Jellyfin server and reverse proxy support WebSockets). |
| `SEEK_THRESHOLD` | `10` | Playback jump in seconds required to resync Discord's elapsed timer when seeking. |
| `PAUSED_TIMEOUT` | `300` | Delay in seconds before clearing the activity when paused. Set to 0 to clear immediately. |
| `SESSION_TIMEOUT` | `2` | Delay in seconds before clearing the activity when the session stops. Smooths transitions between media items. |
| `STALE_GRACE_PERIOD` | `5` | Buffer in seconds to wait after media finishes before clearing a stale session. |
| `LOG_LEVEL` | `INFO` | Logging verbosity for the console (`DEBUG`, `VERBOSE`, `INFO`, `WARNING`, `ERROR`, `CRITICAL`). |
| `LOG_LEVEL_FILE` | `DEBUG` | Logging verbosity for the log file. Accepts the same levels as `LOG_LEVEL`. |
| `LOG_MAX_BYTES` | `5242880` | Maximum size in bytes of a log file before rotating to a new one. |
| `LOG_MAX_FILES` | `3` | Maximum number of log files to keep before deleting the oldest. |
| `DISCORD_CLIENT_ID` | — | Custom Discord application client ID. Uses the built-in application when unset. |

## CLI Usage (Headless)

```bash
usage: jellyfin-rpc [-h] [-i PATH] [-l PATH] [-o KEY=VALUE] [--version]

options:
  -h, --help            show this help message and exit
  -i, --ini-path PATH   path to ini file
  -l, --log-path PATH   path to log file
  -o, --override KEY=VALUE
                        override configuration option (e.g., -o LOG_LEVEL=DEBUG)
  --version             show program version and exit
```

If not specified, configuration and log files default to the following directories:

- Windows: `%AppData%\Jellyfin RPC`
- macOS: `~/Library/Application Support/Jellyfin RPC`
- Linux: `~/.config/jellyfin-rpc`

## Building from Source

> [!NOTE]
> For Linux builds, refer to the PyInstaller GitHub Actions workflow ([see here](https://github.com/kennethsible/jellyfin-rpc/blob/main/.github/workflows/pyinstaller.yaml)) and use the system Python installation, as `uv` does not currently include font support ([astral-sh/uv/issues/15668](https://github.com/astral-sh/uv/issues/15668)).

1. Install the [uv](https://docs.astral.sh/uv/getting-started/installation/) package manager.

    ```bash
    curl -LsSf https://astral.sh/uv/install.sh | sh
    ```

2. Clone the GitHub repository.

    ```bash
    git clone https://github.com/kennethsible/jellyfin-rpc.git
    cd jellyfin-rpc
    ```

3. Build the standalone executable.

    ```bash
    uv run --all-extras pyinstaller main.spec
    ```
