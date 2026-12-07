# Pitwall

A free, unofficial Formula 1 companion for Android: schedule, results, standings,
live timing, three home-screen widgets, and session reminders.

> Pitwall is not associated with Formula 1, the FIA, or any team. Data comes from
> public, unofficial sources.

## What it does

- **Season calendar that updates itself.** The app resolves the season at runtime
  (Jolpica first, OpenF1 as a bridge) and never hardcodes a calendar. The 2027
  schedule already appears from OpenF1 even though Jolpica has not published it
  yet; once Jolpica catches up, the app silently upgrades and drops the
  "provisional" badge.
- **Original vs local time.** Every session is shown in circuit-local time
  ("original") and in your device's time zone.
- **Live timing.** Positions, gaps/intervals, laps, tyre compound and live tyre
  age, race-control messages and weather — using F1's public live-timing feed.
  Outside a session the same screen shows the last session's final snapshot as a
  clearly-labelled replay.
- **Results, race points, driver and constructor standings** from Jolpica.
- **Three home-screen widgets**: Next race, Championship, Live race.
- **Notifications**: race-week heads-up, race-day reminder, and a configurable
  heads-up (5/10/15/30 min) before every session.

## Requirements

- Android 8.0+ (minSdk 26)
- No account, no API key, no backend

## Build

The repository ships with a Gradle wrapper. A JDK 21 and an Android SDK with
`platforms;android-36` and `build-tools;36.0.0` are required.

```bash
export JAVA_HOME=/path/to/jdk-21
export ANDROID_HOME=/path/to/android-sdk
./gradlew :app:assembleDebug
./gradlew :app:testDebugUnitTest
```

`local.properties` must point at your SDK (`sdk.dir=...`). Use a path without
spaces if your tooling struggles with them.

The debug APK is written to `app/build/outputs/apk/debug/app-debug.apk`.

## Install and add widgets

1. `adb install -r app/build/outputs/apk/debug/app-debug.apk`, or copy the APK to
   the phone and open it (allow install from unknown sources).
2. Open Pitwall once so the calendar and standings sync.
3. Long-press the home screen → Widgets → Pitwall, then drag:
   - **Next race** (2×2 / 4×2): countdown, circuit and local start time.
   - **Championship** (4×2): top five drivers with points.
   - **Live race** (4×2): during a session, top five with gap and tyre age;
     otherwise the next race.
4. Widgets refresh every 15 minutes, and immediately when you open the app.

## Notifications

- Enable notification permission on first launch.
- Settings → Notifications controls the lead time and per-session toggles.
- Android 14+ requires "Alarms & reminders" access for on-time reminders; the
  settings screen links straight to it. Without it the app falls back to inexact
  alarms plus a 15-minute safety-net check.

## Data sources

| Purpose | Source | Notes |
|---|---|---|
| Calendar, results, qualifying, sprint, standings | [Jolpica](https://api.jolpi.ca/ergast/f1/) | Free, Ergast-compatible, no key |
| Future calendars (2027+) and circuit offsets | [OpenF1](https://api.openf1.org/) | Free historical tier, no key; CC BY-NC-SA 4.0 |
| Live timing | F1 public live-timing hub (`livetiming.formula1.com`) | Free, unauthenticated, **undocumented** |
| Live session descriptor | `livetiming.formula1.com/static/SessionInfo.json` | Free |

All sources are unofficial and can change or disappear without notice. See
`docs/DATA_SOURCES.md` for the exact endpoints, payload traps (sprints typed as
`Race`, negative GMT offsets) and failure behaviour.

## Project layout

```
app/src/main/java/dev/pitwall/
├─ core/            time, circuit zones, JSON cache
├─ data/model/      domain models (season, results, live state)
├─ data/remote/     Jolpica + OpenF1 clients and DTOs
├─ data/livetiming/ SignalR client, framing, gzip, topic reducer
├─ data/repo/       season resolver, standings, results
├─ notifications/   planner, alarms, channels, receivers
├─ ui/              Compose screens
└─ widget/          Glance widgets, snapshot store, worker
```

## Build status (verified 2026-12-07)

- `:app:assembleDebug` — PASS, 15 MB APK
- `:app:testDebugUnitTest` — PASS, 44/44 tests (including a real F1 live-timing feed test)
- `:app:lintDebug` — PASS, 0 errors
- A prebuilt debug APK is at `dist/Pitwall-0.1.1-debug.apk`
  (SHA-256 `c5deb14951138afb0314a549065b19623e9cfea9b8a827d8826d32efbf35993c`).

The workspace build uses `tools/build.sh`, which points at the in-repo toolchain
(`.toolchain/`) and `GRADLE_USER_HOME=.gradle-home`. Debug builds are signed with
the checked-in `debug.keystore` so they do not depend on a writable `$HOME`.

## Status / known limits

- Live timing only flows during a session; outside one the screen shows the last
  finalised snapshot.
- Widgets cannot tick per second. Countdowns refresh on the 15-minute work cycle;
  live widget data refreshes every 2–15 minutes in the background and ~10 s while
  the app is open.
- The 2027 calendar is *provisional* until Jolpica publishes it.
- `SCHEDULE_EXACT_ALARM` is declared (not `USE_EXACT_ALARM`) to stay within Play
  policy; Android may delay reminders if the user denies the special access.

## Licence

Personal, non-commercial project. OpenF1 data is licensed CC BY-NC-SA 4.0.
Formula 1 marks belong to Formula One Licensing B.V.
