# Tabs

16 tabs on a left icon rail. Each tab has an `ObservableObject` model owned by the panel controller, so state and polling survive while the panel is hidden; polling starts/stops per visible tab. Summon any tab directly with `kajo://tab/<name>` — the names below in parentheses.

## Universal — work on any Mac

### 📅 Calendar (`calendar`)
World clocks for your configured cities with **live weather from Open-Meteo** (no API key needed), your home timezone highlighted, plus an **upcoming events** list via EventKit (needs Calendar permission). Cities and home timezone come from `calendar.json` — see [[Configuration]].

### ⏱️ Timer (`timer`)
Simple countdown timer, defaults to 25 min (pomodoro). The last-used duration persists across launches.

### 🎵 Now Playing (`music`)

Now playing and transport, from one of three sources picked by `musicSource` in `config.json` (Settings → Now Playing, relaunch to switch):

| | `"spotify"` (default) | `"spotifyd"` (v0.38+, Soloist since v0.48) | `"applemusic"` (v0.44+) |
|---|---|---|---|
| Player | Spotify.app | Spotify Soloist, Spotify's official headless Connect client | Music.app |
| Now playing from | AppleScript + Spotify's `PlaybackStateChanged` notification | `~/.config/kajo/spotifyd-state.json`, written by `tools/soloist-bridge.py` | Music's `com.apple.Music.playerInfo` notification + AppleScript |
| Controls via | AppleScript (Automation → Spotify) | Spotify Web API (PKCE app, *Connect Spotify*) | AppleScript (Automation → Music) |
| Extras | — | Up next, link field, playlists, search, device picker, system media controls | shuffle/repeat, volume, click-to-seek, playlists, library search |

Both show the cover, title, artist, elapsed / total time and a progress bar with play/pause/next/previous. Position is extrapolated locally between reports, so the bar and clock keep moving without polling. Click or drag the progress bar to seek (v0.48.0, all three sources): the bar and the elapsed time follow the pointer and the player seeks once on release (Web API for Soloist, AppleScript `set player position` for the Spotify app and Apple Music). The right island ear shows the same track while it plays and for 60 s after a pause.

#### Spotify.app source

Uses AppleScript (macOS no longer gives third parties system-wide MediaRemote, so it's per-player; Spotify doesn't expose "next track" metadata) and needs the Automation → Spotify permission. Since v0.27.1 the tab also follows Spotify's `com.spotify.client.PlaybackStateChanged` notification and pulls cover art from the iTunes Search API, so track and progress keep working when macOS denies AppleScript; if AppleEvents are refused while Spotify is running (the self-update case in [Troubleshooting](Troubleshooting#now-playing-is-empty)), the controls are replaced by a **Restart Spotify** button.

#### Apple Music source

`"musicSource": "applemusic"` (v0.44.0). Track, artist, album, duration and play state come from Music's `com.apple.Music.playerInfo` distributed notification (`Player State`, `Name`, `Artist`, `Album`, `Total Time` in ms; no position), so the tab and the right island ear follow Music without any permission. While the tab is open an AppleScript poll (1.5 s) reads the position, Music's own volume (0–100), `shuffle enabled` and `song repeat`; cover art is `raw data of artwork 1 of current track`, written to a temp file and read back, with the iTunes Search fallback when a track has none. Every script checks `application "Music" is running` first, so opening the tab never launches Music; the play button and *Open Music* may. Controls: shuffle · previous · play/pause · next · repeat (off → all → one), a volume slider, and a click on the progress bar seeks (`set player position`). The header has **Search** (library songs, `search library playlist 1 … only songs`, first 25; click plays the track) and **Playlists** (`user playlists whose special kind is none`, i.e. without the Library and folders, with a filter; click plays it). Music's own Up Next queue isn't scriptable, so since v0.44.1 the tab shows **NEXT IN PLAYLIST** instead: one script reads `current playlist`, finds the current track by `persistent ID` (`index of current track` first, a scan as fallback) and lists the next 25 tracks whose `enabled` is true, wrapping to the start when `song repeat` is all; it re-reads on track change, shuffle/repeat change and tab open. With `shuffle enabled` only a caption shows (the shuffled order isn't exposed); no playlist context (an error on `current playlist`) → no list. Thumbnails are `raw data of artwork 1` per track (~0.1 s each), fetched one at a time only for rows scrolled into view and cached by persistent ID. Click / *Play now* = `play (first track of current playlist whose persistent ID is …)` (keeps the playlist context); *Reveal in Music* = `reveal`; no *Play next*. No device picker (AirPlay routing is scriptable; not built). If Kajo is refused Automation → Music (`-1743`/`-1744`), the controls become *Allow Kajo to control Music…* with an **Open Automation settings** button; the notification-driven track info keeps working. SketchyBar: since v0.44.1 every source (Spotify app, Soloist, Apple Music) writes `~/.config/kajo/nowplaying.json` = `{"source", "playing", "title", "artist", "album", "ts"}` (tmp + rename, only when track or play state changes, 0.3 s coalesced; stopped = `playing: false` and empty strings) and runs `sketchybar --trigger kajo_nowplaying` when `/opt/homebrew/bin/sketchybar` exists; the music item reads that file.

#### Soloist source

`"musicSource": "spotifyd"`. Why: the desktop app is a Chromium shell whose renderer keeps using CPU while it only plays music. In this mode Spotify.app is never scripted or launched. Until v0.47 the player was spotifyd; Spotify's servers now reset librespot-based clients when they request a track key (librespot issue #1649), so spotifyd stopped after one song, and v0.48.0 moved to Spotify Soloist. The config value `"spotifyd"` and the state file name are kept for compatibility. Setup (details in the README's *Spotify without the desktop app*):

