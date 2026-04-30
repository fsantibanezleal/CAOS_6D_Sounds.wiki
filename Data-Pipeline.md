# Data pipeline

The pipeline is **offline** — runs on the developer workstation,
never on the production VPS. It walks the curated audio library,
extracts features and embeddings, and writes static JSON that the
backend serves verbatim.

## At a glance

```
data/sounds/<category>/<id>.<ext>
        ▼
[1] extract_features.py
    └── 22 scalar features per frame, 13 MFCCs, 6D Tonnetz
        ▼
[2] compute_embeddings.py
    └── corpus-wide PCA / t-SNE / UMAP on MFCCs
    └── corpus-wide PCA on YAMNet 1024-D embeddings
        ▼
[3] build_manifest.py
    └── data/manifest.json (catalog)
    └── data/embeddings/<id>.json (per-clip 6D tracks + raw scalars)
```

End-to-end driver: `data-pipeline/ingest.py`.

## Stages

`ingest.py` orchestrates seven stages:

| # | Stage | Code |
|---|---|---|
| 1 | (optional) regenerate synthetic seeds | `synthetic_seeds.py` |
| 2 | discover audio under `data/sounds/<cat>/<id>.<ext>` | `extract_features.discover_clips()` |
| 3 | extract features per clip | `extract_features.extract_clip()` |
| 4 | fit MFCC projections (PCA / t-SNE / UMAP) on the corpus | `compute_embeddings.fit_all()` |
| 5 | per-clip min-max normalize Tonnetz vectors | `compute_embeddings.fit_tonnetz()` |
| 6 | (optional) compute YAMNet embeddings + corpus-wide PCA | `compute_embeddings.fit_yamnet()` + `yamnet_embeddings.py` |
| 7 | write manifest + per-clip embedding JSONs | `build_manifest.py` |

## Setup (one-time)

```powershell
# From the repo root, in PowerShell:
python -m venv .venv-pipeline
.\.venv-pipeline\Scripts\Activate.ps1

# Modern setuptools dropped pkg_resources; pin <81 because CREPE needs it
pip install --upgrade 'setuptools<81'

# Core pipeline (always required)
pip install -r data-pipeline\requirements.txt

# Optional: deep models
pip install --no-build-isolation --no-deps crepe   # ~134 MB model weights
pip install hmmlearn tensorflow tensorflow-hub
```

The bash equivalent is in `scripts/local.sh`. Use `./scripts/local.sh
ingest` as a one-liner.

## Standard run

```bash
python data-pipeline/ingest.py
```

Or with the local script:

```powershell
.\scripts\local.ps1 ingest      # runs the full pipeline
.\scripts\local.ps1 seed        # regenerate synthetic seeds + ingest
```

## Run modes / flags

| Goal | Command |
|---|---|
| Full pipeline (CREPE + YAMNet) | `python data-pipeline/ingest.py` |
| Skip CREPE (fast iteration) | `AURALIS_SKIP_CREPE=1 python data-pipeline/ingest.py` |
| Regenerate synthetic seeds first | `python data-pipeline/ingest.py --seed-synthetic` |
| Ad-hoc Wikimedia search | `python data-pipeline/wm_search.py "lion roar" "rooster"` |
| Download new curated clips | `python data-pipeline/curated_downloads.py --download --skip-existing` |

## Adding a new clip

1. Drop the audio at `data/sounds/<category>/<id>.<ext>`. Supported
   extensions: `.ogg`, `.oga`, `.opus`, `.mp3`, `.wav`, `.flac`,
   `.m4a`. Each file ≤ 24 MB.
2. (Optional) write a sidecar `<id>.meta.json` next to it:
   ```json
   {
     "title_en": "...",
     "title_es": "...",
     "source": "Wikimedia Commons",
     "license": "CC-BY-SA-4.0",
     "attribution": "...",
     "subcategory": "songbirds",
     "tags": ["..."]
   }
   ```
   Without a sidecar, `derive_clip_metadata()` synthesises a
   reasonable default from the filename.
3. Re-run `python data-pipeline/ingest.py`.
4. Verify: `cat data/manifest.json | jq '.clips | length'`.

