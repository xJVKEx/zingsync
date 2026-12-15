# Changelog — ZingSync Studio

## v2.0 (2026-12-15)
- Rebuilt into a single-screen `100vh` Sakura Noir / Washi Dawn studio matching `xJVKEx.lol`.
- Added **In-Browser Whisper AI Auto-Sync** (`onnx-community/whisper-tiny_timestamped`, `whisper-base_timestamped`, `whisper-small_timestamped`) via WebGPU / WASM worker with live chunk progress, completion chime, and a Web Audio center-channel vocal pre-filter.
- Added interactive Web Audio waveform timeline with stamped lyric markers and click-to-seek.
- Added **Follow Song** playhead tracking in `2. Tap & Edit`, container-only scroll, and `Tab` / `Arrow` line stepping.
- Changed `ArrowUp` to move up without erasing timestamps; bound Undo & `-3s` to `Backspace` / `Ctrl+Z`.
- Added Suno/DAW `[Section]` tag stripping on import and `.srt` / `.vtt` subtitle export alongside `.lrc`.

## v1.0
- Initial client-side Tap-to-Sync LRC studio with Spacebar Play/Pause, live 60fps karaoke preview, latency offset, and EN/TH toggle.
