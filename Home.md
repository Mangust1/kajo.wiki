<p align="center">
  <img src="https://raw.githubusercontent.com/Mangust1/kajo/master/assets/kajo-banner.png" alt="Kajo" width="560">
</p>

**Kajo** (Finnish: *glow*) is a Noctalia-inspired drop-down control center for macOS: one translucent, Gruvbox-themed window with everything on tabs, summoned pre-switched to whichever tab you ask for via `kajo://` URLs or a built-in menu-bar icon.

> ⚠️ **100% vibe-coded — use at your own risk.** Built almost entirely by AI pair-programming (Claude Code). It's a personal tool, not a polished product. Read the code before you run it.

<p align="center">
  <img src="https://raw.githubusercontent.com/Mangust1/kajo/master/assets/kajo-screenshots.png" alt="Kajo tabs" width="840">
</p>

## At a glance

- **16 tabs** — 11 work for anyone out of the box, 5 optional ones expect your own backend (UniFi, Home Assistant, a Pi health endpoint, VPN clients, a local LLM server). Unconfigured tabs just show a "No config" hint.
- **Now Playing, with or without Spotify.app** (v0.38–0.48) — the Music tab drives the Spotify desktop app via AppleScript, or (`"musicSource": "spotifyd"`) a headless Spotify Soloist Connect player (Spotify's official headless client; it replaced spotifyd in v0.48.0) through the Spotify Web API, with an Up next queue (incl. a local *Remove from queue*), a link field, playlists with per-playlist tracks and *Remove from playlist* + Undo, search, a device picker, click-or-drag seek, and the system media controls (headphone pause/resume, media keys, Control Center). See [[Tabs]].
- **Power** — battery charge, health, cycles and a live draining wattage read from the SMC every second (v0.37.1).
- **Terminal window** (v0.27) — quake-style drop-down terminal (`kajo://terminal`) that follows you to the active Space (or pins to one, optionally), runs your own command (default: attach a persistent tmux session), pastes clipboard images into Claude Code with ⌘V. See [[Terminal]].
- **Scratch + Kajo Viewer** (v0.29/v0.31) — `kajo://scratch` toggles a floating autosaved notepad; the separate **Kajo Viewer.app** (same binary, own bundle id so it shows in Cmd+Tab/AltTab) is an *Open with…* target for plain-text files, ANSI codes stripped, never saved. See [[URL Scheme and Automation]].
- **SwiftPM + Makefile** — no Xcode project. `Package.swift` declares the one dependency ([SwiftTerm](https://github.com/migueldeicaza/SwiftTerm), for the terminal window); `make` wraps `swift build`. Source is split per-tab across `Sources/*.swift` (one file per tab + Theme/Config/Panel/App infra); `main.swift` holds only the bootstrap/entry. The Makefile globs `Sources/*.swift`.
- **`LSUIElement` agent** — no dock icon; lives behind a menu-bar icon and the `kajo://` URL scheme.
- **Notch island** (v0.32) — the panel springs out of the MacBook notch, Dynamic Island style: black neck fused with the hardware notch, blurred Gruvbox body below; on a notchless display it grows from the top centre of the menu bar. Hovering the notch peeks a row of tab icons, click one to open that tab (`notchHover` in `config.json` / Settings → General turns the peek off).
- **Island ears** (v0.33) — the collapsed island carries live widgets flanking the notch: left, the Claude Code session glyph: three stacked lines, personal / work / renta, each coloured by that instance's state from `~/.config/kajo/claude-state/<who>`, written by the Claude Code hook; click → Soppi) and Hours (running task + elapsed, or today's total); right, now playing from either Spotify source (artwork, title, artist, bouncing bars; hides a minute after pause). The island lives on the primary display: a real notch if it has one, otherwise (v0.34, e.g. the ultrawide in clamshell) a **virtual notch**, a black pill in the menu bar that carries the same ears, the peek and the panel, shown only while an ear has something to say. The collapsed island hides whenever the menu bar is hidden system-wide (a game, a fullscreen space on a notchless display) and comes back with it. `islandEars` turns the ears off. These replaced the SketchyBar items.
- **Gruvbox everywhere** — explicit palette, translucent `NSVisualEffectView` body.
- **Config-driven** — everything personal lives in optional JSON files under `~/.config/kajo/`; the app ships sane defaults.

## Wiki contents

| Page | What's there |
|---|---|
| [[Installation]] | Prereqs, code signing, `make` targets, launch triggers, LaunchAgent, first-run permissions |
| [[Tabs]] | In-depth overview of all 16 tabs |
| [[Terminal]] | The drop-down terminal window (`kajo://terminal`) — Space-pinned, Claude-Code-friendly |
| [[Configuration]] | Full reference for every `~/.config/kajo/*.json` file, with examples |
| [[URL Scheme and Automation]] | Every `kajo://` route, headless clipboard actions, Raycast script commands, CLI flags |
| [[Troubleshooting]] | Signing/TCC gotchas, common pitfalls, debugging tips |

## Quickstart

Download the DMG from the [releases page](https://github.com/Mangust1/kajo/releases/latest) and drag Kajo to Applications, or build from source:

```sh
git clone https://github.com/Mangust1/kajo && cd kajo
make install                    # build + sign + copy to /Applications + register kajo://
open "kajo://tab/calendar"      # summon it
```

See [[Installation]] for signing options (the default `SIGN_ID` cert exists only in the author's keychain) and ways to wire up a hotkey.

## Releases

`make dmg` builds a Developer ID signed DMG (Kajo and Kajo Viewer, hardened runtime) in `dist/`, and `make notarize` has Apple notarise and staple it. Both need an Apple Developer Program membership; see "Building a release" in the README. Building from source with `make install` works without one.

Releases are on the [releases page](https://github.com/Mangust1/kajo/releases). Since v0.51 Kajo checks it once a day and shows a row in the panel when a newer version is out; updating means downloading the DMG and dragging Kajo over the old copy. Settings in `~/.config/kajo/` are kept.
