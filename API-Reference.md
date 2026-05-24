# API reference

Auralis exposes a deliberately minimal HTTP API. All endpoints are
unauthenticated, return JSON (or audio bytes), and respect CORS for
the configured origins.

OpenAPI Swagger UI is live at:
- Production: <https://auralis.fasl-work.com/api/docs>
- Local dev: <http://127.0.0.1:8104/api/docs>

## `GET /health`

Liveness probe.

* **Response:** `text/plain` `ok` (200)

```bash
curl https://auralis.fasl-work.com/health
# → ok
```

## `GET /api/library`

Top-level catalog.

* **Response:** `application/json`

```json
{
  "version": "0.1.0",
  "generated_at": "2026-04-30T12:23:45Z",
  "feature_names": [
    "rms", "zero_crossing_rate", "loudness_db", "spectral_centroid",
    "spectral_rolloff", "spectral_bandwidth", "spectral_flatness",
    "spectral_contrast_mean", "spectral_entropy", "spectral_skewness",
    "spectral_kurtosis", "energy_low", "energy_mid_low",
    "energy_mid_high", "energy_high", "dominant_pitch",
    "pitch_confidence", "chroma_dominant", "harmonic_ratio",
    "tempo_proxy", "onset_strength", "onset_density"
  ],
  "embedding_methods": ["pca", "tsne", "umap", "tonnetz", "yamnet", "clap"],
  "categories": [
    {
      "id": "birds",
      "name_en": "Birds",
      "name_es": "Aves",
      "description_en": "Bird songs and calls",
      "description_es": "Cantos y llamados de aves",
      "icon": "BIRD"
    },
    ...
  ],
  "clips": [
    {
      "id": "bird-rooster",
      "title_en": "Rooster crowing",
      "title_es": "Canto de gallo",
      "category": "birds",
      "subcategory": "domestic",
      "duration_seconds": 3.2,
      "sample_rate": 22050,
      "audio_path": "sounds/birds/bird-rooster.ogg",
      "embedding_path": "embeddings/bird-rooster.json",
      "source": "Wikimedia Commons",
      "license": "CC-BY-SA-3.0",
      "attribution": "Wikimedia Commons contributors",
      "tags": ["bird", "domestic"]
    },
    ...
  ]
}
```

The catalog is small (~30 KB → ~8 KB gzipped). Cache it client-side
and re-fetch on user-triggered library refreshes only.

## `GET /api/clip/{id}`

Single clip metadata. Same shape as one entry of `clips[]` from
`/api/library`.

* **404** if `id` is unknown.

```bash
curl https://auralis.fasl-work.com/api/clip/synth-pure-tone-440
```

## `GET /api/clip/{id}/embedding`

Per-frame 6D vectors for all tracks of one clip.

* **Response:** `application/json`. Larger payload (50–500 KB
  uncompressed, 15–90 KB gzipped).
* **404** if `id` is unknown.

```json
{
  "id": "music-bach-cello-prelude",
  "duration_seconds": 130.4,
  "sample_rate": 22050,
  "hop_seconds": 0.05,
  "num_frames": 2607,
  "clip_level": {
    "tempo_bpm": 120.05,
    "key_pitch_class": 6,
    "key_mode": 0
  },
  "tracks": [
    {
      "name": "features",
      "description_en": "Six interpretable spectral features per frame",
      "description_es": "...",
      "dim_labels": [
        "spectral_centroid", "spectral_rolloff", "spectral_bandwidth",
        "rms", "zero_crossing_rate", "spectral_flatness"
      ],
      "values": [[0.12, 0.45, 0.21, 0.5, 0.32, 0.18], ...]
    },
    {
      "name": "pca",
      "description_en": "6-dimensional PCA projection of MFCC frames",
      "dim_labels": ["D1", "D2", "D3", "D4", "D5", "D6"],
      "values": [...]
    },
    { "name": "tsne",   ... },
    { "name": "umap",   ... },
    {
      "name": "tonnetz",
      "description_en": "Tonal Centroid Features (Tonnetz, Harte 2006)...",
      "dim_labels": [
        "fifth-x", "fifth-y", "minor3-x", "minor3-y",
        "major3-x", "major3-y"
      ],
      "values": [...]
    },
    { "name": "yamnet", ... },
    { "name": "clap",   ... }
  ],
  "raw": {
    "rms": [0.11, 0.12, ...],
    "loudness_db": [-19.2, -18.5, ...],
    "spectral_centroid_hz": [820.1, 815.6, ...],
    "dominant_pitch_hz": [440.4, 440.0, ...],
    "spectral_entropy": [0.33, 0.32, ...],
    "harmonic_ratio": [0.87, 0.88, ...],
    "energy_low": [...], "energy_mid_low": [...],
    "energy_mid_high": [...], "energy_high": [...],
    "onset_density": [...]
  }
}
```

