<p align="center">
  <img src="docs/logo.svg" alt="VoiceReader logo" width="120" />
</p>

<h1 align="center">VoiceReader</h1>

<p align="center">
  <b>Private, on-device PDF and text-to-speech reader for Android.</b><br/>
  No cloud, no accounts, no tracking: your documents are read aloud by the phone's own speech engine, fully offline.
</p>

<p align="center">
  <a href="https://github.com/eliotlastdance00-art/cyber_tools/actions/workflows/ci.yml"><img src="https://github.com/eliotlastdance00-art/cyber_tools/actions/workflows/ci.yml/badge.svg" alt="CI" /></a>
  <img src="https://img.shields.io/badge/Flutter-3.47.9-02569B?logo=flutter&logoColor=white" alt="Flutter 3.47.9" />
  <img src="https://img.shields.io/badge/Dart-strict%20analysis-0175C2?logo=dart&logoColor=white" alt="Dart strict analysis" />
  <img src="https://img.shields.io/badge/state-Riverpod-5C6BC0" alt="Riverpod" />
  <img src="https://img.shields.io/badge/Android-SDK%2036%20%C2%B7%20min%2024-3DDC84?logo=android&logoColor=white" alt="Android SDK 36, min 24" />
  <img src="https://img.shields.io/badge/status-in%20development-orange" alt="Status: in development" />
</p>

<p align="center">
  <a href="#-what-it-will-do">Features</a> •
  <a href="#-status">Status</a> •
  <a href="#-architecture">Architecture</a> •
  <a href="#-build-and-test">Build</a> •
  <a href="#-install-on-a-phone">Install</a>
</p>

<p align="center">
  <img src="design/01_library_home.png" alt="Library screen design" width="200" />
  <img src="design/02_reader.png" alt="Reader screen design with sentence highlighting" width="200" />
  <img src="design/04_settings.png" alt="Settings screen design" width="200" />
</p>
<p align="center"><sub>Approved UI designs. The Library screen is being built now; the other screens follow the roadmap.</sub></p>

## 🎯 What it will do

| | Feature | |
|---|---|---|
| 📄 | **Import PDF, TXT and Markdown** | text is extracted on the device |
| 🔊 | **Read aloud offline** | uses Android's built-in text-to-speech voices |
| 🖍 | **Sentence highlighting** | the sentence being spoken is highlighted and followed |
| ⏯ | **Playback control** | pause, resume, skip, speed, pitch and voice selection |
| 🔒 | **Privacy by design** | no network calls, no accounts, no analytics |
| 🌍 | **Multilingual text** | sentence splitting handles English, Russian and Turkmen |

## 🚦 Status

Built phase by phase; **each phase ships as a pull request with green CI** before the next one starts. Full checklist: [docs/ROADMAP.md](docs/ROADMAP.md).

| Phase | Scope | Status |
|---|---|---|
| 0 | Scaffold, theme tokens, CI gate | ✅ Done |
| 0.1 | Installability: release builds, splash, `minSdk 24` | ✅ Done |
| 1 | Core domain: `Result<T>`, typed failures, sentence splitter (EN/RU/TK, 20+ tests) | ✅ Done |
| 2 | Data layer: drift database, document repository, PDF import | 🔨 In progress |
| 3 | Playback engine (TTS + highlight events) | 🗓 Planned |
| 4–5 | Library UI, Reader UI with highlighting | 🗓 Planned |
| 6–8 | Pro features, settings and voices, release prep | 🗓 Planned |

## 🏗 Architecture

Clean Architecture, feature-first, with Riverpod for state and drift for storage. Domain code has no Flutter imports, so it is unit-tested without a device.

```mermaid
flowchart LR
    UI[presentation<br/>screens · widgets] --> UC[domain<br/>entities · use cases · interfaces]
    DATA[data<br/>repositories · drift] --> UC
    PLAT[core/platform<br/>files · PDF text · TTS] --> UC
```

```
lib/
├── core/        Result<T>, AppFailure, sentence splitter, theme, platform services
└── features/
    ├── library/ documents: import PDF / text, repository
    └── reader/  sentences, PDF text extraction (TTS playback next)
```

Details: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## 🛠 Build and test

Prerequisites: Flutter 3.47.9 (pinned in `.fvmrc`) · Android SDK 36 · JDK 17.

```bash
fvm install          # or use a system Flutter 3.47.9
fvm flutter pub get
fvm flutter test
fvm flutter build apk --debug
fvm flutter run
```

CI runs on every push and pull request: `dart format` check, `flutter analyze --fatal-infos` (very_good_analysis), `flutter test --coverage`, and a debug APK build uploaded as an artifact. Tag `v*` → `release.yml` builds an App Bundle.

## 📲 Install on a phone

1. **Actions → CI → Run workflow** (or open the latest green run) → download the **`voicereader-debug-apk`** artifact → unzip it → install `app-debug.apk`.
2. Allow "install unknown apps" when asked. If it says *"App not installed"*, uninstall the previous build first (the CI debug key changes between runs).

`.aab` files are for Play Console only and do not install on a phone. Troubleshooting (in Turkmen): [docs/INSTALL_TK.md](docs/INSTALL_TK.md).

## 📜 License

Proprietary. All rights reserved.

---

<p align="center"><sub>Built by <a href="https://github.com/eliotlastdance00-art">Osman</a> · Need a Flutter app? <a href="https://www.fiverr.com/s/zAzbLoe">Hire me on Fiverr</a></sub></p>
