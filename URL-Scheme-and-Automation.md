# URL Scheme and Automation

Kajo registers the **`kajo://`** URL scheme (`make install` does the `lsregister` step). Everything the app does can be triggered from the command line, hotkey tools, sketchybar, or Raycast.

> Use **`open -g`** for headless actions so the triggering app keeps focus.

## Summoning tabs

```sh
open "kajo://tab/calendar"     # open the panel on a tab
open "kajo://calendar"         # short form, same thing
open -g "kajo://hide"          # close the panel if it's open
```

Tab names: `calendar` `timer` `music` `sound` `power` `network` `unifi` `vpn` `home` `pi` `ai` `system` `currency` `memes` `clipboard` `hours` (same names as `enabledModules` in `config.json`).

- Re-firing the currently visible tab **toggles the panel closed**.
- An unknown name just toggles the panel on its last tab.
- Dismissing the panel returns focus to the app you came from.

## Scratch notepad and file viewer

```sh
open "kajo://scratch"          # toggle the always-on-top scratch notepad (~/.config/kajo/scratch.txt, autosaved)
open -a "Kajo Viewer" plan.log  # open a text file in Kajo Viewer
```

- **Scratch** (v0.29) — small floating plain-text window; toggles open/hidden, remembers its frame, autosaves 0.5 s after edits, on hide and on quit.
- **Kajo Viewer.app** (v0.31) — a second bundle built from the same binary and installed next to Kajo. It is an *Open with…* target (alternate handler) for plain-text and log files, e.g. a browser download. Each file opens in its own Scratch-looking window with ANSI escape codes stripped (Terraform plan logs become readable). Editable for trimming, but never saved; ⌘W closes, the app quits with its last window. It is a regular app on purpose: Kajo itself is hidden from Cmd+Tab and per-app switcher blacklists (AltTab), the viewer should not be.

## Headless clipboard actions

No panel is shown for these — they act on the clipboard directly:

| Route | What it does |
|---|---|
| `kajo://terminal` | Toggle the **drop-down terminal window** (see [[Terminal]]) on the current Space/screen; hides on focus loss. |
| `kajo://terminal/repin` | Re-place the terminal on the *current* Space/screen (pinned mode). |
| `kajo://terminal/send?text=…` | Type `text` into the running program (URL-encoded). Add `&enter=1` to press Return, `&show=1` to also bring the window up. Headless otherwise — e.g. a Raycast script that feeds a prompt to Claude Code. |
| `kajo://terminal/paste` | Same, with the clipboard's text (`?enter=1&show=1` accepted). |
| `kajo://clip/prev` | Puts the **previous** clipboard item back on the pasteboard and floats it to the top — press again to ping-pong between your two latest copies. |
| `kajo://clip/clean` | **URL cleaner:** strips tracking parameters from the URL on the clipboard and writes the clean version back (it also lands in history as a new item). Shows a transient HUD: *URL cleaned* / *already clean*. When the clipboard is not a URL it runs the **command cleaner** (v0.49.0, see [[Tabs]] → Clipboard): HUD *command cleaned* / *joined to one line* / *back to multi-line*. |

### What the URL cleaner strips

- **Global tracker blocklist** — `utm_*`, `fbclid`, `gclid`, `gclsrc`, `dclid`, `msclkid`, `yclid`, `twclid`, `ttclid`, `igsh(id)`, `igsi`, `srsltid`, `spm`, `mc_*`, `pk_*`, `ref`, `ref_src`, Meta-ads `campaign_id`/`adset_id`/`ad_id`, and friends.
- **Host-scoped rules** where a param is only junk on that site: YouTube/Spotify `si` (+ YouTube `feature`, `pp`), X/Twitter `s`, `t`, Booking.com session/affiliate + search-results tracking (`sid`, `aid`, `label`, `srpvid`, `srepoch`, `matching_block_id`, `atlas_src`, `sr_order`, `ucfs`, `dest_id`, `dest_type`) while keeping the dates and party size, and Threads (`xmt`, `slof`).
- **Amazon:** any product URL collapses to `https://amazon.xx/dp/ASIN`.

Legit query params (`?q=`, `?id=`, …) and `#fragments` are left untouched. Kept parameter values stay byte-identical (no re-encoding).

## Raycast script commands

The repo ships ready-made Script Commands in **`raycast-scripts/`**:

| Script | Runs |
|---|---|
| `kajo-music.sh` | `open "kajo://tab/music"` — summon Now Playing |
| `kajo-scratch.sh` | `open -g "kajo://scratch"` — toggle the Scratch notepad |
| `kajo-clipboard.sh` | `open "kajo://tab/clipboard"` — summon clipboard history |
| `kajo-currency.sh` | `open "kajo://tab/currency"` — summon the currency converter |
| `kajo-hours.sh` | `open "kajo://tab/hours"` — summon the work-hour tracker |
| `kajo-terminal.sh` | `open -g "kajo://terminal"` — toggle the drop-down terminal (bind e.g. ⌃⌥⇧' to it) |
| `kajo-paste-previous.sh` | `open -g "kajo://clip/prev"` |
| `kajo-clean-url.sh` | `open -g "kajo://clip/clean"` |
| `kajo-clipboard-to-thor.sh` | `kdeconnect-cli --send-clipboard` directly (current clipboard → paired Android device; Kajo not involved) |

Setup: Raycast → Settings → Extensions → **Script Commands → Add Directory** → pick `raycast-scripts/` (Raycast does **not** scan subfolders — add that exact directory), then assign hotkeys to the commands.

> ⚠️ **Use Script Commands, not Raycast Quicklinks**, for the clipboard actions: opening a Quicklink copies its URL to the clipboard (polluting the history you're about to act on) and activates the frontmost app. Kajo ignores its own `kajo://` strings when capturing, but Script Commands avoid the problem entirely.

## CLI flags

```sh
/Applications/Kajo.app/Contents/MacOS/Kajo --clean-url "https://example.com/?utm_source=x"
# → https://example.com/
```

`--clean-cmd "<text>"` does the same for one press of the command cleaner. Prints the cleaned URL (or the input unchanged if it isn't an http(s) URL) and exits — handy for scripting and for testing blocklist changes.

## sketchybar example

```sh
sketchybar --set clock   click_script="open 'kajo://tab/calendar'"
sketchybar --set battery click_script="open 'kajo://tab/power'"
sketchybar --set volume  click_script="open 'kajo://tab/sound'"
```

### Now playing in SketchyBar (Soloist source)

With `"musicSource": "spotifyd"` (Spotify Soloist since v0.48.0) the state file `~/.config/kajo/spotifyd-state.json` is the shared source: the bridge (`tools/soloist-bridge.py`) writes each playback state into it, including `ARTIST`, `ALBUM` and `ARTIST_TRACK_ID`, and Kajo writes `ARTIST` + `ARTIST_TRACK_ID` again once its Web API lookup finds the artist. Both then fire the custom SketchyBar event `spotifyd_change` (Kajo only when `/opt/homebrew/bin/sketchybar` exists). The event and file names are unchanged from the spotifyd days. Subscribe an item to it and read the file:

```sh
sketchybar --add event spotifyd_change
sketchybar --subscribe music spotifyd_change
sketchybar --set music click_script="open 'kajo://tab/music'"
```

In the item's script, show `ARTIST` only when `ARTIST_TRACK_ID` equals `TRACK_ID` (otherwise it belongs to the previous track), and use `_playing` for the play state. The bridge is `tools/soloist-bridge.py` in the repo.
