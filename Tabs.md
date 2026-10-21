# Tabs

16 tabs on a left icon rail. Each tab has an `ObservableObject` model owned by the panel controller, so state and polling survive while the panel is hidden; polling starts/stops per visible tab. Summon any tab directly with `kajo://tab/<name>` — the names below in parentheses.

## Universal — work on any Mac

### 📅 Calendar (`calendar`)
World clocks for your configured cities with **live weather from Open-Meteo** (no API key needed), your home timezone highlighted, plus an **upcoming events** list via EventKit (needs Calendar permission). Cities and home timezone come from `calendar.json` — see [[Configuration]].

### ⏱️ Timer (`timer`)
Simple countdown timer, defaults to 25 min (pomodoro). The last-used duration persists across launches.

### 🎵 Now Playing (`music`)

> Since v0.27.1 the tab also follows Spotify's `com.spotify.client.PlaybackStateChanged` notification and pulls cover art from the iTunes Search API, so it keeps working when macOS denies AppleScript to Spotify (controls still need the Automation grant).
Spotify transport: current track, elapsed / total time, progress bar, play/pause, next/previous. Uses AppleScript automation (macOS locked down MediaRemote, so it's per-player; Spotify doesn't expose "next track" metadata). Needs the Automation → Spotify permission.

Position is extrapolated locally between reports, so the bar and clock keep moving even when the only source is Spotify's notification. If AppleEvents are refused while Spotify is running (the self-update case in [Troubleshooting](Troubleshooting#now-playing-is-empty)), the controls are replaced by a **Restart Spotify** button.

