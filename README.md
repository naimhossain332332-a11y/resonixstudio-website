# Resonix Studio

Resonix Studio is a Windows desktop app for searching, organising, editing and generating sounds. It runs locally: your audio files stay on your PC and all processing happens offline.

- **Website:** https://naimhossain332332-a11y.github.io/resonixstudio-website/
- **Download (free):** https://github.com/naimhossain332332-a11y/Resonix-Studio/releases/download/v2.1.1/ResonixStudio-Setup.exe
- **Free 10,000-sound pack:** https://mega.nz/folder/r4AQlY7A#8iYWcxD_D0FMCstAGIErWA
- **Source code:** https://github.com/naimhossain332332-a11y/Resonix-Studio
- **Support:** https://wa.me/8801992689794

This repository contains the marketing website only. The application itself is **free and open source (GPL-3.0)** and lives in the [Resonix-Studio](https://github.com/naimhossain332332-a11y/Resonix-Studio) repository. There are no prices, licence keys, sales records or secrets on this website. AI models are downloaded/verified by the app's own setup — they are not stored here.

## Features

### Search and discovery
- Natural-language semantic search using CLAP — describe a sound instead of guessing a filename
- Ranked results with match percentages, filename boost and "best match" labels
- **AI Refine**: the local AI rewrites a query into several acoustic descriptions before searching
- **Find Similar** from any indexed sound
- Unified dropdown for recent searches and saved chats, with keyboard navigation
- Library filters by folder, filename, format, duration and sort order

### AI Sound Assistant
- Persistent chat sessions: create, rename, delete, search and revisit chats
- Follow-up requests such as "softer" or "more distant" refine the previous sound
- Multilingual input, answered in English
- Local Qwen2.5 planning, multiple acoustic captions, waveform checks on candidates, and one refinement pass when matches are weak
- Rolling conversation memory that compacts older turns
- Inline result cards with play, favorite, playlist, similar, copy, reveal and drag actions
- Searches only the user's indexed library, never the internet

### Player and waveform
- Play, pause, loop, volume, speed 0.5×–2×, previous/next and keyboard seeking
- Waveform with click-to-seek, right-drag region selection and drag-out to other applications
- Zoom and pan with Alt/Ctrl modifiers; Alt+double-click resets
- Metadata inspector: format, bitrate, bit depth, sample rate, channels and duration
- Customizable keyboard shortcuts with reset

### Generation and editing
- Text-to-sound generation with Stable Audio 3 Small SFX via audio.cpp (Powered by Stability AI): prompt, whole-second duration, optional AI prompt refinement, progress and cancel
- Generated files kept separate from the library, with waveforms and file actions
- Non-destructive editing: normalize, fades, silence trim, mono, speed changes, rumble reduction, muffle and hiss removal
- Favorites and playlists

### Library and desktop
- In-place indexing of existing folders — original files are never copied or changed
- Background rescans, duplicate detection, progress and time remaining
- Index controls: start, pause, resume, cancel, rescan, retry failed, reprocess, optimize and reset
- Formats: WAV, MP3, OGG, FLAC, M4A, AIFF/AIF, Opus, AAC, WMA
- Native window, resizable panels, collapsible sidebar
- Clean shutdown of all local services and a Windows safety net for child processes
- No account, no cloud processing, no telemetry; fully offline after setup (one-time model download on first Create in the free installer)

## Requirements

- Windows 10 or 11, 64-bit
- 4-core CPU — Intel Core i5 (8th generation) or AMD Ryzen 5 (2000 series) or newer
- 8 GB RAM minimum; 16 GB recommended for AI sound generation and large libraries
- About 12 GB free storage; 25 GB recommended for a large sound library
- Integrated graphics are fine; an optional Vulkan-compatible GPU speeds up local AI
- Display: 1366 × 768 or higher
- Internet is needed once for the free installer's first-Create model download; after setup all AI features work fully offline

## Licence — free & open source

Resonix Studio is **free software under the GNU GPL-3.0 licence**. There is no price, no licence key, no activation and no account.

1. Download the free v2.1.1 installer from the [Resonix-Studio releases](https://github.com/naimhossain332332-a11y/Resonix-Studio/releases/tag/v2.1.1), or install from source with `setup.bat`.
2. Just run it — nothing to activate, nothing to pay, nothing that expires. Moving to another PC just means installing again.
3. The free 10,000-sound pack is a separate download: https://mega.nz/folder/r4AQlY7A#8iYWcxD_D0FMCstAGIErWA
4. Source code, `LICENSE` (GPL-3.0) and third-party model notices are in the [Resonix-Studio repository](https://github.com/naimhossain332332-a11y/Resonix-Studio).

## Legal

- [Licence (GPL-3.0) summary](eula.html)
- [Privacy Policy](privacy.html)
- [Refund Policy](refund.html) (no payments are taken)

Free software under GPL-3.0. © 2026 Resonix Studio.
