# Local development

This page is the recipe for booting Auralis on a fresh workstation.

## Prerequisites

* **Python 3.12+** (for backend + pipeline)
* **Node.js 22+** with pnpm 10+ (for frontend)
* **Git** (with credential.helper for HTTPS GitHub)
* Optional but recommended: **Git Bash** on Windows for parity with
  the bash scripts; **PowerShell 5.1+** is also supported via the
  parallel `.ps1` scripts.

## One-shot setup

```powershell
# Windows / PowerShell:
git clone https://github.com/fsantibanezleal/CAOS_6D_Sounds
cd CAOS_6D_Sounds

.\scripts\local.ps1 dev
# → spawns the backend on :8104 and the Vite dev server on :5173
```

```bash
# macOS / Linux / Git Bash:
git clone https://github.com/fsantibanezleal/CAOS_6D_Sounds
cd CAOS_6D_Sounds

./scripts/local.sh dev
```

`local.{ps1,sh} dev` will:

1. Create `.venv` if missing, install backend deps from `requirements.txt`.
2. Create `frontend/node_modules` if missing, run `pnpm install`.
3. Start `uvicorn app.main:app --reload --host 127.0.0.1 --port 8104`
   in the background.
4. Start `pnpm dev` in `frontend/` on port 5173.

Open <http://localhost:5173> in a browser. The Vite dev server
proxies `/api`, `/audio`, `/health` to `:8104`.

## All the local subcommands

| Command | Effect |
|---|---|
| `local dev` | Backend + Vite dev server (default) |
| `local build` | Build the frontend bundle into `frontend/dist/` |
| `local preview` | Build + serve via FastAPI alone (production-like) |
| `local ingest` | Run the full data pipeline |
| `local seed` | Generate synthetic seed clips + run the pipeline |
| `local clean` | Remove build outputs and caches |
| `local stop` | Kill local Python and Node processes |
| `local help` | Show the help message |

Both `scripts/local.ps1` and `scripts/local.sh` expose the **same**
subcommands. Use whichever shell is more comfortable.

## Layout

```
CAOS_6D_Sounds/
├── app/                 # FastAPI backend (Python 3.12)
│   ├── main.py
│   ├── config.py
│   ├── models/          # pydantic schemas
│   ├── routers/         # /api/library, /api/clip, /audio
│   └── services/        # manifest cache
├── frontend/            # Vite + React + R3F SPA
│   ├── src/
│   │   ├── components/  # SoundLibrary, Visualization6D,
│   │   │                # SmokeTrail, ControlPanel, ...
│   │   ├── lib/         # api client, colormaps, audio bus,
│   │   │                # smokeMaterial, snapshot
│   │   ├── store/       # zustand store
│   │   └── i18n/        # es.json + en.json
│   └── package.json
├── data-pipeline/       # offline feature + embedding generation
│   ├── extract_features.py
│   ├── compute_embeddings.py     # PCA / t-SNE / UMAP + projection-persist helpers
│   ├── synthetic_seeds.py
│   ├── curated_downloads.py      # incl. ffmpeg transcoding for OGG/FLAC
│   ├── yamnet_embeddings.py
│   ├── clap_embeddings.py        # optional CLAP audio + text encoders
│   ├── build_manifest.py
│   ├── wm_search.py
│   └── ingest.py
├── data/
│   ├── sounds/<category>/<id>.{ogg,oga,mp3,...}
│   ├── embeddings/<id>.json
│   ├── projections/<method>.json # PCA mean + components + ranges (#48 prep)
│   └── manifest.json
├── deploy/              # systemd unit + nginx vhost + setup.sh + update.sh
├── scripts/             # local.ps1 + local.sh
├── docs/                # architecture, theory, history, svg/
├── tests/
├── ATTRIBUTION.md
├── LICENSE
├── README.md
└── requirements.txt
```

## Running tests

### Backend (Python)

```bash
PYTHONPATH=. .venv/bin/pytest tests/ -q
# or, Windows / PowerShell
PYTHONPATH=. .venv\Scripts\python.exe -m pytest tests\ -q
```

The suite ships with 22 tests across two modules:

