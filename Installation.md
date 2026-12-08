# Installation

## From a release (the easy way)

Download the latest `Kajo-<version>.dmg` from the [releases page](https://github.com/Mangust1/kajo/releases/latest), open it and drag `Kajo.app` and `Kajo Viewer.app` to Applications. Requires macOS 14 or newer on Apple silicon. The DMG is signed with a Developer ID and notarised. Continue at [A way to open it](#a-way-to-open-it) and [First-run permissions](#first-run-permissions).

The rest of this page, up to "A way to open it", is for building from source.

## Prerequisites

- **macOS 14+**
- **Xcode Command Line Tools** — `xcode-select --install` (gives `swift build` and `make`; no Xcode app needed). Swift 5.9+ toolchain.
- **Optional:** [`blueutil`](https://github.com/toy/blueutil) via Homebrew — only for Bluetooth connect/disconnect buttons in the Sound tab

## Code signing (read this first)

The Makefile signs every build with a **stable self-signed certificate** so macOS privacy permissions (TCC: Bluetooth, Location, Calendar, Spotify automation) persist across rebuilds. The cert named in `SIGN_ID` exists only in the author's keychain, so pick one:

**(a) Recommended — create your own self-signed cert** with the exact name the Makefile expects (check `SIGN_ID` at the top of the `Makefile`):

1. Keychain Access → Certificate Assistant → *Create a Certificate…*
2. Name it to match `SIGN_ID`, Identity Type *Self-Signed Root*, Certificate Type **Code Signing**
3. `make install`

TCC grants now survive rebuilds, because the designated requirement stays stable.

**(b) Simpler — ad-hoc signing.** Edit the Makefile: `SIGN_ID := -`. Works fine, but macOS treats every rebuild as a new app, so you'll re-approve permission prompts after each rebuild.

## Quick install — `install.sh`

```sh
./install.sh                 # auto: use existing "Kajo Self-Signed" cert, else ad-hoc
./install.sh --self-signed   # create the self-signed cert (TCC persists across rebuilds)
./install.sh --adhoc         # ad-hoc sign; simplest, but re-approve TCC each rebuild
```

The installer checks prerequisites (macOS 14+, Command Line Tools, `swift`/`make`), sorts out the signing identity (detects an existing `Kajo Self-Signed` cert, or creates one with `--self-signed`, or falls back to ad-hoc), runs `make install`, and prints next steps. It's the hands-off equivalent of the manual steps below.

## Build & install (manual)

```sh
make build      # swift build -c release → Kajo.app in the repo + codesign (first build fetches SwiftTerm, ~1 min)
make install    # build + replace /Applications/Kajo.app whole + lsregister kajo:// + relaunch
make check      # headless self-check: -DDEBUG build runs the asserts and exits
make dev        # parallel "Kajo Dev.app" — own bundle id / kajodev:// scheme /
                # ~/.config/kajo-dev/ config dir, runs alongside the daily driver
```

`SIGN_ID` is overridable from the environment, e.g. `make install SIGN_ID=-` for ad-hoc.

> ⚠️ **The live app is `/Applications/Kajo.app`.** `make build` alone only updates the repo copy — always `make install` to deploy. Only the `install` target registers the URL scheme, so the repo build can't shadow the installed one.

> ⚠️ **Quit `Kajo Dev` when you're done testing.** A forgotten dev instance double-polls the clipboard and makes the panel feel sluggish.

## A way to open it

Kajo is summoned via `kajo://tab/<name>` URLs (see [[URL Scheme and Automation]]). Out of the box you get a **menu-bar icon** (grid symbol → menu of enabled tabs). Other options:

- **[sketchybar](https://github.com/FelixKratz/SketchyBar):** point click scripts at tabs, e.g. `click_script="open 'kajo://tab/calendar'"` on the clock item, battery → power, volume → sound, …
- **Raycast:** add the repo's `raycast-scripts/` directory as a Script Commands folder (see [[URL Scheme and Automation]]).
- **Any hotkey tool** (skhd, Hammerspoon, macOS Shortcuts): bind `open -g "kajo://tab/<name>"`.

Re-firing the same tab toggles the panel closed. Click outside or press `Esc` to dismiss — focus snaps back to the app you came from.

## Always-on (optional)

Opening any `kajo://` URL launches the app on demand, so a LaunchAgent is optional. For always-on, create `~/Library/LaunchAgents/fi.mangusti.kajo.plist` with `RunAtLoad` pointing at `/Applications/Kajo.app/Contents/MacOS/Kajo`.

## First-run permissions

macOS prompts as you open tabs — approve what you use:

| Prompt | Needed by |
|---|---|
| Calendar | Calendar tab (upcoming events) |
| Location | Network tab (CoreWLAN Wi-Fi scanning requires it) |
| Bluetooth | Sound tab (device list) |
| Automation → Spotify | Now Playing tab |

The Network tab's silent **Wi-Fi priority toggle** additionally needs a sudoers rule granting `NOPASSWD` for `networksetup -ordernetworkservices` only (e.g. `/etc/sudoers.d/kajo-networksetup`, mode 0440). Skip it if you don't want that.
