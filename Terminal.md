# Terminal

**Since v0.27.** A quake-style drop-down terminal window, `kajo://terminal`. Not a tab — its own normal-level window (other windows can cover it), built on [SwiftTerm](https://github.com/migueldeicaza/SwiftTerm) (the reason Kajo moved to SwiftPM).

## Behaviour

**Follow mode (default).** `kajo://terminal` shows the terminal on the Space you're on, on the screen the mouse is on, 80 % × 50 % under the top edge. It hides when focus goes to another window **on the same screen** (quake semantics); if you click something on your *other* display it stays up, and the next summon just re-focuses it. Space moves use AppKit's `.moveToActiveSpace` collection behaviour — ordering a window out and back in does *not* re-place it on macOS, the old Space sticks.

**Pinned mode** (`"pinToSpace": true`). The window is never ordered out — "hidden" is alpha 0 + ignore mouse + focus handed back — so it keeps the Space it was first summoned on, and summoning from elsewhere makes macOS jump there. `kajo://terminal/repin` re-places it on the current Space/screen.

Either way the window re-fits itself to its screen on show and on display changes (dock/undock). A short grace period after each summon ignores the stale focus-loss event a Space switch produces. A tiny debug trail lives in `~/.config/kajo/terminal.log`.

## What runs inside

`~/.config/kajo/terminal.sh` if present (executable), else a login `zsh`. The example script (`config-examples/terminal.sh`) attaches a persistent **tmux** session, so whatever runs inside — e.g. two Claude Code sessions in two panes — survives Kajo restarts. Ctrl+H/J/K/L pane navigation, mouse, copy mode etc. are tmux's. The example also colours tmux pane borders to match the window frame.

## Keys, aimed at Claude Code

| Chord | Sent | Why |
|---|---|---|
| ⌘V with an **image** on the clipboard (no text) | Ctrl+V | Claude Code reads the clipboard image itself and attaches it |
| ⌘V with text · ⌘C · ⌘A | normal paste / copy / select | Kajo installs an Edit menu so these reach an agent app |
| ⇧↩ | ESC CR | newline in the Claude prompt (Option+Enter semantics, tmux-safe) |
| ⌥← / ⌥→ | ESC b / ESC f | word left/right (Alt+B/F) |
| ⌥⌫ | Ctrl+W | delete word |
| ⌘← / ⌘→ | Home / End | line start/end — *not* Ctrl+A/E, because Ctrl+A is the usual tmux prefix |
| ⌘⌫ | Ctrl+U | delete to line start |
| ⌘+ / ⌘= / ⌘− / ⌘0 | — | font zoom in / out / reset (per session); matches the typed character, so ⌘⇧0 works as `=` on Nordic layouts |
| drag & drop files | shell-quoted paths | screenshots, PDFs… straight into a prompt |

Option stays a **character key** (Nordic layouts need it for `{ } [ ] | \ @ $`), so Claude's Option+letter shortcuts (⌥P/⌥T/⌥O) are off; SwiftTerm's ⌘⌥O toggles Option-as-Meta if you want them temporarily. Vim editing is Claude Code's own (`/config` → Editor mode).

## Look

Gruvbox dark on `#1d2021`, kitty's "Gruvbox Dark" 16-colour palette, Iosevka NFM 11, 80 % × 50 % of the screen anchored 40 px below the top (leaves a SketchyBar visible), 2 px frame — orange when focused, dim when not. All in `terminal.json`:

```json
{ "command": ["/bin/zsh", "-lc", "~/.config/kajo/terminal.sh"],
  "width": 0.8, "height": 0.5, "topGap": 40,
  "font": "Iosevka NFM", "fontSize": 11, "borderWidth": 2, "pinToSpace": false }
```

## Feeding it from outside

`kajo://terminal/send?text=…[&enter=1][&show=1]` types text into whatever runs inside (URL-encode it); `kajo://terminal/paste` does the same with the clipboard. Both work headless — handy for Raycast scripts that hand a prompt to Claude Code.

## "Is Claude done?" dots in SketchyBar

Not part of Kajo, but built for this terminal: two SketchyBar items (`claude_personal`, `claude_work`) coloured by Claude Code **hooks** — yellow while working, green when it stopped and waits for you, orange when it needs attention, grey when idle. `plugins/claude_state.sh <personal|work> <busy|done|attention|idle>` is called from `UserPromptSubmit` / `Stop` / `Notification` / `SessionEnd` hooks in each Claude config dir (`~/.claude` and `~/.claude-work`). Hooks load at session start. Clicking a dot summons the terminal.

## Hotkey

Kajo has no global-hotkey code of its own (by design — Raycast/Karabiner/skhd do that better). Bind `raycast-scripts/kajo-terminal.sh` (`open -g "kajo://terminal"`) to a key, e.g. ⌃⌥⇧'.