**`tests/test_smoke.py`** — 5 happy-path tests that boot the FastAPI
app and hit every public endpoint. Verify `/health`, `/api/library`,
`/api/clip/{id}`, `/api/clip/{id}/embedding`, and `/audio/{id}` work
for the first manifest clip.

**`tests/test_endpoints.py`** — 11 negative-path + invariant tests:
404 on unknown ids, every track agrees on `num_frames`, every
declared embedding method appears in each clip's payload, audio
content-type matches extension, unique clip ids in the catalog, no
empty titles in either locale, projection-model JSON schema check.

**`tests/test_pipeline_helpers.py`** — 6 tests for the data-pipeline
helpers (PCA persist + ffmpeg transcoding detection). Skipped in the
lean backend venv (no numpy / scikit-learn there); run them with
the pipeline venv:

```bash
.venv-pipeline\Scripts\python.exe -m pytest tests\test_pipeline_helpers.py -v
```

### Frontend (TypeScript)

```bash
cd frontend
pnpm test            # vitest run, watches not — for CI / one-shot
pnpm test:watch      # for development
```

Currently covers the foundational `lib/` helpers:
- `frameMap.test.ts` — 11 tests on `buildFrameMap` + `computeWindow`
  (axis mapping, defensive NaN-prevention, trail-window math)
- `urlState.test.ts` — 23 tests on the shareable-URL codec (round
  trip, validation hardening, render-mode whitelist parity)

## Frontend type-check + production build

```bash
cd frontend
pnpm typecheck      # tsc -b --noEmit; should be silent on success
pnpm build          # produces frontend/dist/
```

Bundle is split via Rollup `manualChunks` so Three.js sits in its
own chunk:

| Chunk | Approx size (gzip) |
|---|---:|
| `index.js` (app code) | 16 KB |
| `react.js` | 34 KB |
| `react-dom.js` | 42 KB |
| `i18n.js` | 19 KB |
| `three.js` | 192 KB |
| `vendor.js` | 2 KB |

## i18n

Strings live in `frontend/src/i18n/en.json` and `es.json`. Add a key
to **both** files; the frontend defaults to Spanish but exposes a
language switcher in the header. Keys use dot-notation (e.g.
`viz.smoke_density`).

## Hot reload

Both `uvicorn --reload` and `pnpm dev` watch their source trees, so
changes to `app/*.py` reload the backend and changes to `frontend/src/*`
HMR-update the SPA in the browser.

## Common issues

* **CORS errors during dev** — make sure the Vite dev port (5173) is
  in `ALLOWED_ORIGINS`. The default `.env` already includes it.
* **`No module named 'app'`** — run from the repo root with
  `PYTHONPATH=.`.
* **`pnpm: command not found`** — install via `npm install -g pnpm@10`
  or use `npm` (the scripts fall back to `npm run dev`).
* **WebGL doesn't render** — open the browser DevTools console;
  some GPUs disable WebGL by default. Try Chrome with hardware
  acceleration enabled.

## Pipeline development (heavy, optional)

If you want to regenerate `data/manifest.json` and the per-clip
embedding JSONs locally, you need a separate venv with the heavy
ML deps (numpy, scikit-learn, librosa, umap-learn, and the optional
deep encoders).

```powershell
python -m venv .venv-pipeline
.\.venv-pipeline\Scripts\Activate.ps1
pip install --upgrade 'setuptools<81'
pip install -r data-pipeline\requirements.txt

# Optional deep models (heavy):
#   tensorflow + tensorflow-hub ~~ 400 MB  → enables YAMNet track
#   torch + transformers + clap weights ~~ 1.4 GB → enables CLAP track
#   crepe ~~ 134 MB                       → more accurate pitch detection
pip install --no-build-isolation --no-deps crepe
pip install hmmlearn tensorflow tensorflow-hub
pip install torch transformers --index-url https://download.pytorch.org/whl/cpu
```

Then:

```powershell
.\scripts\local.ps1 ingest
```

YAMNet and CLAP are detected at runtime — if the deps are missing or
the model can't be loaded, the corresponding track is skipped
silently and the manifest's `embedding_methods` reports only what
was produced.

See [Data pipeline](Data-Pipeline) for the full runbook.

## See also

- [Deployment](Deployment) — once you've made changes, how to ship
- [API reference](API-Reference) — the endpoints exposed
- [System architecture](System-Architecture) — the bigger picture
