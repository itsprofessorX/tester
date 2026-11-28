<img src="docs/assets/logo.png" width="48" height="48" align="center" alt="MediaDown Logo"/> MediaDown 2.0
Your Media Space. Download. Manage. Create.

A modern, privacy-first Android media downloader built with Kotlin 2.0 and Jetpack Compose.

Fast, minimal, and designed with a pure AMOLED interface. Preview links, select quality, manage download queues, organize your library, and process media — all in one place.

<p align="center">
<a href="https://itsprofessorX.github.io/MediaDown/">Website</a> ·
<a href="#-features">Features</a> ·
<a href="#-screenshots">Screenshots</a> ·
<a href="#-build-from-source">Build</a> ·
<a href="#-privacy--security">Privacy</a>
</p>

📱 About MediaDown

MediaDown is an all-in-one Android media downloader designed to make saving and managing online media simple.

Version 2.0 introduces a redesigned AMOLED interface, floating pill navigation, smarter link previews, a multi-download queue manager, and an integrated Media Toolbox.

One app. Your entire media space.

✨ What's New in 2.0
AMOLED Interface: Pure #000000 black backgrounds, #141414 dark surfaces, and coral-red (#FF3B4A) accents.
Floating Pill Navigation: Four destinations — Home, Downloads, Library, and Settings.
Smart Link Preview: Preview media information, thumbnails, captions, and formats.
Quality Selection: Choose video resolutions from 144p to 4K and available audio formats.
Carousel Picker: Preview individual slides and select specific media.
Improved Download Manager: Pause, resume, retry, cancel, and delete downloads.
Media Toolbox: Audio extraction, format conversion, trimming, compression, and thumbnail capture.
Single-Task Sharing: Handle consecutive shared links without creating duplicate recent tasks.
📸 Screenshots

<p align="center">
<img src="docs/assets/screenshots/home.png" width="220" alt="MediaDown Home Screen"/>
&nbsp;&nbsp;
<img src="docs/assets/screenshots/downloads.png" width="220" alt="MediaDown Downloads Screen"/>
</p>

<p align="center">
<img src="docs/assets/screenshots/library.png" width="220" alt="MediaDown Library Screen"/>
&nbsp;&nbsp;
<img src="docs/assets/screenshots/settings.png" width="220" alt="MediaDown Settings Screen"/>
</p>

<p align="center">
<sub>Home · Downloads · Library · Settings</sub>
</p>

🚀 Features
🏠 1. Smart Home
Minimal, thumb-friendly interface.
Floating pill bottom navigation.
Smart clipboard detection (processed locally).
One-tap paste and clear controls.
Quick preview and download actions.
Recent downloads overview.
🔗 2. Smart Link Preview

Inspect links before downloading:

