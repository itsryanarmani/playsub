# Playsub

Synced lyrics overlay for Spotify on macOS, with karaoke highlighting and ad muting.

## Install

Requires macOS with **Python 3.14 + tkinter**:

```bash
brew install python-tk@3.14
git clone https://github.com/pooriaarab/playsub.git
cd playsub
./run.sh
```

`run.sh` creates a `.venv`, installs `requirements.txt` and starts Playsub. You can also double-click **`Start Playsub.command`**.

### Auto-start with Spotify

```bash
chmod +x scripts/install-autostart.sh
./scripts/install-autostart.sh
```

This installs a background watcher (a launchd agent). When Spotify opens, Playsub starts. When Spotify quits, Playsub stops.

### macOS permissions

Allow **Automation** access so Playsub can read Spotify and control its volume:

**System Settings → Privacy & Security → Automation**

## Why

Lyrics apps are heavy and Spotify's own lyrics view takes over a window. Playsub is a small always-on-top bar that shows the current line (and the next one) over whatever you are doing, and it silences ads while you are at it.

- Synced lyric subtitles from the free [LRCLIB](https://lrclib.net/) API
- Karaoke mode that highlights each word as it is sung
- Always-on-top floating bar with an optional progress indicator
- Menu bar icon (toggle, settings, quit)
- **Ad muter**: drops Spotify's in-app volume (and optionally system volume) to 0 during ads, restores it after
- **Auto-start**: optional watcher launches Playsub when Spotify opens
- Player-agnostic architecture (`playsub/players/`); Spotify is the only player today

## Usage

| Action | Result |
|--------|--------|
| **Esc** | Quit |
| **Drag** | Move the overlay |
| **⌘,** | Open settings (while Playsub is focused) |
| Menu bar icon | Toggle the overlay, open settings, quit |

### Customize look and feel

Open settings with **⌘,**, or edit `~/.config/playsub/config.json` directly. On first run Playsub copies `config.example.json` there.

| Preset | Vibe |
|--------|------|
| `minimal` | Soft white lyrics, no badge, no green/yellow (default) |
| `cinema` | Just lyrics, very clean |
| `classic` | Old colorful Spotify-style look |
| `custom` | Your own colors and sizes |

Top-level options: `mute_ads`, `ad_mute_mode` (`spotify`, `system` or `both`), `auto_start_with_spotify`, `show_next_line`, `karaoke_mode`, `karaoke_offset_ms`, `menu_bar_icon`, `window_opacity`, and a `theme` object. Example:

```json
{
  "window_opacity": 0.78,
  "show_next_line": true,
  "theme": {
    "preset": "minimal",
    "font_family": "Helvetica Neue",
    "lyric_size": 22,
    "lyric_color": "#f2f2f2",
    "background": "#000000",
    "show_badge": false,
    "show_progress": false,
    "show_status": true
  }
}
```

See `config.example.json` for every option.

## How it works

```
playsub/
  playsub/
    app.py          # main loop
    overlay.py      # subtitle UI (tkinter)
    menubar.py      # menu bar icon (AppKit)
    settings.py     # settings window
    config.py       # config and theme presets
    players/        # spotify today, more later
    lyrics/         # LRCLIB client + sync helpers
    audio/          # ad muter
  scripts/          # watcher + autostart installer
  launchd/          # launchd agent template
  main.py
  run.sh
```

Playsub polls Spotify through AppleScript for the current track and position, fetches synced lyrics from LRCLIB, and shows the line for the current timestamp in a tkinter overlay. When Spotify reports an ad, the muter lowers the volume until the ad ends.

### Ideas

- Apple Music / Music.app player adapter
- Translation under each line
- Mini player with album art
- Last.fm / Discord "now playing" status
- Lyrics search hotkey when a song has no match
- Windows / Linux support

## Contributing

Issues and pull requests are welcome. Contribution guidelines, code of conduct, security and support policies are inherited from [pooriaarab/.github](https://github.com/pooriaarab/.github).

## License

[MIT](LICENSE). LRCLIB lyrics are community-sourced, not officially licensed.