1. Soloist: `brew install --cask spotify-soloist`. It needs a developer API key from Spotify; store it in the login Keychain with `security add-generic-password -s soloist-api-key -a "$USER" -w` (prompts for the key; don't put it in a file).
2. Run Soloist as a user LaunchAgent through `config-examples/soloist-run.sh` (reads the key from the Keychain, runs `soloist -n <device name> -k <key> -w 127.0.0.1:0 -z 2000 -i 100`, reinstalls the cask once on exit code 10) with `config-examples/fi.example.soloist.plist`. The `-n` name = `spotifyDevice` in Kajo.
3. Run the bridge, `tools/soloist-bridge.py` from the repo (standard-library Python; `--selfcheck` tests the conversion), as a second LaunchAgent (`config-examples/fi.example.soloist-bridge.plist`). It follows `soloist ctl trace` and writes each playback state as `PLAYER_EVENT` (`start` / `pause` / `stop`), `TRACK_ID`, `TRACK_NAME`, `TRACK_COVER`, `TRACK_DURATION`, `POSITION_MS`, `ARTIST`, `ALBUM`, `VOLUME`, `SHUFFLE`, `REPEAT` plus `_playing` and `ts` (unix seconds) into `~/.config/kajo/spotifyd-state.json`, writing tmp + rename (the directory watcher only fires on the rename).
4. A Spotify developer app (Development mode) with redirect URI `http://127.0.0.1:8899/callback`; its client ID goes in `spotifyClientID` (PKCE, no secret).
5. `"musicSource": "spotifyd"`, relaunch, **Connect Spotify** in the tab. The token is stored in `spotify-token.json` (0600) and refreshed automatically.

How it reads the file: `start` = playing, `pause` = paused, `stop` = nothing playing; position comes from the last `POSITION_MS` + `ts`. In the tab, artist and album appear once connected: Kajo looks them up with `GET /tracks/{id}` (retried up to three times, and again on the next event for that track), then writes `ARTIST` + `ARTIST_TRACK_ID` into the state file and fires `sketchybar --trigger spotifyd_change` for a status-bar item (the bridge writes the same keys itself). Play/pause/next/previous and the volume slider go through the Web API; **shuffle** and **repeat** toggles (v0.43.6) flank them, green when on, repeat cycling off → context → track (`PUT /me/player/shuffle|repeat`, optimistic, reverted on error). Their state comes from `GET /me/player` on tab open and track change. A successful shuffle toggle re-reads Up next at 0.8 s and 2.5 s; the list shows whatever order Spotify returns. *Shuffle play* starts the context first and sets shuffle 0.6 s later (verified once 1.5 s after), so the mode isn't lost when the new context loads; play transfers playback to `spotifyDevice` (default "MacBook") when it isn't the active device. Web API errors (no active device, Premium required…) show as a caption under the controls; a second pause or play that Spotify answers with 403 *Restriction violated* (already paused or playing, e.g. one pause per earbud) is not shown (v0.48.0).

**System media controls** (v0.48.0) — in this mode Kajo registers as the macOS Now Playing app and forwards pause, play, play/pause, next and previous to the player. Taking headphones off pauses and putting them on resumes; the keyboard media keys and Control Center work. Pause and play are sent as explicit commands, not a toggle, so "headphones off" never starts playback. Not active for the Spotify app and Apple Music sources, which register themselves.

Everything below needs the token.

**Copy the playing track** — right-click the cover or the title for *Copy Spotify link* (`open.spotify.com/track/…`; Soloist and Spotify app sources, v0.44.3).

**Up next** — the queue under the controls (the whole list `GET /me/player/queue` returns, up to ~20): thumbnail, title over artist (episodes show the podcast), scrolling in the space left below the controls. Refreshed when the tab opens and about 2 s after each track change while it is open; no background polling. Click a row to skip ahead to it (one *next* per row, the Web API has no "play this queue item" call). Right-click:
- *Play next* — adds it to the user queue (`POST /me/player/queue`); it also stays at its old position, the API cannot reorder.
- *Play now* — same as a click. *Copy Spotify link*.
- *Remove from queue* (v0.43.0) — the Web API has no queue-delete endpoint, so Kajo keeps a **local skip list**: the row disappears and the track id is remembered (in memory, at most 50 ids, 3 hours each). Queue refreshes filter those ids out, and when the state file reports one of them as the new track (`change`, `load` or `start`) Kajo sends one `POST /me/player/next` and forgets the id, so playing it deliberately later works. The track may be audible for a split second, nothing changes on Spotify's side, and Spotify's own apps still list it. Clicking a row further down skips the right number of tracks, hidden ones included.

**Link field** — pinned to the bottom of the tab. Paste a Spotify link and press Enter: tracks and episodes play next (`POST /me/player/queue`), albums and playlists start now on the configured device (`PUT /me/player/play` with `context_uri`). Accepts `https://open.spotify.com/…` (with or without `/intl-xx/` and `?si=`), `spotify:<type>:<id>` URIs and `spotify.link` / `spotify.app.link` short links (redirects followed). A green *Queued* / *Playing album* or an orange error shows above the field for a few seconds.

**Title-row buttons** — at the right of the Music title, in this order: search (`magnifyingglass`), the device picker (`hifispeaker.2`) and playlists (`music.note.list`). Search and Playlists are slide-overs from the right with the same chrome (back chevron, title; `Esc` or the button again closes); only one is open at a time, and `Esc` closes the slide-over or popover before the panel.

**Playlists** — your playlists (`GET /me/playlists`, page by page up to 200, cached 5 minutes) with thumbnail, name, "N tracks · owner" and a name filter. Right-click a playlist for *Play*, *Shuffle play*, *Copy link*. Click one to open its **tracks** in the same slide-over (v0.43.0): the title becomes the playlist name, the back chevron or `Esc` returns to the list, and *Play* / *Shuffle* buttons on top play the whole playlist. Tracks load from `GET /playlists/{id}/items` (Spotify renamed `/tracks` to `/items` in February 2026; the old path is tried on a 404), up to 500; local files and empty entries are skipped. Click a track to play the playlist from there (`context_uri` + `offset.uri`); right-click for *Play from here*, *Play next*, *Copy link* and, on playlists you own (owner compared with `GET /me`), *Remove from playlist*: the row goes at once and `DELETE /playlists/{id}/items` runs with the snapshot id. Spotify removes every copy of that track, so all matching rows go. An **Undo** bar stays for 6 seconds and puts the track back at its old position (`POST /playlists/{id}/items` with `position`); if Spotify refuses, the rows return and the reason shows in orange. Liked Songs is not listed (not a playable context, see [Troubleshooting](Troubleshooting#soloist-source)).

**Search** — results as you type (350 ms after the last key, from two characters; Enter searches at once) via `GET /v1/search?type=track,album,artist,playlist&limit=10`; answers to an older query are dropped. Sections TRACKS, ARTISTS, ALBUMS, PLAYLISTS show 6 tracks and 4 of the rest, with *Show all*. Click a track to queue it next (green *Queued: <title>*, the panel stays open); right-click for *Play next*, *Play now*, *Copy link*. Click an album, playlist or artist to play it now and close the panel; right-click for *Play*, *Shuffle play* (not artists), *Copy link*.

**Device picker** — a *Play on* popover listing your Connect devices (`GET /me/player/devices`, read each time it opens): type icon, name, volume, a green checkmark on the active one; restricted devices are greyed. Click one to transfer playback and start playing there (`PUT /me/player` with `play: true`); the caption reads *Playing on <name>* and Up next refreshes. The button is green while a device other than `spotifyDevice` is active. A speaker that isn't listed has to be connected once from the phone; the *On your network* sign-in of LAN speakers (v0.41.0) was removed in v0.48.0, because it reused spotifyd's cached login.

Limits and fixes: [Troubleshooting → Soloist source](Troubleshooting#soloist-source).

### 🔊 Sound (`sound`)
Output device picker, volume slider, and Bluetooth audio device connect/disconnect (via `blueutil`). Handles devices that expose volume only on channels 1/2 (Bluetooth/DACs/aggregates) instead of a main element.

Connected Bluetooth audio devices also show **battery levels** under the device name — AirPods report Left / Right / Case, other headphones a single %. Levels come from `system_profiler SPBluetoothDataType -json` (built-in, no extra tooling), matched to devices by MAC address. Fetched once when the Sound tab opens (~1s, in the background), so the device list appears instantly and battery fills in a moment later.

### 🔋 Power (`power`)
Battery status at 1 s resolution: charge, health, cycle count, charging wattage, time estimates — read from IOKit power sources + SMC smart-battery keys. On battery the draining figure comes live from the SMC (`PPBR`); the smart-battery amperage only refreshes every 60 s.

### 📶 Network (`network`)
Current Wi-Fi details, a **Wi-Fi network scanner** (CoreWLAN; needs Location permission; scans throttled to 25 s, ⟳ forces a rescan) — it lists your **saved/known** networks, and falls back to **all** networks in range (with an "all in range" hint) when none of your saved ones are around — and an optional **service-priority toggle** to flip Wi-Fi first/last in the service order (needs the sudoers rule from [[Installation]]). The **Wi-Fi IP** (en0), **LAN IP** (first wired/Ethernet service with an address — only shown when a cable's in), and **Public IP** rows each have a copy button (📄 → ✓ on copy).

**Travel-router row** (v0.37.0, optional): set `berylSSID` in `config.json` to the router's own Wi-Fi name and a row appears directly under Wi-Fi. The antenna is **green** when you're on that SSID, **yellow** when it's in the last network scan, grey otherwise (no extra scanning). **Connect** runs `berylScript` (default `~/Oma/claude/travel/beryl-up.sh`: join the router, open its admin page for a new venue, open the captive portal, wait until online); the caption shows the script's latest `▸` progress line, then **online** or a red **failed** until the next refresh. The script is killed if Kajo quits.

**VPN switch** (v0.45.0) on the same row routes *this Mac* through the travel router's own VPN client (per-client VPN policy on GL.iNet firmware 4.x). It runs `beryl_vpn.py status|on|off` from the directory of `berylScript` — a tiny CLI that logs into the router's JSON-RPC and adds/removes the Mac's address in the WireGuard tunnel's client list, printing one JSON line (`vpn`, `peer`, `tunnel`). The switch is greyed out unless you're on the router's Wi-Fi; while on, the caption reads *connected · <peer>*; a failing script shows a red `vpn: …` caption until the next refresh. Toggling the policy never drops the Wi-Fi link.

**Exit menu** (v0.49.2): the globe next to the switch moves the tunnel's exit. *Nearest server* runs `beryl_vpn.py nearest`, *Finland* runs `beryl_vpn.py nearest fi`; the script is expected to switch the router's VPN servers, print the same JSON line and exit non-zero with one line on stderr when it fails. It takes 10–60 s (caption *vpn: working…*) and briefly drops the connection of every device behind the router.

The Priority section also shows **"Active now: <service>"** — the interface *actually* carrying the default route (via `route -n get default`, mapped to its hardware-port name). It's ✓ green when the live primary matches the Wi-Fi first/last preference, ⚠️ yellow when it doesn't (what you wished ≠ what you're getting — e.g. Wi-Fi-first set but a Thunderbolt Ethernet dock is really primary).

Pinned to the bottom of the tab is a **speed test** with a Built-in ⇄ Ookla engine toggle (choice persists):
- **Built-in** — macOS's own `networkQuality` (tests against Apple's CDN, no dependency). Runs in two phases so ↓ then ↑ land as each finishes; can't stream a live climbing number.
- **Ookla** — the official `speedtest` CLI (`brew install speedtest`); its `jsonl` stream is parsed line-by-line so ↓/↑ climb **live** during the test. The toggle only appears if the binary is installed.

After a run a 📄 copy button appears — it copies a labeled summary (down/up/ping, plus the engine name), e.g. `Apple speed test\ndown: 859 Mbps  up: 96 Mbps  ping: 22 ms`. The on-screen layout is unchanged; only the clipboard text is formatted. The **last result persists** and is shown again on reopen while you're on the same connection (SSID + active interface); it clears automatically once you switch networks.

### ⚙️ System (`system`)
Utility switches: **Keep Awake** (wraps `caffeinate -d -i -w <Kajo's pid>`) and **Empty Trash** (Finder via AppleScript). The `-w` makes `caffeinate` watch Kajo's own process and exit the moment Kajo does — quit, reinstall, crash, or SIGKILL — so a stray `caffeinate` can never orphan and silently block sleep across app restarts.

Keep Awake has both a **master toggle** (indefinite) and a row of **duration presets** — **15m / 30m / 1h / 2h / 4h** — that start a *timed* keep-awake with a live countdown ("1h 23m left") and auto-release when it expires. Tapping the active preset (or the toggle) turns it off. The preset still uses the `-w <pid>` guard, so it can't orphan.

Pinned to the bottom edge is a **Settings** button that opens the [[Configuration|config window]] (same as the menu-bar *Settings…* item / `kajo://config`).

### 😂 Memes (`memes`)
A searchable image library with thumbnails — click to copy the image to the pasteboard, ready to paste into any chat. Add images straight from the clipboard, tag them inline, fuzzy-search over tags + filenames; deleted memes go to a local trash folder first.

### 📋 Clipboard (`clipboard`)
Full clipboard history manager (replaces Maccy-style tools):

- **Text + image history**, newest-first, 100-item cap (configurable), persisted under `~/.config/kajo/clipboard/`
- **Spotlight-style keyboard nav** — search field keeps focus, ↑/↓ move the selection, Enter copies + closes
- **Secret lane** — copies marked `org.nspasteboard.ConcealedType` (e.g. 1Password) stay **in memory only**, masked, and auto-purge after ~20 s; they never touch disk. `TransientType` copies are skipped entirely.
- **URL cleaner** — strips tracking parameters (`utm_*`, `fbclid`, `gclid`, `srsltid`, YouTube/Spotify `si`, X/Twitter `s`/`t`, Booking.com session/affiliate + search-results junk, Threads `xmt`/`slof`, Goodreads `from_search`/`from_srp`/`qid`/`rank` search-referral junk, …) and collapses Amazon links to `…/dp/ASIN`. Available as a wand button on URL rows, a context-menu entry, and the headless `kajo://clip/clean` route with HUD feedback.
- **Command cleaner** (v0.49.0) — the same `kajo://clip/clean` route, when the clipboard is not a URL. For shell commands copied out of a terminal UI that indents and hard-wraps them. Press 1 removes the shared indentation, trailing spaces and a leading `$ ` / `❯ ` prompt and joins lines that were wrapped (`\` continuations stay). Press 2 puts everything on one line: statements are joined with `; ` (a plain space after `do`, `then`, `else`, `{`, `|`, `&&`), `\` continuations are folded. Press 3 goes back to the multi-line form; the presses loop. Limits: the one-line step breaks a block with a `# comment` line or a heredoc in it, and the way back works only for the last command joined (kept in memory).
- **→ vim** — send a text item into a running Neovim (via `nvr`) as a new tab
- **📱 → Thor** — push a text item into a paired Android device's clipboard via [KDE Connect](https://kdeconnect.kde.org/) (`kdeconnect-cli --send-clipboard`). Secrets are excluded. Zero config if KDE Connect is installed and one device is paired; see [[Configuration]] to pin a device. (Named after the author's AYN Thor handheld.)
- **Headless routes** for hotkeys — see [[URL Scheme and Automation]]

The monitor polls `NSPasteboard.changeCount` every 0.5 s for the whole app lifetime (macOS has no clipboard-change event), so it records copies all day even with the panel closed.

### 💱 Currency (`currency`)
A small multi-currency converter — **EUR / GBP / THB / MYR** by default. Type a number in any field and the others convert live.

Amounts can be typed or pasted in any common notation (v0.49.3): `3.632.727,00`, `3,632,727.00`, `3 632 727,00`, `250.000`, `1,5`.

- **Rates** come from [ExchangeRate-API](https://www.exchangerate-api.com)'s free open endpoint (`open.er-api.com`, **no API key**, updated daily, ~160 currencies incl. VND which the ECB set lacks), EUR-based, fetched once per open and cached 6 h. A ↻ button forces a refresh; a footer line shows the rate date so you can see staleness.
- **Conversion is local** — one source-of-truth amount in EUR; editing a field back-solves it, the others re-render. The network is only touched to (re)load the rate table.
- **Add/remove currencies** in the [[Configuration|Settings window]] (Currency tab — a `code` + `flag` per row) or by editing `currency.json` directly; the list drives the API request, rate table, rows, and Tab/Shift-Tab order. **EUR is the base and always shown first** regardless of order. Codes must be ISO codes ExchangeRate-API serves (no crypto); a missing one shows *No rate for …* in the footer. With no config file it falls back to the EUR/GBP/THB/MYR defaults baked into `Sources/Currency.swift`.

### ⏲️ Hours (`hours`)
A no-frills **work-hour tracker** — a stopwatch with a text label that saves each session as a logged entry (replaces Toggl for the author's Severa timesheet workflow). Data lives in `~/.config/kajo/hours.json`. Opening the tab with **no timer running** puts the caret straight into the task field, so you can just start typing (v0.28.1); a running timer never has its focus stolen.

- **Track** — type what you're working on, hit ▶ (or Enter); a live `HH:MM:SS` counter runs in the card. ⏹ stops and logs it. Accidental sub-1-second taps are discarded. The ticker only runs while something's active, and survives panel hide.
- **Log** — completed entries grouped by day (newest first), with a per-day subtotal and a month total. Within a day, **repeated sessions of the same task collapse into one row** showing the summed total and an `N sessions` subtitle; tap the `▸` chevron to expand the individual sessions. A task done only once shows as a plain row. Click any entry (or an expanded session) to **edit** it inline — task text plus `.field` date pickers for start/end — or **delete** it. The **running** entry is editable too: tap its card at the top to change the task text or start time (the End field shows "running…"). In the editor, **Enter** saves from any field and **Tab / Shift-Tab** walk the fields (including each date picker's day/month/year/hour/min sub-components). **＋** adds a manual entry (a 1-hour block; on past months it anchors to noon of the last day) — **Cancel** in its editor removes it again. `hours.json` is written atomically with `0600` perms; if it ever becomes unreadable it's set aside as `hours.json.corrupt-<ts>` (with a red notice in the tab) instead of being overwritten.
- **Resume** (⟳ on a row or nest) stops whatever's running and starts a fresh entry with the same task text **and the same project·phase** (or none, if the source had none).
- **Per-entry copy** (📄 → ✓) copies just that entry's task text — handy when pasting descriptions one-by-one.
- **Month nav** — ‹ / › walk months; the log and totals scope to the shown month.
- **Severa project·phase** — with a `severa.json` config (see [[Configuration]]), entries can be tagged with a Severa **project → phase** from a nested menu. The list is *your* projects only, derived from your own recent Severa work-hours (the API's `?userGuids=` filter is ignored, but the path sub-resource `GET /users/{guid}/workhours` is user-scoped, so the picker seeds project→phase→workType from what you've actually logged). Since v0.47.0 an **Other projects** submenu below them lists every open project you are a *member* of but haven't logged to yet (`?projectMemberUserGuids=` on `/projects` is honored); completed/locked phases are dropped and the work type falls back to the phase's default, then the project's, then your most-used one. The picker sits on the **nest header** — a project is assigned **per task/day nest**, so all of a task's sessions share it and only their times differ (editing a single session inside a nest touches only its time). On the start card the selection is **sticky** (carries to the next start). The label is blue when assigned, **green once synced**.
- **Smart auto-fill** — when you *start* a timer, the project is guessed from the task text: a distinctive word of a project name (the customer token — generic words like "consultancy"/"development" and dates are stripped) is matched against what you typed, and that project·phase is selected automatically (a phase word like "bug" or "dev" narrows a multi-phase project). It only runs **at creation** and only if you haven't hand-picked a project for that start — pick one yourself and it's respected; change a created entry's project and it sticks (never re-guessed).
- **Upload to Severa** (⬆ on each **day header**) — uploads **one day at a time**. The day is aggregated into `day × phase × workType` buckets, each **rounded up** to the configured step (`roundUpMinutes`, default 30 min), and POSTed to Severa (`POST /workhours`). A confirm dialog shows *"N new, M updated"* and the rounded total. Entries with no project (or a phase with no work type) are skipped (the dialog says how many); the **running timer is never uploaded**. Synced entries/nests get a green cloud-check. Days are bucketed in the timesheet's timezone (`severa.json` `timeZone`, default Europe/Helsinki), so travelling doesn't re-key uploaded days.
  - **Re-upload updates, doesn't duplicate** — each bucket's Severa workhour guid is remembered (`~/.config/kajo/hours-uploads.json`), so changing a day's hours and re-uploading **PATCHes the existing row** (`PATCH /workhours/{guid}`) rather than adding a second one. Unchanged buckets are skipped, so a fully-synced day hides its ⬆ button. Failures show the HTTP status + body under the month bar. (Severa refuses edits to **closed** days or **invoiced** hours — those report as failed.)
  - **Kajo never deletes or edits rows it didn't create.** If an uploaded bucket disappears from the log (you re-assigned the nest to another phase, moved it to another day, or deleted it), the day header shows a **⚠**: hover for which row(s) still carry the old hours, fix them in Severa yourself, then pick **Forget** from the ⚠ menu to clear the marker.
- **Copy month for Severa** (📄 in the month bar) puts a chronological plain-text list on the clipboard — **one line per task per day**, `d.M.  task — N.NN h` (same-day repeats summed), plus a total — ready to paste (the manual fallback when you'd rather not use the direct upload).
- **Open in a window** (🗔) pops the month's log into a **floating always-on-top** `NSWindow` (closes the drop-down panel) so you can park it beside the browser while filling the timesheet; it shows the same **one-line-per-task-per-day** breakdown with a copy button on the **left** for less mouse travel. Since v0.46.0 the window has its own **project filter** (All projects / No project / each project A–Z — Severa projects are per customer, so this is the "everything I did for X" view), a **Month | All** scope toggle (All disables the month arrows and reads *All time*) and a **sort** menu: Newest (default, day groups), Oldest, Longest (flat, biggest task first, date on each row) and Task A–Z (flat). The total and the copy button follow what's shown; the panel tab, island ear and Severa upload stay month-based and unfiltered.
- **TL;DR** (v0.50.0, in the window) — sorts what the window shows into themes with the local model (`summaryModel` in `ai.json`) and adds a table plus a one-line summary to the end of Scratch. The model only groups the tasks and writes the texts; Kajo adds up the hours, so the rows sum to the total. Task texts go to the oMLX server from `ai.json` (the Mac itself by default).

Launch it with a hotkey via the Raycast script (`raycast-scripts/kajo-hours.sh`, `open kajo://tab/hours`) — see [[URL Scheme and Automation]].

**SketchyBar indicator** (author's setup, not shipped in the repo) — a 3-part bracketed section reading `~/.config/kajo/hours.json`: **`[ 🕐 daily-total | scrolling task | task-timer ]`** (times in `H:MM`). The **daily total** (all of today's entries, the running one counting up) always shows; the middle **task** and right **timer** appear only while a timer runs (running entry = the one object with no `end` key). Clicking any part opens the tab. Plugin polls every 10 s.

## Optional — need your own backend

Each shows a "No config" hint until its JSON file exists; see [[Configuration]].

### 📡 UniFi (`unifi`)
UniFi controller health: WAN status, ISP up/down, device/client counts. Polls `stat/health` every 5 s with a local controller account. Accepts the controller's self-signed HTTPS **for the configured host only**, and re-sends the login only on a 401 (not on timeouts/5xx). The **WAN IP** (the UCG's public IP) row has a copy button (📄 → ✓).

### 🏠 Home (`home`)
Home Assistant quick controls for a hand-picked entity list — toggle lights and switches, lock/unlock locks, view climate/sensor states. Long-lived access token + REST API, 5 s poll.

**Certificate warning.** The tab reads the not-after date of the server's TLS certificate on every connection (observation only — trust evaluation is untouched). Inside 14 days of expiry a yellow row appears above the controls, `HA certificate expires in N days (d MMM)`; once past, it turns red and the tab shows it next to the "unreachable" hint, since an expired certificate is exactly what makes the tab go dark. Added after a Let's Encrypt renewal silently stalled for a month.

### 🍓 Pi (`pi`)
Health dashboard for a home server: expects a small JSON health endpoint (CPU, temperature, disk, per-service status) on your LAN. Optionally falls back to a **remote snapshot URL** (e.g. behind a CDN with a token header) when you're away — LAN is tried first with a short timeout.

**Power draw.** If the endpoint returns `host.power_w`, the tab renders it as a bolt pill. It is shown as `~4.6 W` — the tilde is deliberate, because on a Raspberry Pi 4 there is no power sensor to read. The PMIC ADC that `vcgencmd pmic_read_adc` queries is Pi 5 only, so the reference health container interpolates watts from CPU load between `POWER_IDLE_W` and `POWER_MAX_W` (defaulting to 2.7 W and 6.5 W). Both are environment variables, so if you put a metering plug on the machine you can calibrate them against it. The model only holds while nothing is drawing from USB. Omit the field and the pill simply doesn't appear.

**Per-service status.** Containers show `healthy` only when a `HEALTHCHECK` is defined for them; otherwise the tab falls back to the plain run state. That distinction matters — `running` means the process exists, while `healthy` means it answered a probe, so a wedged service can sit at `running` indefinitely. Some images can't be probed at all: a distroless image has no shell for Docker to exec, and a scheduled job with no server has nothing to answer.

### 🔒 VPN (`vpn`)
Shows active VPN connections — **Twingate, NordVPN** — via `utun` interfaces + running processes, plus two **controllable** rows with a real on/off switch:

- **Tailscale** — on = `tailscale set --accept-dns=false`, then `tailscale up`; off = `down`. Kajo uses the Tailscale **app** CLI (`/Applications/Tailscale.app/Contents/MacOS/Tailscale`) when present, else the Homebrew one. Tailscale and OpenVPN are exclusive (v0.50): turning one on turns the other off first, since a full tunnel swallows the other's control traffic. Since v0.50.5 the DNS setting is applied with `set`: `up --accept-dns=false` is refused by Tailscale as soon as another non-default setting exists (accept-routes, for example), and the switch did nothing.
- **OpenVPN · <profile>** — via the [`vpn` CLI](https://github.com/Mangust1/vpn-cli): openvpn (Homebrew 2.7) runs as a root LaunchDaemon in `--management-hold`, and the CLI talks to its unix management socket, so Kajo never needs sudo. Flipping the switch on = `vpn connect <profile>`: for SAML/WEB_AUTH profiles (OpenVPN Access Server SSO) the login page opens in your browser and the row shows a spinner until the server reports CONNECTED. Off = `vpn down` (SIGTERM; launchd restarts the daemon back into hold). One-time setup per profile: drop the `.ovpn` into `~/.config/vpn/`, run `vpn install <profile>` (asks for sudo once), pick it in `vpn.json`.

Tailscale is detected via its CLI so its 100.64/10 address doesn't confuse the Twingate heuristic.

### 🤖 AI (`ai`)
Status/usage panel for a **local LLM server** (an oMLX server on `127.0.0.1:8000` by default) — loaded models and usage at a glance.

## Caching

UniFi, Network, and Pi persist their last data to `UserDefaults` and render it **instantly** on open, then refresh in the background. "updating…" shows only on the very first load; a failed refresh keeps the cached view instead of flashing an offline state.