Automatic platform detection.
Media title and creator information.
Thumbnail preview, duration, and media type.
Caption preview with one-tap copy.
Available resolutions and formats.
Estimated file sizes.
Quick MP3 audio extraction.
Media	Supported Formats / Quality
Video	MP4, WebM
Audio	MP3, M4A, OPUS, WAV
Video Quality	144p–4K, Original (when available)
Images	Original quality
⬇️ 3. Advanced Download Manager
Multi-download queue.
Pause, resume, cancel, retry, and delete.
Real-time download progress and speed.
Estimated time remaining (ETA).
Completion and failure notifications.
Automatic file naming.
🖼️ 4. Media Library
Grid and list layouts.
Photos, videos, audio, and favorites filters.
Search and sorting.
Newest, Oldest, Name A–Z, and Largest sorting.
Media thumbnails and missing-file detection.
Open, share, and delete saved media.
🛠️ 5. Media Toolbox
Tool	Description
Audio Extractor	Extract MP3, M4A, OPUS, and WAV from video
Audio Converter	Convert supported audio formats
Video & Audio Trimmer	Trim using MediaExtractor, MediaMuxer, and FFmpeg
Video Compressor	Reduce video file sizes
Thumbnail Extractor	Save video frames as JPG images
📦 6. Storage Dashboard
Total downloaded files and storage usage.
Media-type breakdown.
Temporary cache cleanup.
🎨 7. Personalization
AMOLED Black, Dark, Light, and System themes.
Five accent color presets.
Android Dynamic Colors.
Haptic feedback.
Reduced-motion and large-text controls.
🔐 8. Privacy Center
Local-only download history.
Export history as JSON.
Clear history anytime.
Clear login sessions and cookies.
Transparent permission handling.
On-device clipboard processing.
🔔 9. Notification Center
Download progress notifications.
Completion and failure notifications.
Open downloaded media directly.
One-tap retry on failure.
Notification preference controls.
📱 10. Additional Highlights
Smart file naming (Platform_Date_Title).
Duplicate-link detection.
Download completion celebrations.
Single-task share handling (singleTask).
Android Predictive Back Gesture support.
🌐 Supported Platforms
Platform	Supported Media
Instagram	Public posts, Reels, carousels, profile photos; optional login for supported private content
YouTube	Videos, Shorts, audio extraction
TikTok	Supported public media
X (Twitter)	Supported public media
Facebook	Supported public media
Reddit	Supported media
Pinterest	Supported media
Note: Availability depends on source accessibility and extractor compatibility. Never use authentication to bypass access controls or download content without permission.
🧰 Tech Stack
Component	Technology
Language	Kotlin 2.0
UI Framework	Jetpack Compose + Material 3
Download Engine	youtubedl-android (yt-dlp 0.17.2)
Media Processing	FFmpeg 0.17.2, MediaExtractor, MediaMuxer, MediaMetadataRetriever
Storage	Android MediaStore
Background Work	Foreground Service (dataSync)
Minimum Android	Android 10 (API 29)
📋 Requirements
Android Studio (latest stable)
JDK 17
Android SDK 34
Android 10 (API 29) or higher
💻 Build From Source

1. Clone the repository

bash
git clone https://github.com/itsprofessorX/MediaDown.git


2. Open in Android Studio

Open the cloned MediaDown directory and allow Gradle to sync.

3. Build the debug APK

bash
./gradlew assembleDebug


4. Locate the APK

text
app/build/outputs/apk/debug/app-debug.apk


5. Install using ADB

bash
adb install -r app/build/outputs/apk/debug/app-debug.apk

📁 Project Structure
text
MediaDown/
├── app/
│   ├── src/main/
│   │   ├── java/com/professorx/mediadl/
│   │   ├── res/
│   │   └── AndroidManifest.xml
│   └── build.gradle.kts
├── docs/
│   ├── index.html
│   ├── style.css
│   ├── script.js
│   └── assets/
│       ├── logo.png
│       └── screenshots/
│           ├── home.png
│           ├── downloads.png
│           ├── library.png
│           └── settings.png
├── build.gradle.kts
├── settings.gradle.kts
├── gradle.properties
└── README.md

🔒 Privacy & Security
Download history remains on your device.
Clipboard links are inspected locally.
Optional login sessions and cookies can be cleared anytime.
Media files are saved using standard Android MediaStore APIs.
⚠️ Disclaimer

MediaDown is an independent open-source project and is not affiliated with, endorsed by, or sponsored by Instagram, Meta, YouTube, TikTok, X, Facebook, Reddit, Pinterest, or any other supported platform.

Users are responsible for respecting copyright laws, obtaining permission before downloading protected content, and following platform terms of service.

🤝 Contributing
Fork this repository.
Create a feature branch:
bash
git checkout -b feature/my-feature

Commit your changes and test on a device.
Open a Pull Request. Include screenshots for UI changes.
🐛 Bug Reports & Feature Requests
Report a Bug
Request a Feature

Please include your device model, Android version, app version, and relevant logs. Remove personal information and cookies before sharing.

⭐ Support the Project

If you find MediaDown useful, consider giving the repository a ⭐ star!

<p align="center">
<a href="https://github.com/itsprofessorX/MediaDown">
<img src="app/src/main/res/drawable/ic_launcher_background.xml" width="90" alt="MediaDown App Icon"/>
</a>
</p>

<p align="center">
<b>Made with ❤️ by <a href="https://github.com/itsprofessorX">ProfessorX</a></b>
<br/>
MediaDown 2.0 — Your media space. Your control. Your experience.
<br/><br/>
<a href="https://github.com/itsprofessorX/MediaDown">GitHub Repository</a> ·
<a href="https://itsprofessorX.github.io/MediaDown/">Official Website</a>
</p>
