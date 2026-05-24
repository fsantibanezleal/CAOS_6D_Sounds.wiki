# System architecture

Auralis has three layers, deliberately simple. Heavy work happens
**once, offline**, on the developer workstation. Production only ships
the resulting JSON + audio + a small static SPA.

## Big picture

```
Developer workstation                    Small VPS (any provider)
═══════════════════════                  ═══════════════════════════════════
.venv-pipeline (~3 GB):                  .venv (~30 MB):
  - tensorflow (350 MB)                    - fastapi
  - crepe + model weights (134 MB)         - uvicorn
  - umap-learn, librosa, scikit-learn      - pydantic / pydantic-settings
  - tensorflow-hub                         - orjson
  - (optional) torch + transformers        (no librosa, no TF)
    + laion/clap weights (~1.3 GB)

  ↓ runs ingest.py (5–30 min)
  ↓ produces:
  ↓   data/manifest.json
  ↓   data/embeddings/<id>.json (one per clip)
  ↓ git add + commit + push           ↓ git pull + uvicorn restart
                                           ↓ serves static JSON + audio + SPA

Heavy compute  =  developer time.    Per visitor cost  =  static GETs only.
```

That split is the architectural keystone. The **production runtime
does not depend on TensorFlow, librosa, or scikit-learn**. It serves
pre-computed JSON. Visitors get sub-100 ms responses regardless of
how the embeddings were produced.

## Layer 1 — Offline data pipeline

Path: [`data-pipeline/`](https://github.com/fsantibanezleal/CAOS_6D_Sounds/tree/main/data-pipeline)

Stages (`ingest.py`):

1. **(optional) regenerate synthetic seeds** — pure tone, chirps, FM
   drone, pink noise, harmonic arpeggio, AM noise, organ chord. Eight
   CC0 clips that exercise every feature axis without any
   third-party copyright concern.
2. **discover audio** under `data/sounds/<category>/<id>.<ext>`.
3. **extract features per frame** (`extract_features.py`) — 22 scalar
   features at 50 ms hop, plus 13 MFCC coefficients per frame, plus
   the 6D Tonnetz vector per frame, plus the raw waveform kept around
   for YAMNet.
4. **fit MFCC projections on the corpus** (`compute_embeddings.py`) —
   PCA-6D, t-SNE (2 × 3D stacked), UMAP-6D. All fitted on the
   *concatenated* per-frame matrix so every clip lives in the same
   space.
5. **normalize Tonnetz** to `[0, 1]` per axis (already 6D).
6. **(optional) compute YAMNet** — 1024-D pretrained AudioSet
   embeddings via TF Hub, projected corpus-wide to 6D via PCA.
7. **write outputs**:
   - `data/manifest.json` — top-level catalog
   - `data/embeddings/<id>.json` — one per clip with all 6 tracks +
     raw scalars

Total time on a modern dev workstation: ~5 min without CREPE/YAMNet,
~25 min with them, ~45 min with CLAP added. **Result is committed to
the repo as static files.**

See also: [Data pipeline](Data-Pipeline) for the run/recovery
runbook.

## Layer 2 — FastAPI backend

Path: [`app/`](https://github.com/fsantibanezleal/CAOS_6D_Sounds/tree/main/app)

One process, one systemd unit, port `127.0.0.1:8104`. nginx is the
public entrypoint with TLS. The runtime venv is **30 MB** because the
backend does not need librosa / TF / sklearn — it only loads JSON.

Surfaces:

| Path | Purpose |
|---|---|
| `GET /health` | Liveness probe (`200 ok`) |
| `GET /api/library` | Full catalog (categories, clips, embedding methods) |
| `GET /api/clip/{id}` | Single clip metadata |
| `GET /api/clip/{id}/embedding` | Per-frame 6D vectors for all tracks |
| `GET /audio/{id}` | Audio asset (range-request friendly) |
| `GET /api/docs` | Swagger UI |
| `GET /` (and SPA fallback) | Built React bundle |

The manifest is loaded on startup and cached in memory; per-clip
embeddings are loaded on demand and not cached (the OS page cache
plus nginx gzip handle the repeated reads).

## Layer 3 — React / Vite / Three.js frontend

Path: [`frontend/`](https://github.com/fsantibanezleal/CAOS_6D_Sounds/tree/main/frontend)

Built once at deploy time, served as static. Production bundle:

| Chunk | Raw | gzip |
|---|---:|---:|
| App code | 45 KB | 16 KB |
| React 18 | 108 KB | 34 KB |
| react-dom | 130 KB | 42 KB |
| react-i18next + i18next | 60 KB | 19 KB |
| Three.js + R3F + drei | 730 KB | 192 KB |
| Vendor (zustand, etc.) | 8 KB | 2 KB |
| **Total** | **~1.08 MB** | **~314 KB** |

Three.js sits in its own chunk so app-only releases don't invalidate
the heavy dependency for warm visitors. nginx adds
`Cache-Control: immutable` on `/assets/*` (hashed filenames), which
makes warm-start essentially free.

### How the 6D viz is drawn

The full chain for a single playing clip:

```
audio playback time (Web Audio API)
   └── currentTime in zustand
         └── useFrame in <Trail6D> or <SmokeTrail>
               └── compute cursor = floor(t / hop_seconds)
               └── compute trail window [cursor - trailFrames, cursor]
               └── for each frame in window, write its position +
                   colour + size + alpha into:
                     - InstancedMesh of N spheres (Spheres mode), or
                     - InstancedMesh of N*density billboards
                       (Smoke mode)
```

Both modes use a custom `THREE.ShaderMaterial` so we can have **true
per-instance RGBA** (the stock `instanceColor` is RGB-only).

See: [Render modes](Render-Modes) for the math behind each mode.

## Why this split

* **Privacy.** The sound corpus is committed; nothing is fetched
  from third-party hosts at runtime.
* **Speed.** The largest network request is the per-clip embedding
  (≤ ~5 MB for the longest clips, gzipped to ~1.5 MB). Most clips are
  under 200 KB pre-gzip.
* **Determinism.** PCA / t-SNE / UMAP fits are seeded; the same
  input produces the same JSON, so diffs in CI are meaningful.
* **Portability.** A new contributor can boot Auralis with `pnpm
  install && pnpm build && uvicorn app.main:app` and not need 3 GB
  of ML deps. The pipeline is opt-in.

## See also

- [Data pipeline](Data-Pipeline)
- [API reference](API-Reference)
- [Deployment](Deployment)
