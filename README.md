# Audio Visualizer Studio (V3)

A zero-dependency, 100% client-side **Multi-Aspect (`16:9` YouTube, `9:16` Shorts/TikTok, `1:1` Square) Audio-Reactive Visualizer & Video Exporter** built for music full-track releases and short-form lyric doorways.

## What's New in V3
- **Image & Looping Video Backgrounds:** Drop in a static cover image (`.jpg`, `.png`, `.webp`) or a background video loop (`.mp4`, `.webm`, `.mov`) with optional slow-motion playback (`0.5x`, `0.75x`, `1.0x`, `1.25x`) and custom start offset. Background video audio is automatically muted so only your master `.WAV` / `.MP3` is recorded.
- **Live Artwork Pixel Eyedropper + Hex Picker:** Click **Pick From Art** and click any pixel directly on your loaded image or video frame (spotlight, chalk, amber pin-line, barbell steel) to match the waveform, glow, and floating chalk particles instantaneously—plus one-click **Chalk (`#FFFFFF`)**, **Amber (`#C69764`)**, **Steel (`#8E9AA6`)**, and **Ember (`#FF7A1A`)** presets.
- **Native `16:9`, `9:16`, and `1:1` Switching:** Renders native `1920×1080` widescreen YouTube uploads (auto-defaulting to Full Song `0:00 → End` when a `.wav` is dropped) alongside `1080×1920` Shorts/TikTok clips.
- **Clean Minimalist Floor Bars & Horizon Line Modes:** Added a dedicated floor-anchored spectrum bar mode (default `88%` vertical height, `85%` opacity) tailored for dark gym cover art alongside the signature Mirrored Pulse Wave.
- **Upgraded 320 kbps Audio Bitrate:** Exports at `14 Mbps` video and `320 kbps` audio while keeping the background-tab-safe 60Hz Web Worker pump and WebM EBML duration header patcher.

## Quick Start
1. Double-click `index.html` in Chrome, Edge, or Brave (or deploy to GitHub Pages).
2. Select **`16:9 YouTube`** (for the full track) or **`9:16 Shorts`** (for doorway clips), then drop in your background image or video and master `.WAV` or `.MP3`.
3. Click **`💧 Pick From Art`** to sample any color straight off your cover art (or use the **Chalk** / **Amber** swatches).
4. Click **Render & Export Video**. Keep the tab visible during video exports so the browser can decode frames smoothly.

## License
Released under the [MIT License](./LICENSE).
