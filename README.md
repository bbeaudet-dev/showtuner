# Showtuner

An always-listening app for piano bar environments. Showtuner identifies Broadway showtunes and cinema/Disney songs being performed live, fetches the lyrics, and scrolls through them in real time — synchronized to the actual live performance, not a studio recording.

## The Problem

Existing tools like Shazam and Apple Music lyrics don't work at a piano bar. Shazam needs a clean audio fingerprint match against a studio recording. Apple Music lyrics scroll at studio tempo. Neither handles live, noisy, tempo-variable, verse-skipping performances.

## Build Phases

| Phase | Goal | Key Features |
|-------|------|--------------|
| **1 — Song ID + Static Lyrics** | Identify the song from live audio, display full lyrics | Mic listening, speech transcription, Broadway-constrained fuzzy search, lyrics fetch |
| **2 — Live Lyric Tracking** | Auto-scroll lyrics synced to the live performance | LyricsAligner engine, forward-biased fuzzy match, hold during instrumentals, re-sync on verse skip |
| **3 — Apple Music Integration** | Connect identified songs to user's Apple Music | Playlist add, session history, bulk export |
| **4 — Melody Recognition** | Augment identification with pitch/melody detection | Audio fingerprinting, combined confidence scoring, phoneme-level matching |

## Project Structure

```
src/
  models/          # Data types: Song, LyricsLine, SongGuess, AlignmentResult, SessionEntry
  services/        # Core logic: AudioEngine, SpeechRecognizer, SongIdentifier, LyricsService, LyricsAligner
  views/           # UI layer
  viewmodels/      # State management, AppPhase state machine
  resources/       # Static assets (broadway_corpus.json, etc.)
```

## Setup

```bash
bun install
```

## Tech Stack

- **Runtime:** [Bun](https://bun.sh)
- **Language:** TypeScript