**spotifyd source** (v0.38.0, `"musicSource": "spotifyd"` in `config.json`): for a headless [spotifyd](https://github.com/Spotifyd/spotifyd) Connect player instead of Spotify.app. Point spotifyd's `onevent` hook at a script that merges the event env (`PLAYER_EVENT`, `TRACK_ID`, `TRACK_NAME`, `TRACK_COVER`, `TRACK_DURATION`, `POSITION_MS`, `VOLUME`…) plus `"ts"` (unix seconds) into `~/.config/kajo/spotifyd-state.json`, writing tmp + `mv`. Kajo watches the file: `start` = playing, `pause` = paused, `stop` / `sessiondisconnected` = nothing playing; position is extrapolated from the last `POSITION_MS` + `ts`. Spotify.app is never scripted or launched in this mode. Controls (play/pause/next/previous + a volume slider) use the Spotify Web API: create an app in the Spotify developer dashboard with redirect URI `http://127.0.0.1:8899/callback`, set `spotifyClientID` (no secret, PKCE), press **Connect Spotify** in the tab and log in in the browser. Tokens are stored in `spotify-token.json` (0600) and refreshed automatically. Play transfers playback to the device named `spotifyDevice` (default "MacBook") when it isn't active. The hook exports no artist/album, so those appear only once connected. Web API errors (e.g. no active device, Premium required) show as a caption under the controls.

**Up next** (v0.38.1, spotifyd source, needs the token): the upcoming queue under the controls (the whole list `GET /me/player/queue` returns, up to ~20, since v0.38.4), thumbnail + title over artist (episodes show the podcast), scrolling in the space left below the controls. Refreshed when the tab opens and about 2 s after each track change while it is open; no background polling. Clicking a row skips ahead to it by sending *next* once per row, since the Web API has no "play this queue item" call. Right-click a row (v0.38.4) for *Play next* (adds it to the user queue so it plays after the current track; it also stays at its old position, the API cannot reorder), *Play now* (same as a click) and *Copy Spotify link*.

**Link field** (v0.38.5, spotifyd source, needs the token): pinned to the bottom of the tab, under the scrolling Up next list. Paste a Spotify link and press Enter: tracks and episodes are added to the queue to play next (`POST /me/player/queue`), albums and playlists start playing now on the configured device (`PUT /me/player/play` with `context_uri`). Accepts `https://open.spotify.com/…` (with or without `/intl-xx/` and `?si=`), `spotify:<type>:<id>` URIs, and `spotify.link` / `spotify.app.link` short links (redirects followed). A green *Queued* / *Playing album* or an orange error shows above the field for a few seconds.

**Playlists** (v0.39.0, spotifyd source, needs the token): the `music.note.list` button at the right of the Music title row slides a panel in from the right over the tab. It lists your playlists (`GET /me/playlists`, followed page by page up to 200; cached for 5 minutes, refreshed when the panel opens after that) with thumbnail, name and "N tracks · owner", plus a filter field that matches names case-insensitively. Click a playlist to play it on the configured device (`PUT /me/player/play` with `context_uri`) and close the panel; right-click for *Play*, *Shuffle play* (shuffle on, then play) and *Copy link*. Close with the back chevron, the title-row button or `Esc` (Esc closes only the slide-over while it is open). Reading playlists needs the `playlist-read-private` and `playlist-read-collaborative` scopes, added in v0.39.0: a token granted before that shows a **Reconnect Spotify** button in the panel, which runs the normal Connect login again. Liked Songs is not listed: Spotify documents only albums, artists and playlists as playable contexts.

**Search** (v0.42.0, spotifyd source, needs the token): the `magnifyingglass` button at the left of the Music title row, before the device button, slides a *Search* panel in from the right with the same chrome as Playlists (back chevron, title, `Esc` or the button again closes it). Only one slide-over is open at a time: opening Search closes Playlists and the other way round. The search field has focus on open; results load as you type (350 ms after the last key, from two characters; Enter searches immediately) via `GET /v1/search?type=track,album,artist,playlist&limit=10` — 10 per type is Spotify's cap for development-mode apps since February 2026. Answers to an older query are dropped. Results come in sections, TRACKS, ARTISTS, ALBUMS, PLAYLISTS: up to 6 tracks and 4 of each other type, with a *Show all* toggle. Rows use the Up next look: thumbnail (round for artists), title and a caption (tracks: artist · album; albums: artist · year; artists: *Artist*; playlists: owner). Click a track to add it to the queue to play next (`POST /me/player/queue`, a green *Queued: <title>* line, the panel stays open); right-click for *Play next*, *Play now* (`PUT /me/player/play` with `uris` on the configured device) and *Copy link*. Click an album, playlist or artist to play it now as a context (`context_uri`, artists included) and close the panel; right-click for *Play*, *Shuffle play* (not for artists) and *Copy link*. No hits shows a muted *No results* line; errors show in orange at the bottom of the panel.

**Device picker** (v0.40.0, spotifyd source, needs the token): the `hifispeaker.2` button left of the playlists button opens a *Play on* popover under it. It lists the Spotify Connect devices from `GET /me/player/devices`, read each time it opens (and once when the tab opens, for the tint): an icon by type (computer, phone, speaker, TV), the name, the volume percentage when Spotify reports one, and a green checkmark on the active device. Restricted devices are greyed out and can't be picked. Clicking a device transfers playback to it and starts playing (`PUT /me/player` with `device_ids` and `play: true`), closes the popover, shows *Playing on <name>* in the controls' caption line and re-reads Up next a second later. `Esc` closes the popover first. The button is green while a device other than `spotifyDevice` is the active one. The play button still resumes on `spotifyDevice` when nothing else is chosen.

**On your network** (v0.41.0): while the popover is open Kajo browses Bonjour for `_spotify-connect._tcp`, resolves each speaker, reads its zeroconf `getInfo` (`http://host:port<CPath>?action=getInfo`, 3 s timeout) and lists the ones Spotify doesn't show yet in a second section (our own `spotifyDevice` and names already in the Web API list are skipped). With nothing found, the old hint line stays. Clicking a speaker signs it in with spotifyd's cached reusable login, `~/Library/Caches/spotifyd/oauth/credentials.json` (read at that moment only, never logged): the zeroconf `addUser` POST with a Diffie-Hellman `clientKey` and an encrypted credentials `blob`, the same handshake the phone app and Spotifast do. The row spins while it runs and shows the speaker's refusal in orange if it says no. On success the popover closes, the caption reads *Connecting <name>…*, Kajo re-reads `GET /me/player/devices` once a second for up to 10 s and transfers playback there as soon as the speaker is listed (*Playing on <name>*). Without the spotifyd login file the rows read *needs spotifyd login* and can't be clicked. The first browse may trigger macOS's Local Network prompt.

### 🔊 Sound (`sound`)
Output device picker, volume slider, and Bluetooth audio device connect/disconnect (via `blueutil`). Handles devices that expose volume only on channels 1/2 (Bluetooth/DACs/aggregates) instead of a main element.

Connected Bluetooth audio devices also show **battery levels** under the device name — AirPods report Left / Right / Case, other headphones a single %. Levels come from `system_profiler SPBluetoothDataType -json` (built-in, no extra tooling), matched to devices by MAC address. Fetched once when the Sound tab opens (~1s, in the background), so the device list appears instantly and battery fills in a moment later.

### 🔋 Power (`power`)
Battery status at 1 s resolution: charge, health, cycle count, charging wattage, time estimates — read from IOKit power sources + SMC smart-battery keys. On battery the draining figure comes live from the SMC (`PPBR`); the smart-battery amperage only refreshes every 60 s.

### 📶 Network (`network`)
Current Wi-Fi details, a **Wi-Fi network scanner** (CoreWLAN; needs Location permission; scans throttled to 25 s, ⟳ forces a rescan) — it lists your **saved/known** networks, and falls back to **all** networks in range (with an "all in range" hint) when none of your saved ones are around — and an optional **service-priority toggle** to flip Wi-Fi first/last in the service order (needs the sudoers rule from [[Installation]]). The **Wi-Fi IP** (en0), **LAN IP** (first wired/Ethernet service with an address — only shown when a cable's in), and **Public IP** rows each have a copy button (📄 → ✓ on copy).

**Travel-router row** (v0.37.0, optional): set `berylSSID` in `config.json` to the router's own Wi-Fi name and a row appears directly under Wi-Fi. The antenna is **green** when you're on that SSID, **yellow** when it's in the last network scan, grey otherwise (no extra scanning). **Connect** runs `berylScript` (default `~/Oma/claude/travel/beryl-up.sh`: join the router, open its admin page for a new venue, open the captive portal, wait until online); the caption shows the script's latest `▸` progress line, then **online** or a red **failed** until the next refresh. The script is killed if Kajo quits.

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
- **→ vim** — send a text item into a running Neovim (via `nvr`) as a new tab
- **📱 → Thor** — push a text item into a paired Android device's clipboard via [KDE Connect](https://kdeconnect.kde.org/) (`kdeconnect-cli --send-clipboard`). Secrets are excluded. Zero config if KDE Connect is installed and one device is paired; see [[Configuration]] to pin a device. (Named after the author's AYN Thor handheld.)
- **Headless routes** for hotkeys — see [[URL Scheme and Automation]]

The monitor polls `NSPasteboard.changeCount` every 0.5 s for the whole app lifetime (macOS has no clipboard-change event), so it records copies all day even with the panel closed.

### 💱 Currency (`currency`)
A small multi-currency converter — **EUR / GBP / THB / MYR** by default. Type a number in any field and the others convert live.

- **Rates** come from [Frankfurter](https://api.frankfurter.app) (ECB reference rates, **no API key**), EUR-based, fetched once per open and cached 6 h. A ↻ button forces a refresh; a footer line shows the rate date so you can see staleness.
- **Conversion is local** — one source-of-truth amount in EUR; editing a field back-solves it, the others re-render. The network is only touched to (re)load the rate table.
- **Add/remove currencies** in the [[Configuration|Settings window]] (Currency tab — a `code` + `flag` per row) or by editing `currency.json` directly; the list drives the API request, rate table, rows, and Tab/Shift-Tab order. **EUR is the base and always shown first** regardless of order. Codes must be ones Frankfurter serves (~30 ECB majors + THB, MYR, SGD, …; no crypto). With no config file it falls back to the EUR/GBP/THB/MYR defaults baked into `Sources/Currency.swift`.

### ⏲️ Hours (`hours`)
A no-frills **work-hour tracker** — a stopwatch with a text label that saves each session as a logged entry (replaces Toggl for the author's Severa timesheet workflow). Data lives in `~/.config/kajo/hours.json`. Opening the tab with **no timer running** puts the caret straight into the task field, so you can just start typing (v0.28.1); a running timer never has its focus stolen.

- **Track** — type what you're working on, hit ▶ (or Enter); a live `HH:MM:SS` counter runs in the card. ⏹ stops and logs it. Accidental sub-1-second taps are discarded. The ticker only runs while something's active, and survives panel hide.
- **Log** — completed entries grouped by day (newest first), with a per-day subtotal and a month total. Within a day, **repeated sessions of the same task collapse into one row** showing the summed total and an `N sessions` subtitle; tap the `▸` chevron to expand the individual sessions. A task done only once shows as a plain row. Click any entry (or an expanded session) to **edit** it inline — task text plus `.field` date pickers for start/end — or **delete** it. The **running** entry is editable too: tap its card at the top to change the task text or start time (the End field shows "running…"). In the editor, **Enter** saves from any field and **Tab / Shift-Tab** walk the fields (including each date picker's day/month/year/hour/min sub-components). **＋** adds a manual entry (a 1-hour block; on past months it anchors to noon of the last day) — **Cancel** in its editor removes it again. `hours.json` is written atomically with `0600` perms; if it ever becomes unreadable it's set aside as `hours.json.corrupt-<ts>` (with a red notice in the tab) instead of being overwritten.
- **Resume** (⟳ on a row or nest) stops whatever's running and starts a fresh entry with the same task text **and the same project·phase** (or none, if the source had none).
- **Per-entry copy** (📄 → ✓) copies just that entry's task text — handy when pasting descriptions one-by-one.
- **Month nav** — ‹ / › walk months; the log and totals scope to the shown month.
- **Severa project·phase** — with a `severa.json` config (see [[Configuration]]), entries can be tagged with a Severa **project → phase** from a nested menu. The list is *your* projects only, derived from your own recent Severa work-hours (the API's `?userGuids=` filter is ignored, but the path sub-resource `GET /users/{guid}/workhours` is user-scoped, so the picker seeds project→phase→workType from what you've actually logged). The picker sits on the **nest header** — a project is assigned **per task/day nest**, so all of a task's sessions share it and only their times differ (editing a single session inside a nest touches only its time). On the start card the selection is **sticky** (carries to the next start). The label is blue when assigned, **green once synced**.
- **Smart auto-fill** — when you *start* a timer, the project is guessed from the task text: a distinctive word of a project name (the customer token — generic words like "consultancy"/"development" and dates are stripped) is matched against what you typed, and that project·phase is selected automatically (a phase word like "bug" or "dev" narrows a multi-phase project). It only runs **at creation** and only if you haven't hand-picked a project for that start — pick one yourself and it's respected; change a created entry's project and it sticks (never re-guessed).
- **Upload to Severa** (⬆ on each **day header**) — uploads **one day at a time**. The day is aggregated into `day × phase × workType` buckets, each **rounded up** to the configured step (`roundUpMinutes`, default 30 min), and POSTed to Severa (`POST /workhours`). A confirm dialog shows *"N new, M updated"* and the rounded total. Entries with no project (or a phase with no work type) are skipped (the dialog says how many); the **running timer is never uploaded**. Synced entries/nests get a green cloud-check. Days are bucketed in the timesheet's timezone (`severa.json` `timeZone`, default Europe/Helsinki), so travelling doesn't re-key uploaded days.
  - **Re-upload updates, doesn't duplicate** — each bucket's Severa workhour guid is remembered (`~/.config/kajo/hours-uploads.json`), so changing a day's hours and re-uploading **PATCHes the existing row** (`PATCH /workhours/{guid}`) rather than adding a second one. Unchanged buckets are skipped, so a fully-synced day hides its ⬆ button. Failures show the HTTP status + body under the month bar. (Severa refuses edits to **closed** days or **invoiced** hours — those report as failed.)
  - **Kajo never deletes or edits rows it didn't create.** If an uploaded bucket disappears from the log (you re-assigned the nest to another phase, moved it to another day, or deleted it), the day header shows a **⚠**: hover for which row(s) still carry the old hours, fix them in Severa yourself, then pick **Forget** from the ⚠ menu to clear the marker.
- **Copy month for Severa** (📄 in the month bar) puts a chronological plain-text list on the clipboard — **one line per task per day**, `d.M.  task — N.NN h` (same-day repeats summed), plus a total — ready to paste (the manual fallback when you'd rather not use the direct upload).
- **Open in a window** (🗔) pops the month's log into a **floating always-on-top** `NSWindow` (closes the drop-down panel) so you can park it beside the browser while filling the timesheet; it shows the same **one-line-per-task-per-day** breakdown with a copy button on the **left** for less mouse travel.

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

- **Tailscale** — via `tailscale up --accept-dns=false` / `down`.
- **OpenVPN · <profile>** — via the [`vpn` CLI](https://github.com/Mangust1/vpn-cli): openvpn (Homebrew 2.7) runs as a root LaunchDaemon in `--management-hold`, and the CLI talks to its unix management socket, so Kajo never needs sudo. Flipping the switch on = `vpn connect <profile>`: for SAML/WEB_AUTH profiles (OpenVPN Access Server SSO) the login page opens in your browser and the row shows a spinner until the server reports CONNECTED. Off = `vpn down` (SIGTERM; launchd restarts the daemon back into hold). One-time setup per profile: drop the `.ovpn` into `~/.config/vpn/`, run `vpn install <profile>` (asks for sudo once), pick it in `vpn.json`.

Tailscale is detected via its CLI so its 100.64/10 address doesn't confuse the Twingate heuristic.

### 🤖 AI (`ai`)
Status/usage panel for a **local LLM server** (an oMLX server on `127.0.0.1:8000` by default) — loaded models and usage at a glance.

## Caching

UniFi, Network, and Pi persist their last data to `UserDefaults` and render it **instantly** on open, then refresh in the background. "updating…" shows only on the very first load; a failed refresh keeps the cached view instead of flashing an offline state.
