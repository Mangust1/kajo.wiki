# Configuration

All config lives in **`~/.config/kajo/`** (the dev build reads `~/.config/kajo-dev/` instead — derived from the bundle id). **Every file is optional**: missing or partial files fall back to baked-in defaults, so Kajo runs fine with an empty config dir. Config loads at launch — restart Kajo after editing.

Files holding secrets (`unifi.json`, `ha.json`, `pi.json`) should be `chmod 600`. Paths support `~`. The repo's `config-examples/` folder has copy-paste starting points.

## Settings window (the easy way)

You don't have to hand-edit JSON. Kajo has a **built-in Settings window** — open it from the **menu-bar icon → *Settings…***, the **System tab's Settings button**, or `open "kajo://config"`. It's an external window (not the drop-down panel) that edits every file below:

- **Per-file typed forms** — toggles, text/secure fields, add/remove rows for lists (calendar cities, HA entities, currencies) and the enabled-modules grid — **plus a raw-JSON view**; a segmented switch at the top-right flips between them and they stay in sync.
- **Every tab is listed**, including config-less ones (grouped under *NO SETTINGS* with a note) — nothing looks forgotten. Disabled modules still show and stay editable; the config just does nothing until the tab is re-enabled.
- When a file **doesn't exist yet**, the form pre-fills the app's current effective defaults so it's never blank.
- **Save** writes the file (secrets `chmod 600`) and validates JSON; **Relaunch Kajo** applies it (~0.4 s). Config still loads at launch, so a relaunch is needed to apply.

| File | Controls |
|---|---|
| `config.json` | Which tabs are enabled + the menu-bar icon |
| `calendar.json` | World-clock cities + home timezone |
| `clipboard.json` | History cap, secret TTL, image size cap, Neovim integration |
| `ai.json` | Local LLM server URL, TL;DR model |
| `currency.json` | Currencies in the converter (code + flag emoji) |
| `unifi.json` | UniFi controller endpoint + credentials *(secret)* |
| `ha.json` | Home Assistant URL + token + entity list *(secret)* |
| `pi.json` | Pi health endpoints + optional remote token *(secret)* |
| `terminal.json` | Drop-down terminal: `command`, `width`/`height` (screen fractions), `topGap` px, `font`, `fontSize`, `borderWidth`, `pinToSpace` — see [[Terminal]] |
| `terminal.sh` | Default terminal command when present (`chmod +x`); the example attaches a persistent tmux session |
| `vpn.json` | OpenVPN `profile` for the VPN tab's switch + `vpnBin` path (see section below) |
| `severa.json` | Visma Severa REST credentials for the Hours project picker + upload *(secret)* |

## config.json — module manifest

```json
{
  "enabledModules": ["calendar", "timer", "music", "sound", "power", "network",
                     "unifi", "vpn", "home", "pi", "ai", "system", "memes", "clipboard", "hours"],
  "menuBarIcon": true,
  "notchHover": true,
  "musicSource": "spotify",
  "spotifyClientID": "",
  "spotifyDevice": "MacBook"
}
```

- `enabledModules` — which tabs show in the rail. Names match `kajo://tab/<name>`. **Omit the file → all modules enabled.**
- `menuBarIcon` — `false` hides the built-in NSStatusItem (e.g. if you summon Kajo purely via sketchybar/hotkeys).
- `islandEars` — `false` hides the live widgets on the collapsed island (Claude state, Hours, now playing). Default `true`. Also in Settings → General.
- `updateCheck` — `false` stops the daily new-version check. Default `true`: Kajo asks GitHub once a day for the latest release and, when it is newer than the running app, shows a row at the bottom of the panel with a link to the release page (× skips that version). Read at launch. Also in Settings → General, which shows the running version too.
- `musicSource` — `"spotify"` (default: Spotify.app via AppleScript) or `"spotifyd"` (a headless Spotify Soloist Connect player, now playing from `spotifyd-state.json`, controls via the Spotify Web API). Since v0.48.0 the player behind this value is Soloist, not spotifyd; the value and the state file name are kept for compatibility. See [[Tabs]] → Now Playing.
- `spotifyClientID` — client ID of your own Spotify developer app (redirect URI `http://127.0.0.1:8899/callback`; PKCE, no secret). Empty = the tab asks for it. Soloist source only.
- `spotifyDevice` — the Connect device name play transfers to; must match the name Soloist runs under (`-n` in the wrapper script). Default `"MacBook"`.
- `spotifyAutoResume` and `spotifydLaunchLabel` were removed in v0.48.0 (auto-resume and the spotifyd watchdog are gone).
- `notchHover` — `false` turns off the hover peek (the row of tab icons that appears when the mouse enters the notch, or the 10 pt top-centre strip of a notchless screen). Default `true`. Also in Settings → General.

