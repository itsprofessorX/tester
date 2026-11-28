<div align="center">

# MediaDown 2.0

### Your Media Space — Fast, Minimal, AMOLED Android Media Downloader

A modern, privacy-first Android media downloader built with **Kotlin** and **Jetpack Compose**, featuring a floating pill navigation bar, Smart Link Preview, multi-download queue manager, built-in Media Toolbox, and zero-bloat AMOLED design.

<p>
  <img src="https://img.shields.io/badge/Version-2.0-FF3B4A?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Platform-Android%2010%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white" />
  <img src="https://img.shields.io/badge/Kotlin-2.0-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white" />
  <img src="https://img.shields.io/badge/UI-Jetpack%20Compose-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white" />
</p>

<p>
  <a href="https://github.com/itsprofessorX/MediaDown">
    <img src="https://img.shields.io/github/stars/itsprofessorX/MediaDown?style=social" />
  </a>
  <a href="https://github.com/itsprofessorX/MediaDown/issues">
    <img src="https://img.shields.io/github/issues/itsprofessorX/MediaDown" />
  </a>
</p>

</div>

---

## ✨ What's New in 2.0

MediaDown 2.0 is a complete UI/UX and architecture upgrade designed to feel like a finished, everyday product:

- **Floating Pill Navigation & AMOLED Design** — 4-tab layout (**Home**, **Downloads**, **Library**, **Settings**) on pure `#000000` AMOLED black with `#141414` surfaces, `#FF3B4A` coral-red accents, cardless hairline lists, elastic spring transitions, and **Predictive Back Gesture** support (Android 13–17).
- **Compact One-Handed Home** — Thumb-friendly link dock at the bottom with **Paste**, **Clear**, **Preview**, and **Quick Download** controls, plus recent downloads right above.
- **Smart Link Preview & Quality Selector** — Inspects links before downloading to show thumbnail, title, creator, platform, media type (Video, Photo, Reel, Carousel), duration, caption (**1-Tap Copy**), and available quality/format options (`144p` to `4K`, Original, `MP4`, `WebM`, `MP3`, `M4A`) with estimated file sizes.
- **Carousel Slide Picker** — Preview multi-slide posts and select individual slides or all slides before downloading.
- **Single-Task Share Fix** — Uses `launchMode="singleTask"` so sharing consecutive links from Instagram or other apps reuses your existing MediaDown task instead of creating duplicate tasks in Android Recents.

---

## 🚀 Core Features

| Feature | Highlights |
| :--- | :--- |
| **Smart Link Preview** | Auto-detects platform & media type, shows thumbnail/creator/caption, 1-tap MP3 quick-save |
| **Advanced Download Manager** | Multi-item queue with **Pause**, **Resume**, **Cancel**, **Retry**, **Delete**, live speed & ETA |
| **Media Library & History** | Grid & List views, Photos / Videos / Audio / Favorites filters, search, sort, missing-file detection |
| **Media Toolbox** | Extract audio (`MP3`, `M4A`, `OPUS`, `WAV`), convert audio, trim clips, compress video, extract thumbnails |
| **Clipboard & Duplicate Detection** | Detects copied links on app open (local-only, never uploaded) and warns if a link was already saved |
| **Storage Dashboard** | Total files & storage used, breakdown by media type, temporary cache cleanup |
| **Personalization** | Pure AMOLED Black, Dark, Light & System themes, 5 accent presets, Dynamic Android colors, haptics, reduced motion, large text |
| **Privacy Center** | Local-only history, export history as JSON, clear history, clear login sessions & cookies, transparent permissions |
| **Notification Center** | Progress, completion (tap to open media), failure with 1-tap Retry, and per-type alert toggles |
| **Extras** | Smart file naming (`Platform_Date_Title`), download completion celebrations, and Android **Home Screen Widget** |

---

## 🌐 Supported Platforms

- **Instagram** — Public posts, Reels, carousels, and HD profile photos work without login; optional in-app login or `cookies.txt` for private posts, stories, highlights, and restricted carousels
- **YouTube** — Videos, Shorts, and audio extraction (`MP3` / `M4A`)
- **TikTok** · **X (Twitter)** · **Facebook** · **Reddit** · **Pinterest**

---

## 🛠️ Tech Stack

- **Language & UI:** Kotlin 2.0, Jetpack Compose, Material 3, Edge-to-Edge (`minSdk 29`, `targetSdk 34`)
- **Download Engine:** [`youtubedl-android`](https://github.com/yausername/youtubedl-android) (`yt-dlp` + `FFmpeg` `0.17.2`)
- **On-Device Media Processing:** `FFmpeg` (`libffmpeg.so`) + native Android `MediaExtractor` / `MediaMuxer` / `MediaMetadataRetriever`
- **Storage & Background:** Android `MediaStore`, Foreground Service (`dataSync`), `AppWidgetProvider`

---

## 💻 Build From Source

1. Clone the repository:
   ```bash
   git clone https://github.com/itsprofessorX/MediaDown.git
   ```
2. Open the project in **Android Studio** (JDK 17, Android SDK 34).
3. Build the debug APK:
   ```bash
   ./gradlew assembleDebug
   ```
4. Output APK location:
   ```text
   app/build/outputs/apk/debug/app-debug.apk
   ```

---

## ⚠️ Disclaimer

MediaDown is an independent open-source project and is not affiliated with, endorsed by, or sponsored by Instagram, Meta, YouTube, or any supported platform. Users are responsible for respecting copyright laws, privacy, and platform terms of service.

---

<div align="center">

### Made with ❤️ by [ProfessorX](https://github.com/itsprofessorX)

**MediaDown 2.0 — Your media space.**

</div>
