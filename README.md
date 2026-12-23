<p align="center">
  <img src="assets/icon.png" alt="Memorack app icon" width="96" />
</p>

<h1 align="center">Memorack</h1>

<p align="center">
  Spaced-repetition flashcards and folder-scoped study notes across mobile and desktop.
</p>

<p align="center">
  Memorack, aralıklı tekrar (SM-2) temelli bilgi kartları ile klasör içi çalışma notlarını tek bir çalışma alanında birleştiren çok platformlu bir öğrenme uygulamasıdır. Mobil ve masaüstü uygulamaları aynı TypeScript çekirdeğini paylaşır; kart ilerlemesi, öğrenme adımları ve özel çalışma aralıkları cihazlar arasında tutarlı biçimde çalışır.
</p>

> **Note:** This is a public showcase repository. The source code is private.

## Screenshots

<p align="center">
  <img src="screenshots/01-folders.png" alt="Memorack home screen with color-coded subject folders" width="180" />
  <img src="screenshots/02-study-back.png" alt="Memorack study session showing question, revealed answer, and SM-2 rating buttons" width="180" />
  <img src="screenshots/03-folder.png" alt="Memorack folder view listing decks with due counts, Cram mode, and study notes" width="180" />
  <img src="screenshots/04-deck.png" alt="Memorack deck card list sorted by review countdown" width="180" />
  <img src="screenshots/05-note.png" alt="Memorack distraction-free study note editor" width="180" />
</p>

## Features

- **Folders, decks, and notes together:** Color-coded subject folders hold both flashcard decks and free-form study notes in a single timeline sorted by recent activity.
- **Modified SM-2 scheduling:** Minute-precision intervals with in-session learning steps (1, 6, and 10 minutes), a 4-hour consolidation step for cards missed during learning, 04:00 study-day rollover, exam target-date compression, custom scheduling durations, and Cram mode.
- **Fast study sessions with full undo:** Split front/back card layout with optimistic queue progression, inline card editing, quick-add into the active session queue, and snapshot-based undo that reverts both session state and persisted review data.
- **Ordered block-based cards:** Front and back faces support interleaved text and image blocks, full-screen image zoom, automatic cleanup of removed images, and signed-URL prefetching for upcoming cards.
- **Debounced auto-saving notes:** Folder-level study notes save automatically through a serialized flush queue that prevents concurrent overwrite races when navigating away.
- **Deck import and export:** Export decks in share mode (cards only) or backup mode (with review history) as JSON or ZIP packages with embedded media, and import from JSON, CSV, TSV, or TXT files with conflict-safe renaming.
- **Cross-platform sync and offline cache:** Shared codebase targeting mobile and desktop with per-user Row-Level Security, private media storage, and persisted React Query caching.

## Tech Stack

| Layer | Technology |
| --- | --- |
| Mobile | Expo SDK 54, React Native 0.81.5, Expo Router 6.0, React 19.1 |
| Desktop | Electron 36.9, electron-vite 3.1, Vite 6.3, React Router 7.6 |
| Shared Core | TypeScript 5.9, Zustand 5.0, TanStack React Query 5.100 |
| Packaging & Media | fflate 0.8 (ZIP transfer), Expo Image & Image Manipulator |
| Animation & UI | React Native Reanimated 4.1, Gesture Handler 2.28, Lucide Icons |
| Backend & Storage | Supabase 2.106 (PostgreSQL with RLS, Auth, private Storage) |
| Testing | Vitest 4.1 |

## How It Works

```mermaid
flowchart LR
  M["Mobile App (Expo / RN)"] --> C["Shared Core (TypeScript)"]
  D["Desktop App (Electron)"] --> C
  C --> R["Repository Interface"]
  R --> S["Supabase (Auth, Postgres, Storage)"]
  M --> Q["Persisted Query Cache"]
  D --> Q
```

### Shared Core Architecture

Memorack is structured as an npm workspaces monorepo where the scheduling engine, study session state machine, ordered card-block normalizer, and deck import/export parsers all live in a shared TypeScript core package. Both the Expo mobile app and the Electron desktop app talk to storage through a single repository interface, keeping review math and session behavior identical across platforms while allowing unit tests to run directly against the core without a UI runtime.

### Spaced Repetition and Session State

The scheduler extends SM-2 to handle practical study habits rather than coarse day-only intervals. New and lapsed cards step through minute-level in-session checks (1, 6, and 10 minutes), and cards marked hard or forgotten during learning require a 4-hour consolidation review before graduating to multi-day intervals. Full-day intervals anchor to a 04:00 study-day rollover so evening reviews remain due the next evening, and setting an exam target date proportionally compresses upcoming intervals into the remaining window. During a session, ratings advance the queue optimistically while saving full state snapshots so undo restores both the queue and the underlying database record.

### Offline Cache and Media Safety

Persisted React Query caches speed up cold starts while guarding against common serialization issues: rehydrated ISO timestamps are coerced back to dates before sorting, user-scoped caches are cleared on account switches, and short-lived signed image URLs are excluded from disk dehydration so expired links are never served from cache. Card updates diff previous and next block lists in a single mutation choke point to remove orphaned images from private storage, and the study screen prefetches signed URLs and image bytes for upcoming cards before they are flipped.

## Development

- **Started:** 20 May 2026
- **Platforms:** iOS, Android, macOS, Windows
- **Status:** In active development, not publicly released yet

## Copyright

© 2026 Alp. All rights reserved.
