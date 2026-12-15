# ZingSync Studio (v2.0) ⚡

A fast, privacy-first, in-browser lyrics synchronization studio with **100% local Whisper AI Auto-Sync (WebGPU/WASM)**, rhythmic **Tap-to-Sync**, interactive waveform timeline, 60fps Live Karaoke, and `.lrc` / `.srt` / `.vtt` export.

**Try Live in Browser:** https://xjvkex.lol/projects/zing-sync/

<img src="preview.png" width="720" alt="ZingSync Studio v2.0 Preview" />

---

## Features

- **In-Browser Whisper AI Auto-Sync** — Runs `@huggingface/transformers` (`whisper-tiny` ~40MB or `whisper-base` ~75MB) locally inside a Web Worker on **WebGPU** (with automatic **WASM** fallback). Aligns pasted lyrics monotonically against vocal word timestamps, or transcribes directly when lyrics are empty.
- **Interactive Web Audio Waveform** — Click anywhere on the waveform to seek, with live green markers showing every stamped lyric timestamp.
- **Tap-to-Sync Engine** — Tap along with the rhythm (<kbd>↓</kbd> or <kbd>Enter</kbd> to stamp, <kbd>Space</kbd> to Play/Pause, <kbd>↑</kbd> / <kbd>Backspace</kbd> to undo & rewind 3s).
- **Multi-Format Export** — Export `.lrc` (with `[ti:]`, `[ar:]`, `[al:]`, `[by:]` metadata), `.srt`, `.vtt`, or copy `.lrc` to clipboard.
- **Sakura Noir & Washi Dawn + EN/TH** — Full theme sync and English/Thai toggle matching `xJVKEx.lol`.

---

## Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| <kbd>Spacebar</kbd> | Toggle Play / Pause audio playback |
| <kbd>↓ Down</kbd> or <kbd>Enter</kbd> | Stamp active line timestamp and advance to next line |
| <kbd>↑ Up</kbd> or <kbd>Backspace</kbd> | Undo last stamp and seek audio backward by 3 seconds |
| <kbd>← Left</kbd> / <kbd>→</kbd> Right | Nudge audio backward / forward by 3 seconds |
| **Click Line Timestamp** | Jump audio directly to that line's exact time |

*(All hotkeys are automatically disabled when typing in any input field or textarea).*

---

## Usage

1. Open `projects/zing-sync/index.html` in any modern browser (Chrome, Edge, Firefox, Safari).
2. Drag & drop an audio file (`.mp3`, `.wav`, `.flac`, `.ogg`, `.m4a`, `.aac`).
3. Paste plain text lyrics (one line per bar/sentence) or an existing `.lrc` file.
4. Click **Launch Studio & Tap-to-Sync**.
5. Hit <kbd>Spacebar</kbd> to play, then tap <kbd>↓</kbd> or <kbd>Enter</kbd> on beat as each line is sung.
6. Verify and enjoy in the **Live Karaoke** tab.
7. Click **Export LRC** to download your finalized `.lrc` file or copy directly to clipboard.

---

## Supported Formats

| Category | Supported Formats |
| :--- | :--- |
| **Audio Input** | MP3, WAV, FLAC, OGG, M4A, AAC (via local HTML5 Audio Blob) |
| **Lyrics Input** | Plain text (`.txt`), Standard LRC (`[mm:ss.xx]`), Multi-tag LRC |
| **Output** | Standard formatted `.lrc` with metadata tags (`[ti:]`, `[ar:]`, `[al:]`, `[by:]`, `[re:]`) |

---

## Technical Architecture

- **Zero-Dependency & Client-Side**: Self-contained vanilla ES6/CSS3 application requiring zero build tools, bundlers, or `node_modules`.
- **Synchronous Keydown Reads**: Captured immediately from `audio.currentTime` on keydown, bypassing asynchronous timer delays.
- **Precision Tracking**: Uses `requestAnimationFrame` for continuous, jitter-free scroll synchronization and line spotlighting.

---

## Roadmap

> **This roadmap is a living document.** Direction can change as needs evolve.

### Phase 1 — Core Studio Engine ✅ (Current)
- Tap-to-sync, instant undo, audio scrubber, speed control (`0.5x`–`1.25x`), latency slider.
- Line editor with nudging and jump-on-click.
- Live karaoke preview, `.lrc` download, clipboard copy.
- Dark/Light mode, EN/TH language, focus-safe keyboard handling.

### Phase 2 — Enhanced Editing & Integration
- [ ] Waveform visualizer with beat markers via Web Audio API.
- [ ] Direct discography sync preset for `music.html` on `xjvkex.lol`.
- [ ] Enhanced LRC (word-level karaoke tagging) option.

### Phase 3 — Optional AI Suggested Alignment (Experimental)
- [ ] Optional BYO API key (Groq / OpenAI) for initial rough timestamp suggestions.
- [ ] Optional local Python CUDA bridge (`localhost:5111`) for batch processing on dedicated GPUs.

---

## License

MIT License — Copyright (c) 2026 xJVKEx.
See [LICENSE](LICENSE) for details.

**Branding:** The MIT license covers the code only. The xJVKEx name, crest, and logo are not licensed for reuse — please replace them in forks.
