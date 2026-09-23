# Troubleshooting

## My changes don't show up after `make build`

Two app copies exist: the repo build and `/Applications/Kajo.app`. **Only the latter is live** (the URL scheme and any LaunchAgent point there). Run `make install`, then restart the app:

```sh
make install && killall Kajo; open -a /Applications/Kajo.app
```

## Panel feels sluggish / clipboard items appear twice

A stray **`Kajo Dev`** instance is probably running alongside the daily driver — it double-polls the pasteboard and double-renders. Quit it (and note macOS "reopen apps at login" can resurrect it; delete the dev bundle if you're not testing). Probing `kajodev://` URLs also relaunches it.

## Permission prompts keep coming back after rebuilds

You're ad-hoc signing (`SIGN_ID := -`). macOS ties TCC grants to the signing identity, so every rebuild looks like a new app. Create a stable self-signed code-signing cert matching the Makefile's `SIGN_ID` — see [[Installation]].

Changing the **bundle id** also resets all TCC grants, even with stable signing.

## A tab says "No config"

That tab needs its JSON file in `~/.config/kajo/` — see [[Configuration]]. Config is read **at launch**, so restart Kajo after creating/editing files.

## UniFi tab: login fails or shows 401

- Use a **local controller account**, not your Ubiquiti SSO login.
- Kajo reads `stat/health`; some accounts can log in but get 401 on other endpoints — that's fine, health is all it needs.
- Self-signed controller HTTPS is accepted by design (the app allows arbitrary loads + trusts the controller's cert), so no CA setup is needed.

## Volume slider reads 0 for my Bluetooth device / DAC

Many outputs expose no main-element volume — it lives on channels 1/2. Kajo's getter averages the channels as a fallback; if you still see 0 on some exotic device, that's the place to look (`SoundModel` in `Sources/Sound.swift`).

## Wi-Fi scan shows nothing

CoreWLAN scanning requires the **Location** permission — approve the prompt (or grant it in System Settings → Privacy & Security → Location Services). Scans are throttled to 25 s; the ⟳ button forces a rescan.

## Now Playing is empty

- Approve **Automation → Spotify** when prompted.
- **`-1743 Not authorised` with NO prompt, for every app** (also `osascript` from a terminal): Spotify has updated itself while running. tccd then refuses to attribute the target (`/usr/bin/log show --predicate 'process == "tccd"'` says `unable to create attribution chain`) because the running binary no longer matches the bundle on disk. Two ways it shows up: a staged update in `~/Library/Application Support/Spotify/PersistentCache/Update/temp/Spotify.app` (two bundles, same id), or an already-applied one — `lsappinfo info -only version com.spotify.client` reports an older version than `/Applications/Spotify.app/Contents/Info.plist`, and the bundle's mtimes read `1 Jan 1980` (written from an archive). Either way the fix is to quit and relaunch Spotify. Since v0.28.3 the tab detects this (the AppleScript returns `ERR-1743` while Spotify is running) and swaps the controls for a notice with a **Restart Spotify** button; track, time and progress keep working meanwhile from Spotify's playback notification.
- macOS no longer exposes system-wide MediaRemote to third parties, so the tab drives Spotify specifically via AppleScript. Other players aren't picked up.

## Upcoming events list is empty

Calendar access is the full-access EventKit prompt — if you dismissed it, grant it in System Settings → Privacy & Security → Calendars.

## The menu-bar icon is missing

`config.json` has `"menuBarIcon": false`, or the app isn't running. Check with `pgrep -x Kajo`; any `open "kajo://tab/..."` launches it on demand.

## Clipboard history stores something it shouldn't have

Password managers that mark copies as concealed (`org.nspasteboard.ConcealedType`) get the in-memory secret lane; apps that mark copies transient are skipped entirely. An app that does **neither** is stored like normal text — delete the row via its context menu. Secrets are never written to disk; normal history lives at `~/.config/kajo/clipboard/`.

## Hours tab shows "hours.json was unreadable — moved to hours.json.corrupt-…"

The log failed to decode (truncated write, manual edit gone wrong). Kajo set the file aside instead of starting an empty log over it. Inspect `~/.config/kajo/hours.json.corrupt-<ts>`, fix the JSON, and move it back to `hours.json` (Kajo now writes atomically, so this should be rare).

## Hours day header shows a ⚠

One or more Severa rows uploaded from that day no longer match the log (the nest was re-assigned, moved or deleted after upload). Kajo won't touch those rows — hover the ⚠ for which ones, correct them in Severa, then choose **Forget** from the ⚠ menu.

## Debugging the URL pipeline

The URL-cleaner logic can be exercised without the UI (the old `/tmp/kajo.log` debug trace is gone — it grew unbounded and was world-readable):

```sh
/Applications/Kajo.app/Contents/MacOS/Kajo --clean-url "<url>"
```
