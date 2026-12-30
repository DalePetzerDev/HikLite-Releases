# HikLite — Releases

Installable APKs for **HikLite**, a fast, data-frugal Android client for a **Hikvision
DS-7216HGHI-M1** DVR over an **always-on VPN**. Direct ISAPI + RTSP — no Hik-Connect cloud
relay, no background streaming, no analytics.

> **This repository contains release binaries and install notes only. No source code lives
> here.** The source is maintained in a private repository.

## Download

- **Latest release:** [github.com/DalePetzerDev/HikLite-Releases/releases/latest](https://github.com/DalePetzerDev/HikLite-Releases/releases/latest)
- **All releases:** [github.com/DalePetzerDev/HikLite-Releases/releases](https://github.com/DalePetzerDev/HikLite-Releases/releases)

## Current build — v0.3.0

| | |
| --- | --- |
| File | `HikLite-0.3.0.apk` |
| Size | 56.09 MB (58,818,757 bytes) |
| SHA-256 | `5DC0D710B7FAA45C039DE25D28FEE4B868246CB188231FCDDC7E50113EB55281` |
| Package | `com.dale.hiklite` |
| Version | 0.3.0 (versionCode 17) |
| Android | 16+ (minSdk 36, targetSdk 36) · arm64-v8a |
| Build type | Release-signed, R8-optimized, libVLC playback engine |
| Signing certificate SHA-256 | `17723032be227243099ddf960c41c6fbdfb749133193da8b8f3737bbf539b318` |

### What's new in v0.1.1

- **Live view fixed:** v0.1.0's media engine (ExoPlayer/Media3) rejected Hikvision's SDP with
  `missing attribute fmtp` because Hikvision main-stream SDPs have no fmtp line and carry the
  H.264/H.265 parameter sets in-band. The playback engine is now **libVLC 3.7.8**, which
  plays Hikvision RTSP (H.264/H.265, RTSP over TCP, G.711 audio) out of the box.
- The APK is now ~56 MB (libVLC's native library) and ships **arm64-v8a only**. The update
  dialog always shows the download size before installing.
- Verified on the Android 16 emulator against a local RTSP server: Basic live (H.264), HD
  live (H.265), playback path, pause tearing down the RTSP session and resume re-opening it.

### What's new in v0.3.0

- **Pinch to zoom (live & playback):** pinch the video for 1×–5× zoom, drag to pan while
  zoomed (clamped to the picture); tap the `1.8× · reset` badge to go back to 1×. Zoom resets on
  camera/date change.
- **Swipe left/right to change camera:** in Live view swipe the picture to open the next /
  previous camera (keeps Basic/HD and full-screen state); the same swipe changes camera on the
  Playback screen.
- **Download footage:** new download button on Playback with presets **±30 s, ±1 min, ±5 min,
  ±10 min** or custom **From / To** times (HH:MM:SS, DVR clock, max 60 min). Downloads via
  Hikvision ISAPI `/ISAPI/ContentMgmt/download` (several firmware playbackURI forms tried) with
  a progress bar, saved to **Downloads/HikLite/** through MediaStore.
- **Faster HD start:** after the RTSP stream connects, HikLite asks the DVR for an immediate
  keyframe (`PUT /ISAPI/Streaming/channels/<id>/requestKeyFrame`, with one retry) so the main
  stream no longer waits ~10 s for the encoder's next GOP on firmware that supports it. The
  timing trace shows `requestKeyFrame` / `keyFrame … ok`.

### What's new in v0.2.6

- **Days cached with an empty timeline repair themselves:** a cached day with no recorded spans
  is no longer trusted — opening it re-fetches the recordings (so the timeline blocks come back
  and events become playable). Events already cached stay visible meanwhile.
- **Tapping an event never does nothing:** if no recording span matches the event (timeline not
  loaded yet / event outside known recordings), playback still starts around the logged event
  time (3 s before to at least 5 s after, minimum 60 s window) instead of silently ignoring the
  tap and leaving an old "End of recording" state on screen.

### What's new in v0.2.5

- **Event playback covers the whole event:** tapping an event (e.g. a Vehicle detection logged
  as 8 s) no longer plays a second and stops with "End of recording". The playback window is
  now taken from the recording that actually contains the event — 3 s pre-roll only when that
  recording runs into the event, and the window extends through every recording overlapping the
  event. If the DVR stops a stream early inside a continuously recorded window, the app
  automatically continues from the stopped point (or the next back-to-back clip), up to 4 times.

### What's new in v0.2.4

- **Events recognised on real-firmware log IDs:** Hikvision recorders log events like
  `log.hikvision.com/Alarm/motionStart/13` (channel appended to the type, often with an empty
  `localID`). v0.2.1–v0.2.3 only inspected the last path segment (the channel number), so a
  day that read thousands of log entries produced **zero** events. The parser now reads the full
  metaId path and takes the channel from the Local ID segment when needed.
- **Alarm-only log search:** events are fetched with `log.std-cgi.com/Alarm` (with automatic
  fallback to the full domain), leaving out the huge volume of operation/exception/info logs;
  request budget raised to 400 (~16,000 entries) / 80 passes.
- **Today scans the latest 2 hours first**, then the rest of the day, so recent events show
  immediately on very busy days.
- **Diagnostics:** Log types are grouped by normalised type and raw `sample` lines (channel,
  full metaId, localID, time, additionInformation) are always shown.
- Event cache version 3: days cached by earlier versions re-fetch their events automatically.

### What's new in v0.2.3

- **"Event search: uv1 was cancelled" and zero results fixed:** a superseded day/channel search
  kept running in the background and, when it finally noticed it was cancelled, overwrote the
  newer search's state with an internal cancellation message as an "error". Cancellation is no
  longer treated as an error, stale loads cannot touch newer state, and superseded searches stop
  at the next request.
- **Live results while searching:** events (Person / Vehicle / Motion counts and the list) now
  fill in as the DVR log is read, with "Searching DVR log… N entries" in the header.
- **Bounded day search:** at most 150 requests (~6,000 log entries) per day; beyond that partial
  results are shown with a note and retried next time instead of spinning forever.

### What's new in v0.2.2

- **Playback fixed:** tapping **Play** or **"Tap to play"** on a freshly opened Playback screen
  did nothing until a time was picked on the timeline or an event. Now Play starts at the latest
  already-recorded moment for today (or the start of the first recording on a past day).
- **Playback URL fallback:** clips from the DVR's recording search are cached together with the
  DVR-issued `playbackURI`; if the normal recording stream fails or ends immediately, HikLite
  retries once with that exact playbackURI for the clip on your host and credentials.
- **Double-tap full screen in live view:** double-tap the live picture to enter landscape full
  screen and double-tap again to leave it.
- **Playback straight from live view:** a history button in the live controls (and in the
  full-screen control bar) closes the live stream and opens Playback for the same camera.

### What's new in v0.2.1

- **Complete Person / Vehicle / Motion events:** the day's event fetch no longer stops early on
  Hikvision `logSearch` quirks. It keeps rolling a time cursor across the day until the tail is
  confirmed empty, handling silent result caps (device answers `OK` after only some entries),
  the ~2000-entry cap, and firmwares that ignore the result position. Overlapping pages are
  de-duplicated on metaId + time + localID + additionInformation + channel, so a person and a
  vehicle logged in the same second both appear.
- **Broader event formats:** target-specific log types (e.g. `humanStart`/`humanStop`,
  `vehicleAlarmStart`/`Stop`, `vmdStart`) are recognised and Person/Vehicle classification falls
  back to the log type when `additionInformation` is empty; more wording is classified
  (“human body”, “van”, “taxi”, “two-wheeled vehicle”…).
- **Old cached days refresh once:** days cached by earlier versions keep showing their data but
  their events are re-fetched on next open with the complete search; a partial fetch is never
  cached as complete. **Refresh day** still forces a re-fetch.
- **Better diagnostics:** Settings → Run diagnostics now reports the actual Event search
  result (events by Person/Vehicle/Motion, log entries read, passes and requests), the counts
  of each log `metaId` type, and raw samples with channel, type, localID, time and
  additionInformation — useful if your firmware uses a format not covered yet.

### What's new in v0.2.0

- **Multiple DVRs (recorders):** add as many Hikvision DVRs as you need (Home → **Recorders**
  → Add recorder, or Settings → Recorders). Give each a name; switch between them with
  one tap from the switcher chips on Home or from the Recorders list. Every recorder keeps its
  own channels, cached days/events, data meter and session state. Edit (rename, change address,
  credentials, channel count) or remove recorders with confirmation. An existing single-DVR
  install is migrated automatically on first start, keeping its settings and cache.
- **DVR credentials encrypted at rest:** all recorders (hosts, usernames, passwords) are stored
  as an AES-256-GCM encrypted blob with a key generated in the **Android Keystore**
  (non-exportable, hardware-backed where available). Old plaintext preferences are migrated and
  deleted; cloud backup and device-to-device transfer are disabled explicitly.
- **Hardened in-app updater:** updates are downloaded only over HTTPS from GitHub hosts, with
  every redirect hop checked, modern TLS only, no HTTPS→HTTP downgrade, a 300 MB size cap,
  and the existing SHA-256 + signing-certificate + package/version checks.
- **Smaller security fixes:** secure `SecureRandom` Digest cnonce, validated DVR hostnames, no
  credential logging.

### What's new in v0.1.7

- **Instant live picture while HD starts:** opening a camera in HD now immediately shows the
  camera's **Basic sub stream as a full-size preview** (a short-lived player using the instant
  wall-tile recipe) with an "HD starting… Ns" badge, while the HD main stream opens in the
  background. As soon as the main stream's first frame arrives the preview is released and HD
  takes over with the LIVE badge. This hides the real DVR's ~10 s main-stream keyframe wait
  (the DVR only sends a new keyframe every ~10 s; RTSP clients joining mid-GOP stay black until
  then). If HD has no picture after 30 s the live view falls back to Basic and says so.
- **"LIVE" now means a picture is on screen:** the player only reports PLAYING on VLC's first
  video output (`Vout`), not when the RTSP stream merely connects, so the overlay/counter stays
  up until there is a real picture for Basic opens.
- **Timing trace updated:** Settings → Diagnostics → "Last stream start (timing)" now
  starts at the tap and includes the preview milestones and the HD attempt even after a fallback.

### What's new in v0.1.6

- **Single-camera view now uses the exact instant wall-tile recipe:** every stream start
  releases the previous player and creates a **fresh libVLC MediaPlayer**, attaches it to the
  video view and calls `play()` with the same options as the wall tiles (software decoding,
  RTSP over TCP, 300 ms cache, no clock jitter/sync). A persistent reused player was the last
  difference between the slow single-camera view and the instant tiles.
- **Built-in start-up timing:** the Connecting overlay shows elapsed seconds after 2 s, and
  **Settings → Diagnostics → Last stream start (timing)** shows the `+N ms` milestones
  (`open → MediaPlayer created → attachView → play() → Opening → Playing
  → Vout`) so a slow start can be pinned on the app, the RTSP handshake or the DVR's first
  video frame.

### What's new in v0.1.5

- **Single-camera black-screen delay fixed:** the single player no longer switches back to a
  dark "Buffering…" overlay after VLC has started playing (VLC emits Playing, then Buffering
  0–100 %, then Vout), and it now starts the stream only after the video view is attached and
  laid out — the same sequence the instant-starting wall tiles use.
- **Lower live latency:** `clock-jitter=0` / `clock-synchro=0` stop lag building up during live
  viewing, and the network cache dropped from 400 ms to 300 ms.

### What's new in v0.1.4

- **Full screen without the pause:** the live screen now uses a single video view that is never
  detached when toggling full screen, so the stream keeps running (no black screen ending in
  "Paused" that needed a manual resume). A truly ended stream now says "Stream ended — tap to
  reconnect".
- **Instant single-camera start:** the single player now software-decodes like the live-wall
  tiles (MediaCodec hardware-decoder start-up stalled for seconds on the phone), so opening one
  camera is as fast as the wall tiles; default frame dropping/skipping restored to avoid latency
  build-up.

### What's new in v0.1.3

- **True edge-to-edge fill for any stream shape:** VLC's display aspect ratio is now forced to
  the container's measured aspect ratio, so portrait / rotated / 4:3 DVR streams fill the inline
  16:9 section, landscape full screen and every live-wall tile (no more narrow picture with
  black bars beside it).
- **Faster live start on the LAN:** playback now starts only after the video surface is
  attached, the network cache is cut from 1000 ms to 400 ms, and the shared libVLC engine is
  pre-warmed off the main thread when the app starts.

### What's new in v0.1.2

- **Camera picture fills its section** (`SURFACE_FILL`): no letterboxing, no square tiles — the
  video stretches edge-to-edge in the inline 16:9 box, the live wall tiles and full screen.
- **Full screen:** a button on the camera picture switches live view to landscape immersive full
  screen with thin overlays (exit, Basic/HD, play/pause); Back leaves full screen first.
- **Wi-Fi detection fixed:** meteredness and the Wi-Fi / Mobile data label now follow the active
  network (and the VPN's underlying transport) instead of misreading an idle cellular network as
  "Mobile data" while on Wi-Fi.
- **One-tap live wall:** the **View all cameras** button on the home screen opens a 2-column grid
  of every **online** camera (DVR inputs reporting `NO VIDEO` are excluded) using Basic sub
  streams. Tap a tile to open that camera full-size. Tiles stop when the app is backgrounded, only
  visible rows hold streams, the wall shows its own data total, and on mobile data with Data saver
  on it asks first with a data estimate.

### Install

**On a phone**

1. Open the [latest release page](https://github.com/DalePetzerDev/HikLite-Releases/releases/latest) on an Android 16+ device.
2. Download `HikLite-0.3.0.apk` (or the latest version offered).
3. Allow installation from that source when Android asks, then open the app.
4. Enter the DVR's LAN address (e.g. `192.168.0.4`), username and password, tap **Test**, then **Save & start**.

**With adb**

```powershell
adb install -r HikLite-0.3.0.apk
```

Verify the download:

```powershell
Get-FileHash .\HikLite-0.3.0.apk -Algorithm SHA256
```

The hash should match the SHA-256 above.

## In-app updates + update notification

HikLite checks this repository for a newer release **in the background (hourly via a
WorkManager periodic worker)** and **every time you open the app**. A newer release shows an
**Update available** dialog with the version and release notes — **Update now** and
**Later** — and posts **one push notification** on the **App updates** channel for that
release version, even if the app has not been opened since the release went live.

- **One notification per newer version:** the alert is posted at most once for a given
  version (persisted dedupe shared by the in-app check and the background worker). Reopening
  the app for the same version never repeats it; a later release notifies once again, and a
  stale alert is removed once the app is current.
- **Tapping the notification** opens HikLite and immediately shows the update prompt.
- **Later** hides that version's prompt for the current session only; the next app open asks
  again (always at most one notification per version).
- **Update now** asks Android once for *Install unknown apps* permission, downloads the APK
  from GitHub with progress, verifies it, and launches Android's package installer. The dialog shows the download size first (v0.1.1 is about 56 MB). The
  install runs **in place** and keeps your DVR connection, settings and cached timelines.
- **Verification before install:** SHA-256 compared with GitHub's asset digest when provided;
  the signing certificate must match the installed app's certificate; the package must be
  `com.dale.hiklite` and the version code must be higher than the installed one. A failed
  check, download or install leaves the installed app untouched and offers **Try again**.
- The **Settings → App updates → Check for updates now** button is an optional manual check.

## What the app does

- **Live view** — Basic (DVR sub stream, tiny) by default on mobile data; HD (main stream)
  on Wi-Fi or after a confirmation showing the data cost. The picture fills its section and can
  be switched to landscape full screen.
- **Live wall** — one tap on **View all cameras** shows every online camera at once in a
  2-column grid of Basic sub-stream tiles; tap a tile to open that camera.
- **Playback** — 24-hour timeline per channel and day with recorded spans and a playhead;
  10 s skips, previous/next event, date and channel pickers.
- **Person / Vehicle / Motion search** — reads the DVR's own motion log (Motion Detection
  2.0 on the DS-7216HGHI-M1), with filter chips, counts and tap-to-play from 3 seconds
  before the event.
- **Multiple recorders** — several DVRs side by side, each with its own channels, cache and
  data meter; one-tap switcher on Home; passwords stored encrypted on the phone (Android Keystore).
- **Data saver** — VPN-aware metered detection; streams stop when the player is left, the app
  is backgrounded, or the screen locks; pause closes the RTSP session (zero bytes); past days
  are cached on the phone; a session data meter is shown on screen.
- **Stream-slot hygiene** — one stream at a time, a fresh player per stream (released on
  stop/pause, like the wall tiles), a short gap
  before each new session so the DVR releases its stream slot, RTP over TCP, and no automatic
  retry loops.
- **Diagnostics** — **Settings → Run diagnostics** checks the active recorder read-only and shows device
  info, DVR clock, up to 16 channels, main/sub stream codecs and bitrates, today's recording
  spans, and raw event-log samples.

## DVR settings worth checking

1. **Stream Encryption: OFF** — DVR web UI → Configuration → Network → Platform Access →
   Stream Encryption. If enabled, RTSP payload is encrypted and third-party players cannot
   decode it.
2. **Sub stream codec: H.264** (recommended) — DVR web UI → Configuration → Video/Audio →
   Video → Sub Stream. The main stream can stay H.265.
3. **Motion Detection 2.0** (human/vehicle classification) enabled on the channels you want
   to search by Person or Vehicle.
4. The DVR must be reachable at its **LAN IP** through the always-on VPN.

## Permissions and privacy

- `INTERNET`, `ACCESS_NETWORK_STATE` — ISAPI/RTSP to your DVR, GitHub release check.
- `POST_NOTIFICATIONS` — the single "update available" alert.
- `REQUEST_INSTALL_PACKAGES` — used only for the in-place self-update.

No analytics, no ads, no accounts, no Hik-Connect cloud, and no streaming in the background.
DVR credentials (all recorders) are stored only in the app's private storage, encrypted with an
Android Keystore AES-256-GCM key; backups and device transfer are disabled. GitHub updates are
HTTPS-only. Traffic to the DVR itself (ISAPI HTTP Digest + RTSP) is cleartext by Hikvision design
and is protected by your always-on VPN.

## Troubleshooting

| Symptom | Likely cause / fix |
|---|---|
| `Login failed (401)` | Wrong DVR username/password (HTTP Digest auth). |
| `Cannot reach the DVR` | VPN not connected, wrong LAN IP, or DVR offline. |
| `453` / bandwidth limit | The DVR's outgoing stream budget is full — close other viewers (Hik-Connect app, iVMS-4200, browser) and wait a few seconds. |
| Streams connect but picture is scrambled / undecodable | Stream Encryption is on, or the codec is unsupported — set the sub stream to H.264. |
| Event list empty on a day with motion | The firmware logs a different event format — run **Settings → Run diagnostics** and check the **Event log** lines. |
| Playback says 404 at a time | That time is in a recording gap; tap a cyan span on the timeline. |
| Browser-downloaded APK blocked by Play Protect | Install with `adb install -r HikLite-0.3.0.apk`, or temporarily turn off Play Protect scanning, install, then turn it back on. |
