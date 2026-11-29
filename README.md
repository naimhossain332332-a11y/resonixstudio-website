# Resonix Studio

Resonix Studio is a Windows desktop app for searching, organising, editing and generating sounds. It runs locally: your audio files stay on your PC and all processing happens offline.

- **Website:** https://naimhossain332332-a11y.github.io/resonixstudio-website/
- **Download:** https://github.com/naimhossain332332-a11y/resonixstudio-website/releases/latest/download/ResonixStudio-Setup.exe
- **Free 10,000-sound pack (free forever for everyone):** https://mega.nz/folder/r4AQlY7A#8iYWcxD_D0FMCstAGIErWA
- **Support / orders:** https://wa.me/8801992689794

This repository contains the marketing website and release assets only. The application source code, licence secrets, sales records and AI models are **not** published here.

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
- Text-to-sound generation with MOSS-SoundEffect 2.0: prompt, duration, quality, guidance, seed, up to four variations and cancel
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
- No account, no cloud processing, no telemetry, no internet required

## Requirements

- Windows 10 or 11, 64-bit
- 4-core CPU — Intel Core i5 (8th generation) or AMD Ryzen 5 (2000 series) or newer
- 8 GB RAM minimum; 16 GB recommended for AI sound generation and large libraries
- About 12 GB free storage; 25 GB recommended for a large sound library
- Integrated graphics are fine; an optional Vulkan-compatible GPU speeds up local AI
- Display: 1366 × 768 or higher
- Internet is not required. Installation, activation and all AI features work fully offline

## Licence and activation

Resonix Studio uses a **one-time offline licence**.

1. Order on WhatsApp; payment by bKash, Nagad or bank transfer.
2. The buyer receives a personal licence PDF containing their name and licence key, plus the 10,000-sound pack link. The pack itself is free forever for everyone and is also linked at the top of the website.
3. On first launch the key is entered once and verified offline. It never expires and needs no account.
4. The buyer should save the PDF, take a screenshot or note the key.
5. To move to another PC, use **Settings → Deactivate** first, then activate with the same key.

The seller's mobile licence generator is private and is not part of this repository. No signing keys or sales data are stored here.

## Legal

- [End User Licence Agreement](eula.html)
- [Privacy Policy](privacy.html)
- [Refund Policy](refund.html)

Licensed, not sold. © 2026 Resonix Studio.
