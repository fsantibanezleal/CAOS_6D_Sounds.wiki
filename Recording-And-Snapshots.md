# Recording and snapshots

Auralis can export the 6D viz canvas in two ways: a single PNG
snapshot, or a webm video of the trail evolving in real time. Both
work entirely in the browser — no server upload, no third-party
service.

## PNG snapshot

The **Snapshot** button on the right control panel calls
`canvas.toBlob(...)` on the WebGL canvas and triggers a download.
File name: `auralis-YYYYMMDD-HHMMSS.png`.

A few details that matter:

- The WebGL context is initialised with `preserveDrawingBuffer:true`
  in [`Visualization6D.tsx`](https://github.com/fsantibanezleal/CAOS_6D_Sounds/blob/main/frontend/src/components/Visualization6D.tsx).
  Without that flag, the GPU clears the framebuffer right after each
  composite, and `toBlob` returns a blank PNG. (This was the actual
  bug fixed before PR #10.)
- The PNG resolution matches the canvas' on-screen size in CSS
  pixels × the device pixel ratio. To capture at higher resolution
  for print, resize the browser window first.
- The snapshot includes the active render mode exactly as you see it
  — Spheres, Smoke, Bursts, Constellation, Aurora, Comet, Tube,
  Galaxy. Background and grid are rendered too.

Implementation: [`lib/snapshot.ts`](https://github.com/fsantibanezleal/CAOS_6D_Sounds/blob/main/frontend/src/lib/snapshot.ts).

## Video recording (webm)

The **Record video** button toggles between recording, finalising,
and idle states. Implementation:
[`lib/videoRecorder.ts`](https://github.com/fsantibanezleal/CAOS_6D_Sounds/blob/main/frontend/src/lib/videoRecorder.ts) +
[`components/RecordButton.tsx`](https://github.com/fsantibanezleal/CAOS_6D_Sounds/blob/main/frontend/src/components/RecordButton.tsx).

### How it works

`HTMLCanvasElement.captureStream(fps)` returns a `MediaStream` of the
WebGL canvas. We pipe that into a `MediaRecorder` configured with:

| Field | Value |
|---|---|
| `fps` | 30 |
| `videoBitsPerSecond` | 8 000 000 (8 Mbps) |
| `mimeType` | first supported of `video/webm;codecs=vp9`, `video/webm;codecs=vp8`, `video/webm`, `video/mp4` |

Each `dataavailable` chunk is collected; on `stop()` we concat into a
`Blob` and trigger a download (`auralis-YYYYMMDD-HHMMSS.webm`).

### State machine

```
  idle  ─click──▶ recording ─click──▶ finalising ──auto──▶ idle
                       │
                       └─auto stop after 60 s ──▶ finalising
```

The 60 s safety cap prevents accidentally infinite recordings.

### Browser support

| Browser | Status |
|---|---|
| Chrome / Edge | webm / vp9 ✅ |
| Firefox | webm / vp8 ✅ |
| Safari (recent) | mp4 ✅ |
| Safari (older) | unsupported — button is hidden |

The button only renders when `MediaRecorder` and
`canvas.captureStream` are both available, so unsupported browsers
fall back to the still-image Snapshot button silently.

### Tips

- **Best content**: clips with clear motion (chirps, music, speeches)
  in **Smoke** or **Comet** mode produce striking videos that read
  well at any size.
- **Audio is not included** in the recording (it's a canvas-only
  capture). To get audio + video, record your screen with OS-level
  tooling (Windows Game Bar, macOS QuickTime, Linux OBS).
- **Stable framerate**: recording quality depends on your CPU/GPU
  keeping the WebGL render loop at 30 fps. Close other heavy tabs
  before a long capture.
- **Background is rendered too**, including the grid. Toggle the
  grid off (`G` key or the checkbox) before capturing if you want a
  cleaner output.

## Future ideas

- **Animated GIF export** — would need an in-browser GIF encoder
  (e.g. `gif.js`), not worth the bundle weight today.
- **Serverless WebM → MP4 transcode** — a small Cloudflare Worker
  could convert webm to mp4 on demand. Skipped because Safari now
  supports webm natively in many environments.
- **Record audio too** — combine `audioContext.createMediaStreamDestination()`
  with the canvas stream. Adds complexity (browser autoplay rules)
  and a real OS-level screen recorder is just as good.

## See also

- [Render modes](Render-Modes) — what gets captured
- [Visual mapping](Visual-Mapping) — how the canvas is composed
- [Cookbook](Cookbook) — practical workflows that use snapshots
