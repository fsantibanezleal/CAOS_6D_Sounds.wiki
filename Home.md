# Auralis

**Real-time visualization of audio in a six-dimensional embedding space.**

Auralis turns each sound clip into a moving point in a six-dimensional
space and projects it onto a 3D canvas. Three of the dimensions become
**X / Y / Z** position, the fourth drives the **color**, the fifth the
**sphere size**, and the sixth is implicit **time** — past frames stay
visible with decreasing opacity, forming a fluid trail that paints the
structure of the sound.

> **Live app:** <https://auralis.fasl-work.com>
> **Source:** [`fsantibanezleal/CAOS_6D_Sounds`](https://github.com/fsantibanezleal/CAOS_6D_Sounds) (MIT)

---

## What this wiki covers

This wiki is the **deep technical documentation** for Auralis. The
in-repo `README.md` is the starting point for users; the wiki is for
anyone who wants to understand the math, the rendering, the data
pipeline, the curation choices, or the deployment topology.

| Page | What you'll find |
|---|---|
| [System architecture](System-Architecture) | The three layers (offline pipeline, FastAPI backend, React/R3F frontend) with diagrams |
| [Audio features](Audio-Features) | All 22 per-frame features + 2 clip-level scalars, with formulas and intuition |
| [Embedding methods](Embedding-Methods) | PCA, t-SNE, UMAP, Tonnetz, YAMNet, CLAP — what each produces and when to pick which |
| [Tonnetz explained](Tonnetz-Explained) | Deep dive on the tonal-centroid space (Harte et al. 2006) — the only natively-6D embedding |
| [Render modes](Render-Modes) | All 10 modes: Spheres, Smoke, Bursts, Constellation, Aurora, Comet (default), Tube, Galaxy, Flowfield, Light-painting + roadmap |
| [Visual mapping](Visual-Mapping) | How the user picks which dimension drives X/Y/Z/color/size, axis ranges, colormaps |
| [Recording and snapshots](Recording-And-Snapshots) | PNG snapshot + webm video recording from the canvas |
| [Cookbook](Cookbook) | Practical workflows: pretty starter, comparison, brand-coloured video, batch snapshots |
| [Library curation](Library-Curation) | Where the 67 clips come from, licensing, the broken-clip blacklist |
| [Data pipeline](Data-Pipeline) | Step-by-step: feature extraction → embedding fit → manifest writing |
| [API reference](API-Reference) | Every HTTP endpoint with payload shapes |
| [Local development](Local-Development) | Setting up the stack on macOS / Linux / Windows |
| [Deployment](Deployment) | Deploy pattern (systemd + nginx + Let's Encrypt) — generic, fork-friendly |
| [References](References) | Bibliography — every paper cited in the codebase |

## At a glance

| Layer | Stack |
|---|---|
| Backend | Python 3.12 · FastAPI · uvicorn |
| Frontend | TypeScript · React 18 · Vite · `@react-three/fiber` · zustand · react-i18next |
| Data pipeline (offline) | Python · librosa · scikit-learn · umap-learn · soundfile · (optional) crepe + tensorflow-hub |
| Storage | Static JSON + audio files committed to the repo |
| Deployment | systemd + nginx + Let's Encrypt on a small VPS |

## Live numbers (release 0.14.0)

| Metric | Value |
|---|---|
| Audio clips bundled | **102** |
| Categories | **11** (synthetic, birds, mammals, amphibians/reptiles, insects, nature, speeches, music, space, mechanical, underwater) with named subcategories |
| Per-frame features | **27** |
| Clip-level scalars | 2 (tempo BPM, key) |
| 6D embedding tracks | **7** (features, PCA, t-SNE, UMAP, Tonnetz, YAMNet, CLAP) — all seven are computed by the offline pipeline and served on every clip |
| Render modes | **10** (Spheres, Smoke, Bursts, Constellation, Aurora, Comet, Tube, Galaxy, Flowfield, Light-painting) |
| Interactive controls | Playback speed slider (0.25×..4×) + preserve-pitch toggle (release 0.11.0) |
| Export formats | PNG snapshot + webm video (canvas.captureStream, optional audio mux) |
| Total audio assets | ~50 MB (each clip ≤ 24 MB) |
| Total embeddings | ~75 MB (gzipped: ~20 MB) |
| Production runtime venv | ~30 MB (no librosa / TF in production — pipeline runs on dev workstation) |
| Bundle on the wire (gzipped) | ~360 KB across 7 chunks (App ~28 KB gzipped, Three.js ~208 KB gzipped, i18n ~18 KB gzipped) |

## Idea origin

The visual idea: pick any 6D vector from a sound clip, map 4 of its
components to X / Y / Z + color, drive the sphere size with a fifth,
and use the sixth as time so past frames trail behind. The embedding
methods (PCA / t-SNE / UMAP / Tonnetz / YAMNet / CLAP) are how we
*get* a meaningful 6D vector for each frame — see
[Embedding methods](Embedding-Methods).

## License

* **Code:** MIT — see `LICENSE`.
* **Audio assets:** each clip retains its original license. See
  [`ATTRIBUTION.md`](https://github.com/fsantibanezleal/CAOS_6D_Sounds/blob/main/ATTRIBUTION.md)
  for the per-clip breakdown. Most clips are CC-BY-SA; a few are
  CC-BY-NC-SA (NC restricts commercial redistribution).
