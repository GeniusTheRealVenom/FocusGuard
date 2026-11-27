# FocusGuard

An Android app that blocks distracting YouTube channels, warns you before it closes YouTube,
and works out on its own what kind of channel something is.

Built with Kotlin + Jetpack Compose (Material 3). No accounts, no ads, no tracking.

---

## What it does

**1. Block any channel, three ways to name it**
Paste a channel URL (`youtube.com/@mkbhd`), a `@handle`, a `UC…` channel id, a video link, or
just the channel's name. FocusGuard resolves it to the real channel using YouTube's own
public RSS feed and channel pages, so the category it shows is YouTube's real category -
not a guess.

**2. It categorises the channel by itself**
Every channel gets one of FocusGuard's categories (Gaming, Music, Comedy, Education,
Science & Tech, News, Sports, …) plus a **distraction score out of 100**. The score is built
from four signals:

| Signal | Weight |
|---|---|
| The built-in reference list of ~130 well known channels | Highest |
| YouTube's own channel category | High |
| Words in the channel name and description | Medium |
| Words in the last 15 video titles | Medium |

Productive words (*tutorial, explained, lecture, masterclass, crash course…*) push the score
down, binge-watching words (*gameplay, shorts, reaction, compilation, live, podcast…*) push it up.

**3. It marks distracting channels on its own and then asks you**
When you add a channel that scores as distracting, FocusGuard blocks it immediately and files
it under **"Needs your review"**. There you decide: **Keep blocked**, **Remove**, or
**Always allow**. If you keep ignoring the warning and watch it anyway twice, FocusGuard
suggests removing it.

**4. It warns you before blocking**
Nothing is closed silently. You get a full screen warning with a countdown (3–30 seconds,
your choice), the channel name and its category, and three options:

- **Block this channel** – closes YouTube immediately
- **Allow this channel for 30 min** – lets you watch, then asks again
- **Open FocusGuard** – to change your mind properly

Turning on *Block YouTube completely* in the Rules tab asks for confirmation first, and then
shows that same warning every time YouTube opens.

---

## Extra features

| Feature | What it does |
|---|---|
| **Focus sessions** | 15 / 25 / 50 / 90 minute timers that close YouTube outright. Strict – no warning, no override. |
| **Daily budget** | Give yourself N minutes of YouTube per day. When it runs out, YouTube closes. |
| **Schedule** | Block YouTube automatically between set hours on chosen days (e.g. 09:00–17:00 on weekdays). |
| **Strict mode** | No countdown and no escape hatch, anywhere. |
| **Keyword rules** | Block any video whose title contains words you choose (e.g. *gameplay*, *shorts*). |
| **Share to FocusGuard** | Share any YouTube video to FocusGuard – the channel is looked up, classified and saved in one tap. |
| **Statistics** | 7-day chart, per-category breakdown, blocked channel leaderboard, and every interruption in a log. |
| **PIN lock** | Require a PIN to open the app – good when strict mode is on. |
| **Backup** | Export your whole list as JSON and share it, or paste a backup back in. |
| **Notifications** | A quiet note when something got blocked. |

---

## Setup (2 minutes)

1. Install the APK (enable *Install unknown apps* for your file manager if Android asks).
2. Open FocusGuard → **Settings** → **Open accessibility settings**.
3. Find **FocusGuard Channel Blocker** and switch it **on**. Accept the warning dialog.
   *This is the only permission the app needs – the service is restricted to the YouTube
   package, so it never looks at any other app.*
4. Go to **Channels** → **Add a channel** → paste a URL or name → **Analyse** →
   **Mark as distracting and block**.
5. Open YouTube and watch the warning appear.

Optional but recommended: in **Settings**, paste a free [YouTube Data API v3](https://console.cloud.google.com/)
key. FocusGuard works without it, but lookups of channels by plain name are much more
accurate with it.

---

## How the blocking actually works

FocusGuard uses an **AccessibilityService** scoped to `com.google.android.youtube`:

1. When YouTube is on screen, the service reads the on-screen view tree.
2. It looks for the owner row (the channel name under the player) and matches it against
   your block list.
3. On a match it opens the warning screen and, when you confirm, presses back out of
   YouTube (falling back to the home screen if YouTube will not budge).

Everything is on-device. The only network traffic is the channel lookup when you add
something, which talks to `youtube.com` directly.

---

## Build it yourself

```bash
./gradlew :app:assembleRelease
# app/build/outputs/apk/release/app-release.apk
```

Requires JDK 17 and the Android SDK (compileSdk 35, build-tools 35.0.0).
The release keystore lives in `keystore/` with the passwords in `keystore.properties` -
replace both before publishing anything real.

---

## Project layout

```
app/src/main/kotlin/com/focusguard/app/
├── classify/        Channel lookup (YouTubeResolver), reference list, scoring
├── data/            SQLite schema, repository, preferences, models
├── service/         Accessibility guard, shared guard state, notifications
├── ui/              Compose screens + view model
├── BlockActivity.kt The warning screen
├── MainActivity.kt  Navigation shell
└── ShareActivity.kt "Share to FocusGuard" handler
```

## Notes and limits

* Time figures are **estimates** based on how long a video is on screen, not exact playback
  telemetry.
* Channel detection relies on YouTube's accessibility tree. If YouTube changes its layout,
  detection may need an update - the owner-row lookup has a text-matching fallback.
* "Saved time" in the statistics assumes about 8 minutes per blocked attempt.
* FocusGuard is a wellbeing tool, not a parental control. It cannot block YouTube in a
  browser or on another device.
  