All `tracks[].values` are min-max normalized to `[0, 1]` per axis.
The `raw` block carries un-normalized scalars in their physical
units (Hz, dB, etc.) for the live-features readout panel.

The list of present tracks depends on what the offline data pipeline
produced when the dataset was generated:

- `features`, `pca`, `tsne`, `umap`, `tonnetz` — always present
  (they only need numpy / scikit-learn / umap-learn, all in
  the base pipeline venv)
- `yamnet` — present when `tensorflow` + `tensorflow_hub` are
  available and the YAMNet model loads cleanly
- `clap` — present when `transformers` + `torch` + the
  `laion/clap-htsat-unfused` weights are available

The frontend's track selector hides missing tracks gracefully.

## `GET /audio/{id}`

Audio asset for a single clip. Range-request friendly so the
HTML5 `<audio>` element can stream and seek.

* **Response:** `audio/ogg` (or `audio/ogg; codecs=opus`,
  `audio/mpeg`, `audio/wav`, `audio/flac`, `audio/mp4` depending
  on the file extension)
* **Cache-Control:** `public, max-age=86400`
* **404** if the audio file is missing.

```bash
curl -o /tmp/x.ogg https://auralis.fasl-work.com/audio/synth-pure-tone-440
file /tmp/x.ogg
# → /tmp/x.ogg: Ogg data, Vorbis audio, mono, 22050 Hz, ~96 kbps
```

## `GET /api/docs`

Swagger UI for interactive exploration. The OpenAPI schema itself is
at `/openapi.json`.

## `GET /` (and SPA fallback)

Returns the built React SPA. Any other unknown route also returns
`index.html` so client-side routing works.

## CORS

Configured via the `ALLOWED_ORIGINS` env var; defaults to:

```
http://localhost:5173,http://127.0.0.1:5173,
http://localhost:8104,https://auralis.fasl-work.com
```

Only `GET` is allowed; no credentials. Same-origin in production
(the SPA is served by the same FastAPI process), so CORS is
exercised mostly during local dev (`http://localhost:5173`
proxies to `:8104`).

## Error responses

Standard FastAPI `HTTPException` shape:

```json
{ "detail": "clip 'unknown-id' not found" }
```

with the relevant 4xx status code.

## Performance characteristics

Measured on the production VPS (Hetzner CCX13, 2 vCPU, 8 GB):

| Endpoint | Latency (p50) | Payload | gzip |
|---|---:|---:|---:|
| `GET /health` | <10 ms | 2 B | – |
| `GET /api/library` | <50 ms | 30 KB | 8 KB |
| `GET /api/clip/{id}` | <30 ms | 1 KB | – |
| `GET /api/clip/{id}/embedding` | <100 ms | 50–500 KB | 15–90 KB |
| `GET /audio/{id}` | streaming | 10 KB – 5 MB | binary |

## Implementation pointers

- Routers: [`app/routers/`](https://github.com/fsantibanezleal/CAOS_6D_Sounds/tree/main/app/routers)
  - `library.py` — `/api/library`, `/api/clip/{id}`, `/api/clip/{id}/embedding`
  - `audio.py` — `/audio/{id}`
- Schemas: [`app/models/schemas.py`](https://github.com/fsantibanezleal/CAOS_6D_Sounds/blob/main/app/models/schemas.py)
- Manifest service (caching layer):
  [`app/services/manifest.py`](https://github.com/fsantibanezleal/CAOS_6D_Sounds/blob/main/app/services/manifest.py)
- TS client: [`frontend/src/lib/api.ts`](https://github.com/fsantibanezleal/CAOS_6D_Sounds/blob/main/frontend/src/lib/api.ts)

## See also

- [Data pipeline](Data-Pipeline) — what produces the JSON
- [System architecture](System-Architecture) — where the API
  fits in the bigger picture