## Adding the clip via curated_downloads.py

For Wikimedia / NASA / Internet Archive sources, prefer adding a
`CurationEntry` to `data-pipeline/curated_downloads.py`:

```python
CurationEntry(
    id="bird-blue-jay",
    category="birds",
    subcategory="songbirds",
    title_en="Blue Jay call",
    title_es="Llamado del arrendajo azul",
    source="Wikimedia Commons",
    license="CC-BY-SA-4.0",
    attribution="Wikimedia Commons contributors",
    wm_title="Cyanocitta cristata - Blue Jay XC123456.ogg",
    tags=("songbird",),
),
```

then:

```bash
python data-pipeline/curated_downloads.py --download --only bird-blue-jay
python data-pipeline/ingest.py
```

The downloader respects a 24 MB per-file cap and writes the sidecar
metadata for you.

## Output schema

### `data/manifest.json`

```json
{
  "version": "0.1.0",
  "generated_at": "2026-04-30T12:23:45Z",
  "feature_names": [
    "rms", "zero_crossing_rate", "loudness_db", ..., "onset_density"
  ],
  "embedding_methods": ["pca", "tsne", "umap", "tonnetz", "yamnet"],
  "categories": [
    {
      "id": "birds",
      "name_en": "Birds", "name_es": "Aves",
      "description_en": "...", "description_es": "...",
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
      "attribution": "...",
      "tags": ["bird", "domestic"]
    },
    ...
  ]
}
```

### `data/embeddings/<id>.json`

```json
{
  "id": "bird-rooster",
  "duration_seconds": 3.2,
  "sample_rate": 22050,
  "hop_seconds": 0.05,
  "num_frames": 64,
  "clip_level": {
    "tempo_bpm": 120.0,
    "key_pitch_class": 6,
    "key_mode": 0
  },
  "tracks": [
    {
      "name": "features",
      "description_en": "Six interpretable spectral features",
      "description_es": "...",
      "dim_labels": ["spectral_centroid", "spectral_rolloff", ...],
      "values": [[0.12, 0.45, ...], ...]   // (num_frames, 6)
    },
    { "name": "pca", ... },
    { "name": "tsne", ... },
    { "name": "umap", ... },
    { "name": "tonnetz", "dim_labels": ["fifth-x", "fifth-y", ...], ... },
    { "name": "yamnet", ... }
  ],
  "raw": {
    "rms": [...],
    "loudness_db": [...],
    "spectral_centroid_hz": [...],
    "dominant_pitch_hz": [...],
    "spectral_entropy": [...],
    "harmonic_ratio": [...],
    "energy_low": [...],
    "energy_mid_low": [...],
    "energy_mid_high": [...],
    "energy_high": [...],
    "onset_density": [...]
  }
}
```

## Performance characteristics

| Stage | Cost |
|---|---|
| TF + CREPE + YAMNet model load | ~30 s once |
| Per-frame feature extraction (per clip) | ~0.5 – 5 s |
| t-SNE on the corpus (~10 K–20 K frames) | 1–3 min |
| UMAP on the same corpus | 30 s – 1 min |
| YAMNet inference (per clip) | ~1 – 10 s |
| File I/O at the end | ~30 s |

Total: ~5 min without CREPE/YAMNet, ~25 min with everything.

## Known issues

See [`wip/auralis/known-issues.md` in CAOS_MANAGE](https://github.com/fsantibanezleal/CAOS_MANAGE/blob/main/wip/auralis/known-issues.md)
for the live list. Recurring offenders:

* **libsndfile STATUS_STACK_OVERFLOW** on certain Wikimedia OGG
  encodings (Skeleton v4.0 container, Theora video, 11025 Hz Vorbis).
  Affected clips are blacklisted in `curated_downloads.py`.
* **CREPE + YAMNet pipeline can hang** silently on the 67-clip
  corpus. Workaround: `AURALIS_SKIP_CREPE=1`. Pitch falls back to
  `librosa.piptrack`.

## See also

- [Audio features](Audio-Features) — every feature with formula
- [Embedding methods](Embedding-Methods) — every track with
  intuition
- [Library curation](Library-Curation) — how clips are sourced
