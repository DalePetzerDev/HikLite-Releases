# HikLite — Releases

Installable APKs for **HikLite**, a fast, data-frugal Android client for a **Hikvision
DS-7216HGHI-M1** DVR over an **always-on VPN**. Direct ISAPI + RTSP — no Hik-Connect cloud
relay, no background streaming, no analytics.

> **This repository contains release binaries and install notes only. No source code lives
> here.** The source is maintained in a private repository.

## Download

- **Latest release:** [github.com/DalePetzerDev/HikLite-Releases/releases/latest](https://github.com/DalePetzerDev/HikLite-Releases/releases/latest)
- **All releases:** [github.com/DalePetzerDev/HikLite-Releases/releases](https://github.com/DalePetzerDev/HikLite-Releases/releases)

## Current build — v0.1.0

| | |
| --- | --- |
| File | `HikLite-0.1.0.apk` |
| Size | 4.06 MB (4,254,651 bytes) |
| SHA-256 | `33A31231CC5EFA4F341DDEA587F1B0BC4BC09CF636A3E48EF33499B23795D99E` |
| Package | `com.dale.hiklite` |
| Version | 0.1.0 (versionCode 2) |
| Android | 16+ (minSdk 36, targetSdk 36) |
| Build type | Release-signed, R8-optimized |
| Signing certificate SHA-256 | `17723032be227243099ddf960c41c6fbdfb749133193da8b8f3737bbf539b318` |

### Install

**On a phone**

1. Open the [latest release page](https://github.com/DalePetzerDev/HikLite-Releases/releases/latest) on an Android 16+ device.
2. Download `HikLite-0.1.0.apk` (or the latest version offered).
3. Allow installation from that source when Android asks, then open the app.
4. Enter the DVR's LAN address (e.g. `192.168.0.4`), username and password, tap **Test**, then **Save & start**.

**With adb**

```powershell
adb install -r HikLite-0.1.0.apk
```

Verify the download:

```powershell
Get-FileHash .\HikLite-0.1.0.apk -Algorithm SHA256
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
  from GitHub with progress, verifies it, and launches Android's package installer. The
  install runs **in place** and keeps your DVR connection, settings and cached timelines.
- **Verification before install:** SHA-256 compared with GitHub's asset digest when provided;
  the signing certificate must match the installed app's certificate; the package must be
  `com.dale.hiklite` and the version code must be higher than the installed one. A failed
  check, download or install leaves the installed app untouched and offers **Try again**.
- The **Settings → App updates → Check for updates now** button is an optional manual check.

## What the app does

- **Live view** — Basic (DVR sub stream, tiny) by default on mobile data; HD (main stream)
  on Wi-Fi or after a confirmation showing the data cost.
- **Playback** — 24-hour timeline per channel and day with recorded spans and a playhead;
  10 s skips, previous/next event, date and channel pickers.
- **Person / Vehicle / Motion search** — reads the DVR's own motion log (Motion Detection
  2.0 on the DS-7216HGHI-M1), with filter chips, counts and tap-to-play from 3 seconds
  before the event.
- **Data saver** — VPN-aware metered detection; streams stop when the player is left, the app
  is backgrounded, or the screen locks; pause closes the RTSP session (zero bytes); past days
  are cached on the phone; a session data meter is shown on screen.
- **Stream-slot hygiene** — a single reusable player, one RTSP session at a time, a short gap
  before each new session so the DVR releases its stream slot, RTP over TCP, and no automatic
  retry loops.
- **Diagnostics** — **Settings → Run diagnostics** checks the DVR read-only and shows device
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
DVR credentials are stored only in the app's private storage on the phone.

## Troubleshooting

| Symptom | Likely cause / fix |
|---|---|
| `Login failed (401)` | Wrong DVR username/password (HTTP Digest auth). |
| `Cannot reach the DVR` | VPN not connected, wrong LAN IP, or DVR offline. |
| `453` / bandwidth limit | The DVR's outgoing stream budget is full — close other viewers (Hik-Connect app, iVMS-4200, browser) and wait a few seconds. |
| Streams connect but picture is scrambled / undecodable | Stream Encryption is on, or the codec is unsupported — set the sub stream to H.264. |
| Event list empty on a day with motion | The firmware logs a different event format — run **Settings → Run diagnostics** and check the **Event log** lines. |
| Playback says 404 at a time | That time is in a recording gap; tap a cyan span on the timeline. |
| Browser-downloaded APK blocked by Play Protect | Install with `adb install -r HikLite-0.1.0.apk`, or temporarily turn off Play Protect scanning, install, then turn it back on. |
