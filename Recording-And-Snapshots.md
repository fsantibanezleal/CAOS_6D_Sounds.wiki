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
| `audioBitsPerSecond` | 128 000 (128 kbps, only when audio is muxed) |
| `mimeType` | first supported of `video/webm;codecs=vp9`, `video/webm;codecs=vp8`, `video/webm`, `video/mp4` |

Each `dataavailable` chunk is collected; on `stop()` we concat into a
`Blob` and trigger a download (`auralis-YYYYMMDD-HHMMSS.webm`).

### Including audio

By default the recording **includes the playing audio track** (the same
clip you hear through the speakers). The **Include audio** checkbox
above the **Record video** button toggles it on/off; the choice is
persisted in `localStorage` so it survives reloads.

When audio is on, `audioBus.getRecordingStream()` lazily creates a
`MediaStreamAudioDestinationNode` from the shared `AudioContext`,
connects the existing `MediaElementAudioSourceNode` to it, and returns
the resulting stream. Because a Web Audio source can drive multiple
destinations in parallel, feeding the recorder does **not** silence
the speakers — the `source → analyser → ctx.destination` graph keeps
working untouched.

The audio + video tracks are then combined into one `MediaStream`
(`new MediaStream([videoTrack, audioTrack])`) and handed to
`MediaRecorder`, which muxes them into the same webm container.

When audio is off, the recording is video-only — same as before this
checkbox existed.

### State machine and safety caps

```
  idle  ─click──▶ recording ─click──▶ finalising ──auto──▶ idle
                       │
                       ├─ 20 min wall clock ──▶ finalising
                       └─ 500 MB chunks      ──▶ finalising  (size_cap)
```

Two independent caps stop a forgotten recording from exhausting the
browser's memory: a wall-clock timer and a hard cap on cumulative chunk
bytes. Whichever fires first triggers a clean `recorder.stop()`, the
captured-so-far blob is downloaded, and the UI returns to `idle`.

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
- **Audio**: on by default. Press **Play** before **Record** so the
  AudioContext is in `running` state and actual samples flow into the
  recording (a paused clip records silence, which is correct but
  rarely what you want). For a clean video-only export, untick
  **Include audio**.
- **Licensing**: a few clips are CC-BY-NC-SA. If you record one of
  those and want to redistribute commercially, switch the **License**
  filter to *Permissive* or *Public domain only* in the library
  toolbar first, or strip the audio with the checkbox.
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

## See also

- [Render modes](Render-Modes) — what gets captured
- [Visual mapping](Visual-Mapping) — how the canvas is composed
- [Cookbook](Cookbook) — practical workflows that use snapshots
