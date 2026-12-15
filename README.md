# FAZI AI CLIPPER

A first browser-based MVP for preparing vertical gaming clips.

## Current features
- Load a local video file in your browser.
- Choose a clip start time and duration.
- Preview a 9:16 center crop or fit the full frame.
- Export the selected segment using browser MediaRecorder (MP4 only where supported; otherwise WebM).

## Run locally
Open `index.html` in a modern desktop browser. No server or API key is needed for this prototype.

## Current limitations
This is a first editing prototype, not the full AI clip finder yet. It does not automatically detect exciting moments, generate captions, or provide a Windows installer. Export format depends on browser codec support. For reliable MP4 output and AI highlight detection, the next stage needs a local processing backend using FFmpeg plus a highlight-detection pipeline.

Only edit videos you own or have permission to use.
