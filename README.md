# Showtuner

An always-listening iOS app for piano bar environments. Showtuner identifies Broadway showtunes being performed live, fetches the lyrics, and scrolls through them in real time — synchronized to the actual live performance, not a studio recording.

## The Problem

Existing tools like Shazam and Apple Music lyrics don't work at a piano bar. Shazam needs a clean audio fingerprint match against a studio recording. Apple Music lyrics scroll at studio tempo. Neither handles live, noisy, tempo-variable, verse-skipping performances.

## Build Phases

| Phase | Goal |
|-------|------|
| **1 — Song ID + Static Lyrics** | Identify the song from live audio and display full lyrics |
| **2 — Live Lyric Tracking** | Auto-scroll lyrics synced to the live performance |
| **3 — Apple Music Integration** | Add identified songs to Apple Music playlists |
| **4 — Melody Recognition** | Augment identification with pitch/melody detection |

## Project Structure

```
Showtuner/
  App/                 # Entry point, environment setup
  Models/              # Song, LyricsLine, SongGuess, AlignmentResult, SessionEntry
  Services/            # AudioEngine, SpeechRecognizer, SongIdentifier, LyricsService, LyricsAligner
  ViewModels/          # ShowtunerViewModel, AppPhase state machine
  Views/               # SwiftUI views: Idle, Identification, Tracking, History
  Resources/           # Assets, broadway_corpus.json
ShowtunerTests/        # Unit tests
```

## Tech Stack

- **Platform:** iOS 16+
- **Language:** Swift 5.9+
- **UI:** SwiftUI
- **Audio:** AVAudioEngine
- **Speech:** SFSpeechRecognizer (on-device)
- **Music:** MusicKit
- **Project generation:** [XcodeGen](https://github.com/yonaskolb/XcodeGen)

## Setup

```bash
# Install XcodeGen if you haven't already
brew install xcodegen

# Generate the Xcode project
xcodegen generate

# Open in Xcode
open Showtuner.xcodeproj
```
