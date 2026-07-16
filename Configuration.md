# Configuration

All config lives in **`~/.config/kajo/`** (the dev build reads `~/.config/kajo-dev/` instead — derived from the bundle id). **Every file is optional**: missing or partial files fall back to baked-in defaults, so Kajo runs fine with an empty config dir. Config loads at launch — restart Kajo after editing.

Files holding secrets (`unifi.json`, `ha.json`, `pi.json`) should be `chmod 600`. Paths support `~`. The repo's `config-examples/` folder has copy-paste starting points.

| File | Controls |
|---|---|
| `config.json` | Which tabs are enabled + the menu-bar icon |
| `calendar.json` | World-clock cities + home timezone |
| `clipboard.json` | History cap, secret TTL, image size cap, Neovim integration |
| `ai.json` | Local LLM server URL |
| `unifi.json` | UniFi controller endpoint + credentials *(secret)* |
| `ha.json` | Home Assistant URL + token + entity list *(secret)* |
| `pi.json` | Pi health endpoints + optional remote token *(secret)* |

## config.json — module manifest

```json
{
  "enabledModules": ["calendar", "timer", "music", "sound", "power", "network",
                     "unifi", "vpn", "home", "pi", "ai", "system", "memes", "clipboard"],
  "menuBarIcon": true
}
```

- `enabledModules` — which tabs show in the rail. Names match `kajo://tab/<name>`. **Omit the file → all modules enabled.**
- `menuBarIcon` — `false` hides the built-in NSStatusItem (e.g. if you summon Kajo purely via sketchybar/hotkeys).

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
{ "omlxURL": "http://127.0.0.1:8000" }
```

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

## Not config files, but related

- **World cities fallback** — without `calendar.json`, built-in defaults apply.
- **Memes library** — stored at `~/.config/kajo/memes/` (`index.json` + `files/` + `trash/`); images are added from the clipboard inside the tab, not by dropping files.
- **Wi-Fi priority toggle** — needs a sudoers rule, not a JSON file; see [[Installation]].