## calendar.json — clocks & weather

```json
{
  "homeTimezone": "Europe/Helsinki",
  "cities": [
    {"name": "Helsinki", "tz": "Europe/Helsinki", "lat": 60.1699, "lon": 24.9384},
    {"name": "London",   "tz": "Europe/London",   "lat": 51.5074, "lon": -0.1278}
  ]
}
```

- `tz` is an IANA timezone name; `lat`/`lon` feed Open-Meteo weather (no API key).

## clipboard.json — history manager

```json
{
  "historyCap": 100,
  "secretTTLSeconds": 20,
  "maxImageMB": 5,
  "nvrPath": "~/Library/Python/3.14/bin/nvr",
  "nvimSocket": "/tmp/nvimsocket2",
  "kdeconnectCli": "/Applications/KDE Connect.app/Contents/MacOS/kdeconnect-cli",
  "kdeconnectDeviceId": ""
}
```

- `historyCap` — max non-secret items kept (oldest evicted).
- `secretTTLSeconds` — how long concealed copies (passwords) stay pasteable in the in-memory secret lane.
- `maxImageMB` — image captures larger than this are skipped.
- `nvrPath` / `nvimSocket` — for the "→ vim" action ([neovim-remote](https://github.com/mhinz/neovim-remote) binary + the socket your nvim listens on). Irrelevant if you don't use it.
- `kdeconnectCli` / `kdeconnectDeviceId` — for the "📱 → Thor" send-to-Android action. Both optional: the CLI defaults to the KDE Connect.app bundle path, and an empty device id means "first paired + reachable device" (`kdeconnect-cli --list-available --id-only` shows ids if you want to pin one).

History itself is stored at `~/.config/kajo/clipboard/` (`index.json` + `files/` for images).

## ai.json — local LLM server

```json
{ "omlxURL": "http://127.0.0.1:8000", "summaryModel": "gemma-4-26b-a4b-it-4bit" }
```

`summaryModel` is the model that writes the Hours window's TL;DR.

## currency.json — converter currencies

```json
{
  "currencies": [
    {"code": "EUR", "flag": "🇪🇺"},
    {"code": "GBP", "flag": "🇬🇧"},
    {"code": "THB", "flag": "🇹🇭"},
    {"code": "MYR", "flag": "🇲🇾"}
  ]
}
```

- Each entry is a `code` + a `flag` emoji shown in the row.
- **EUR is the base** (rates are fetched EUR-relative) and is always forced first, regardless of order — it's re-inserted if you omit it.
- Codes must be ones ExchangeRate-API serves (~160 ISO codes incl. VND; no crypto). See the supported list at `https://www.exchangerate-api.com/docs/supported-currencies`.
- Omit the file → defaults to EUR / GBP / THB / MYR.

## unifi.json — UniFi controller *(secret, chmod 600)*

```json
{
  "host": "https://192.168.1.1",
  "username": "kajo-readonly",
  "password": "…",
  "site": "default"
}
```

- Use a **local controller account** (not your Ubiquiti SSO account) — a read-only one is plenty; Kajo only reads `stat/health`.
- Self-signed controller certificates are accepted.
- `site` defaults to `default`.

## ha.json — Home Assistant *(secret, chmod 600)*

```json
{
  "url": "http://homeassistant.local:8123",
  "token": "eyJhbGciOi…",
  "entities": [
    "light.living_room",
    "switch.coffee_machine",
    "lock.front_door",
    "climate.hallway"
  ]
}
```

- `token` — a long-lived access token (HA profile → Security).
- `entities` — exactly which entities the tab shows, in order. Lights/switches get a toggle, locks get lock/unlock, others are read-only. **All three keys are required** for the tab to activate.

## pi.json — home-server health *(secret, chmod 600)*

```json
{
  "local": "http://192.168.1.10:9099/health",
  "remote": "https://health.example.com/health.json",
  "remoteHeader": "X-Kajo-Token",
  "remoteToken": "…"
}
```

- `local` — a LAN endpoint returning the health JSON (`url` accepted as a legacy alias). Tried first with a short (~2.5 s) timeout.
- `remote` *(optional)* — a fallback snapshot URL for when you're away from home (e.g. a CDN-hosted copy). If `remoteToken` is set it's sent in the `remoteHeader` header (default `X-Kajo-Token`).
- Either `local` or `remote` alone is enough to activate the tab.

Any endpoint returning the expected JSON shape works (the author runs a small companion health container on a Raspberry Pi; the tab renders CPU, temperature, disk, and per-service status).

## severa.json — Visma Severa REST *(secret, chmod 600)*

Enables the **Severa project picker + direct upload** in the [[Tabs|Hours]] tab. Without it, Hours works as a plain tracker.

This file has a typed form in the **Settings window** (gear → Severa), so you can paste the client id / secret and adjust the rounding without editing JSON.

```json
{
  "url": "https://api.severa.visma.com/rest-api",
  "clientId": "…",
  "clientSecret": "…",
  "userGuid": "…",
  "roundUpMinutes": 30,
  "timeZone": "Europe/Helsinki"
}
```

- `clientId` / `clientSecret` — REST **client credentials**, created by a Severa **administrator** under the gear → **Integrations** (needs the REST API upgrade; Business/Platinum/Enterprise editions). Grant the scopes **`projects:read`, `hours:read`, `hours:write`**. Kajo requests exactly these when it fetches a token — it never deletes anything in Severa, so `hours:delete` is not needed.
- `userGuid` — *your* Severa user guid, so the picker and upload scope to you. Find it once from `GET /users` (match your email), or from any of your work-hour rows.
- `url` — the REST base; the default above is the standard Visma Severa host. Kajo appends `/v1.0/…` itself.
- `roundUpMinutes` *(optional, default 30)* — each uploaded day×phase bucket is rounded **up** to this step (e.g. `30` → next half-hour, `15` → next quarter-hour, `0` → no rounding).
- `timeZone` *(optional, default `Europe/Helsinki`)* — the **timesheet's** IANA zone. Days are bucketed and `eventDate` is formatted in this zone, not the Mac's, so working from another timezone doesn't re-key already-uploaded days (which would duplicate rows) or slide evening entries onto the next day. Clock times in the log still display local.

Notes: tokens are cached ~55 min (Severa tokens live 1 h); a 401 drops the cached token and retries once. The picker's project→phase→workType list is **derived from your own recent work-hours** (last 180 days, refreshed at most every 10 min) — the API's `?userGuids=` query filter is silently ignored, but the path sub-resource `GET /users/{guid}/workhours` *is* user-scoped. Uploads round each day×phase bucket **up** and PATCH the existing row on re-upload; the bucket→workhour-guid map lives in `~/.config/kajo/hours-uploads.json` next to the log (0600; migrated automatically from the old `UserDefaults` key on first launch). Failed calls show the HTTP status + body in the tab.

## Not config files, but related

- **World cities** — nothing is built in (since v0.51.1). Without `cities` in `calendar.json` the Calendar tab shows a hint with a link to Settings; without `homeTimezone` the Mac's own timezone is home.
- **Memes library** — stored at `~/.config/kajo/memes/` (`index.json` + `files/` + `trash/`); images are added from the clipboard inside the tab, not by dropping files.
- **Hours log** — the work-hour entries are stored at `~/.config/kajo/hours.json` (a JSON array of `{task, start, end}`, plus optional `projectGuid/projectName/phaseGuid/phaseName/workTypeGuid/workTypeName` when tagged with a Severa phase). No config file; the tab creates and manages it. Which day×phase buckets have been uploaded to Severa is tracked separately in `UserDefaults` (key `hours.uploads.v1`).
- **Wi-Fi priority toggle** — needs a sudoers rule, not a JSON file; see [[Installation]].

## `vpn.json`

```json
{ "profile": "work", "vpnBin": "~/bin/vpn" }
```

`profile` = which `~/.config/vpn/<profile>.ovpn` the VPN tab's OpenVPN switch connects; `vpnBin` = where the `vpn` CLI lives. See the VPN tab in [[Tabs]] for the one-time `vpn install` step.

