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

## spotifyd source

For `"musicSource": "spotifyd"` (setup in [[Tabs]] → Now Playing).

- **spotifyd ignores its config file.** On macOS it reads `~/Library/Application Support/spotifyd/spotifyd.conf`, not `~/.config/spotifyd/spotifyd.conf`. A hook that never runs, or the wrong device name, usually means the file is in the wrong place.
- **`spotifyd authenticate` fails or opens the wrong page.** Its OAuth callback listens on port 8000 by default; if something else already holds 8000 (a local LLM server, a dev server), run `spotifyd authenticate --oauth-port <free port>`. Kajo's own Spotify login uses 127.0.0.1:8899, which must match the redirect URI in your Spotify developer app exactly.
- **"Nothing playing" while music plays.** The hook isn't writing `~/.config/kajo/spotifyd-state.json`: check `on_song_change_hook` is an absolute path to an executable script, and that the script writes a temp file and `mv`s it (Kajo watches the directory; an in-place write may not fire the watcher).
- **"device … not found (is spotifyd running?)".** `spotifyDevice` doesn't match spotifyd's `device_name`, or the service is stopped (`brew services list`).
- **Music stops mid-song and doesn't come back** (spotifyd log: `Unable to load key, continuing without decryption … audio key response timeout` / `channel closed`, then symphonia "skipping junk", then `sessiondisconnected` → `sessionconnected`). librespot 0.8.0 plays the track undecrypted when the audio-key request times out; the decode error makes spotifyd rebuild the session. Real fix: librespot PR #1748 (retry the key, skip the track on failure) — unmerged as of Oct 2026, so it needs a custom spotifyd build. Kajo's safety net since 0.43.1: resume inside the same playlist/album context at the same position (0.43.4) and reapply your last chosen volume whenever spotifyd reconnects or restarts (0.43.5); caption *Resumed after a Spotify disconnect*. Since 0.45.0 it also arms when a track fails to *load* (`load` → `stop`/`unavailable` on a lossy link) and **retries** 10, 20, 40 s after the drop, then every 60 s for up to 10 min — nothing fires while the session is down, the reconnect fires at once. If no `sessionconnected` follows a disconnect within **3 min** (librespot closed the session but its Connect task never ended, so spotifyd's own reconnect loop never ran — seen 2026-11-02 on hotel Wi-Fi), Kajo kicks the LaunchAgent once (`launchctl kickstart -k`, caption *spotifyd stuck, restarted*; same 1-per-2-min / 5-per-hour limits as the watchdog) and the armed resume then brings playback back. Turn the resume off with `"spotifyAutoResume": false`.
- **"device … not found" after a commute, sleep or Wi-Fi switch, spotifyd alive at 0 % CPU.** librespot hung mid-login after the network change (log: DNS errors, then a stuck `login5` request) and never re-registered. Since 0.43.8 Kajo restarts it: on wake, a network change or *not found* it checks the device list twice 10 s apart, then runs `launchctl kickstart -k gui/$(id -u)/<spotifydLaunchLabel>` (spotifyd must run as a user LaunchAgent with KeepAlive; at most once per 2 min, 5 per hour) and shows *Restarted spotifyd (it lost its connection)*. Manual fix: the same command. `"spotifydLaunchLabel": ""` turns the watchdog off.
- **spotifyd doesn't follow a change of the macOS output device** (e.g. headphones connecting): released spotifyd (0.4.2) doesn't. Following the default output needs a spotifyd built with upstream PR #1431 until that lands in a release.
- **Playlists say *Reconnect Spotify*, or the menu says *Reconnect to edit playlists*.** The stored token predates the scopes a newer feature needs (playlist reading since 0.39, editing since 0.43). Press it and log in again; nothing else changes.
- **Search shows at most 10 of each type.** Spotify caps search at 10 results per type for development-mode apps (since February 2026); *Show all* only reveals the rest of those 10.
- **No real "remove from queue".** The Web API has no queue-delete call. Kajo hides the row and skips the track once when it starts; it may be audible for a split second and Spotify's own apps still list it.
- **No Liked Songs.** The play endpoint only accepts albums, artists and playlists as contexts, so Liked Songs can't be played as a list from Kajo.
- **A LAN speaker refuses the sign-in.** The *On your network* sign-in sends spotifyd's stored login as a credentials blob. Speakers whose zeroconf `getInfo` advertises `tokenType` `accesstoken` expect an OAuth access token instead and may refuse the blob; start them once from a Spotify app, after which they appear in the regular device list. *needs spotifyd login* means `~/Library/Caches/spotifyd/oauth/credentials.json` is missing: run `spotifyd authenticate`.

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
