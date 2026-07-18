# AutoClips ✂️

Drop in a video and AutoClips finds the most attention-grabbing moments and cuts
them into share-ready clips — **entirely in your browser**. No account, no server,
no uploads, no API key.

**Live app:** once GitHub Pages is enabled, it's served at this repo's Pages URL
(`index.html` is the app).

## How it works
- **Highlight detection** runs on-device: it analyzes audio loudness spikes
  (laughs, action, drops) and visual motion / scene-changes, scores the whole
  video, boosts sharp onsets, and picks the hottest non-overlapping moments at
  the clip length you choose.
- **Real clip files** are cut and encoded in your browser with
  [ffmpeg.wasm](https://ffmpegwasm.netlify.app/), with optional **vertical 9:16**
  (Reels / TikTok / Shorts) or **square** reframing and a bold, editable **hook
  caption** overlay.
- **Fast trim** mode cuts without re-encoding when you just want the segments.
- Per-clip thumbnails, in-page preview, include toggles, and per-clip downloads.

## What works with what
- ✅ **Uploaded files** (MP4 / WebM / MOV) and **direct video URLs** (a link that
  points straight at a video file and allows cross-origin access) get the full
  auto-clip pipeline with downloadable results.
- ⚠️ **YouTube / Twitch** links can't be downloaded or cut inside a browser —
  those platforms block cross-origin downloading and DRM-protect their streams,
  so no purely client-side app can rip them. For those links, AutoClips opens a
  **clip planner**: watch, mark in/out points, and grab share-ready timestamp
  links. To auto-generate real clip files, download the source as an MP4 first,
  then drop that file in.

## Notes
- The first render downloads the ffmpeg engine (~30 MB) once from a public CDN,
  then it's cached for next time.
- Everything is a single self-contained `index.html` — no build step, no
  dependencies to install.
- You are responsible for having the rights to any video you clip.

## Local use
Any static file server works, e.g.:
```
python3 -m http.server 8000
# open http://localhost:8000
```
(Opening `index.html` directly via `file://` won't work — service workers and
the ffmpeg engine need an `http(s)` origin.)
