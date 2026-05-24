# Embedding methods

Auralis ships **six 6D tracks** for every clip. Each one is a
different way of summarising "where in 6D space is the sound at frame
*i*". This page explains each method, when it shines, and when it
doesn't.

The available tracks are surfaced as `embedding_methods` in
`/api/library` and as the `tracks` array of `/api/clip/{id}/embedding`:

```json
{
  "embedding_methods": ["pca", "tsne", "umap", "tonnetz", "yamnet"],
  "tracks": [
    { "name": "features", "values": [...] },
    { "name": "pca",      "values": [...] },
    { "name": "tsne",     "values": [...] },
    { "name": "umap",     "values": [...] },
    { "name": "tonnetz",  "values": [...] },
    { "name": "yamnet",   "values": [...] }
  ]
}
```

Every track is min-max normalized to `[0, 1]` per axis, so any feature
can drive any role (X / Y / Z / color / size) in the visualization.

---

## 1. `features` — interpretable spectral subset

Six hand-curated scalar features stacked into a 6D vector:

1. spectral_centroid
2. spectral_rolloff
3. spectral_bandwidth
4. RMS
5. ZCR
6. spectral_flatness

**Strengths:** axes have physical meaning (you can say "this trail is
moving down the brightness axis"). Trivial to compute.
**Weaknesses:** correlated axes (centroid, rolloff and bandwidth move
together for many sounds). Doesn't separate timbres semantically.

**Best for:** debugging, demos, intuition-building, comparing two
clips along a known dimension.

## 2. `pca` — Principal Component Analysis

Solves

$$
\max_{w \in \mathbb{R}^d, \|w\| = 1} \mathrm{Var}(X w)
$$

iteratively for the top six directions of the corpus-wide MFCC
matrix `X` (shape `total_frames × 13`). Each new component is
orthogonal to the previous and captures the next-largest variance
direction.

**Strengths:** linear, deterministic, fast (sub-second on our corpus),
preserves global structure exactly.
**Weaknesses:** can't unwrap non-linear manifolds — if "speech" and
"music" lie on a curved surface in MFCC space, PCA flattens them
together.

**Best for:** when you trust your features and want a faithful linear
summary. The default for first exploration.

## 3. `tsne` — t-Distributed Stochastic Neighbor Embedding

van der Maaten & Hinton (2008). Defines pairwise probabilities

$$
p_{j|i} = \frac{\exp(-\|x_i - x_j\|^2 / 2\sigma_i^2)}
                  {\sum_{k \ne i} \exp(-\|x_i - x_k\|^2 / 2\sigma_i^2)}
$$

in the original space and matches them to a heavy-tailed Student-t
distribution `q` in the projected space by minimising

$$
\mathrm{KL}(P \| Q) = \sum_{i \ne j} p_{ij} \log \frac{p_{ij}}{q_{ij}}.
$$

scikit-learn's Barnes-Hut t-SNE caps `n_components` at 3, so we
**stack two 3D fits with different perplexities** to get a 6D
embedding. The two fits use different perplexity values (one local,
one global) so the resulting axes capture both fine-grained clusters
and broader topology.

**Strengths:** separates local clusters cleanly, often produces the
most "shapely" trails because similar timbres project to nearby
points.
**Weaknesses:** distances *between* clusters are not meaningful;
random init means re-runs differ; slow on large corpora.

**Best for:** finding clusters within a category (e.g., separating
species inside `birds`).

## 4. `umap` — Uniform Manifold Approximation and Projection

McInnes, Healy & Melville (2018). Frames dimensionality reduction as
building a fuzzy simplicial set in the input space and optimising a
low-dimensional fuzzy graph to match it via cross-entropy:

$$
\mathcal{L} = \sum_{e \in E}
  w_e \log \frac{w_e}{\hat w_e}
  + (1 - w_e) \log \frac{1 - w_e}{1 - \hat w_e}
$$

UMAP is much faster than t-SNE on medium corpora and supports
arbitrary `n_components` (we use 6 directly), preserves global
topology better, and supports out-of-sample inference.

**Strengths:** smooth global geometry, fast, single-pass to 6D,
often the prettiest trails on this corpus.
**Weaknesses:** slightly more parameters to tune
(`n_neighbors`, `min_dist`); slight non-determinism unless seeded.

**Best for:** general-purpose visualization. Often the best default
when the user isn't sure what they want to see.

## 5. `tonnetz` — Tonal Centroid Features (the natively-6D track)

Harte, Sandler & Gasser (2006), building on Chew's spiral array
(2002). Maps each chroma vector `c ∈ R^12` to a 6D tonal-centroid
space where harmonically related pitches land close together:

$$
T(c) = \Phi \cdot c, \qquad \Phi \in \mathbb{R}^{6 \times 12}
$$

The matrix `Φ` projects to three orthogonal circular subspaces
encoding **fifths**, **minor thirds**, and **major thirds**:

```
T = [
  cos(7πk/6),   sin(7πk/6),   ← fifth circle (axes fifth-x, fifth-y)
  cos(3πk/2),   sin(3πk/2),   ← minor-third circle
  2/3 cos(2πk/3), 2/3 sin(2πk/3) ← major-third circle
]_{k = 0..11}
```

**This is the only natively-6D track.** No projection needed — we
just read off the per-frame Tonnetz coordinates, run a corpus-wide
HPSS to denoise the chroma, and min-max normalize.

**Strengths:** axes have meaningful musical interpretation (movement
along the "fifths" axis = a fifth jump). Smooth trails on tonal
music; chord progressions trace recognisable shapes.
**Weaknesses:** non-tonal content (noise, percussion) sits near the
origin and looks static. By design.

**Best for:** music. See [Tonnetz explained](Tonnetz-Explained) for
a deeper dive.

## 6. `yamnet` — Pretrained deep AudioSet embeddings

Hershey et al. (2017). Pretrained CNN trained on AudioSet to classify
521 sound classes. Its penultimate layer produces 1024-D embeddings
every ~480 ms.

We:

1. Resample each clip to 16 kHz mono (YAMNet's hardcoded input).
2. Run YAMNet, getting `(num_yamnet_frames, 1024)`.
3. Nearest-neighbour upsample to the project hop (50 ms).
4. Across the corpus, fit a 6-component PCA on the upsampled
   `(total_frames, 1024)` matrix.
5. Split per-clip and min-max normalize.

The result is a 6D track that captures **category-level semantics**
(speech vs. music vs. animal vs. noise) much more cleanly than MFCC
projections, at the cost of coarser temporal granularity (480 ms
hops upsampled with nearest-neighbour, so the temporal resolution
inside that window is artificial).

**Strengths:** semantic embedding trained on 5 M+ sound clips;
clusters by acoustic category; well-maintained dependency.
**Weaknesses:** 480 ms hop is too coarse for fine sub-second
dynamics; heavy dependency (TF + Hub) on the pipeline side.

**Best for:** comparing across categories ("does a robin's song sit
near speech in YAMNet space?"). Gets dramatically better cluster
separation than MFCC-based methods.

## 7. `clap` — Contrastive Language-Audio Pretraining

Wu et al. (2023), `laion/clap-htsat-unfused`. CLAP is trained jointly
on audio + text such that a clip and its caption land near each other
in a shared 512-D embedding space. The audio side is a HTSAT
transformer encoder; the text side is a RoBERTa-style encoder. Both
produce vectors that live in the same metric space.

For the visualization we use only the **audio** side:

1. Resample each clip to 48 kHz mono (CLAP's required input rate).
2. Feed through the audio encoder, getting one 512-D vector per
   ~1 s window.
3. Broadcast each window's vector to every project hop (50 ms)
   within that window.
4. Across the corpus, fit a 6-component PCA on
   `(total_frames, 512)`.
5. Per-clip split + min-max normalize like the other tracks.

Phase 2 (not yet shipped) would expose the **text** side via a
`type-to-6D-point` UI: the user enters a natural-language prompt
("rolling thunder", "metallic clink", "high-pitched whistle"), the
text encoder maps it to 512-D, that vector gets projected through
the same fitted PCA, and the result is a single highlighted point
inside the 6D space. The user sees how each clip's trajectory
relates to that semantic anchor.

CLAP is an **optional** pipeline dependency (transformers + torch +
~600 MB model weights). When the deps are not installed
`try_clap()` returns None and the track is silently skipped — same
graceful-fallback pattern as YAMNet. The current production
deployment does NOT bundle the CLAP track because torch + the model
weights would balloon the production venv from ~30 MB to ~1.4 GB.
CLAP runs only during the offline data pipeline on the
developer workstation.

**Strengths:** semantically rich, allows text-to-audio projection
queries when phase 2 lands.
**Weaknesses:** heavy dependencies, 1 s temporal granularity
(coarser than YAMNet's 480 ms), opaque (unlike PCA there's no
direct musical interpretation of the axes).

**Best for:** text-anchored exploration once phase 2 ships;
otherwise behaves like a "richer YAMNet" for category separation.

## How to choose

| You want to... | Pick |
|---|---|
| ...understand axes physically | `features` |
| ...see linear structure faithfully | `pca` |
| ...zoom into local clusters within a category | `tsne` |
| ...balance global + local structure, fast | `umap` |
| ...visualise harmonic / chord movement on music | `tonnetz` |
| ...compare *categories* (speech vs music vs animal) | `yamnet` |
| ...explore via text prompts (when phase 2 ships) | `clap` |

The same clip looks different in each; switching between them in the
control panel is the most informative thing to do when first
exploring a new clip.

## Implementation pointers

- All MFCC-based methods are fitted in
  [`data-pipeline/compute_embeddings.py`](https://github.com/fsantibanezleal/CAOS_6D_Sounds/blob/main/data-pipeline/compute_embeddings.py).
- Tonnetz extraction lives in
  [`data-pipeline/extract_features.py`](https://github.com/fsantibanezleal/CAOS_6D_Sounds/blob/main/data-pipeline/extract_features.py)
  inside `extract_clip()`.
- YAMNet integration:
  [`data-pipeline/yamnet_embeddings.py`](https://github.com/fsantibanezleal/CAOS_6D_Sounds/blob/main/data-pipeline/yamnet_embeddings.py).
- CLAP integration:
  [`data-pipeline/clap_embeddings.py`](https://github.com/fsantibanezleal/CAOS_6D_Sounds/blob/main/data-pipeline/clap_embeddings.py).
- Manifest assembly + per-clip JSON writer:
  [`data-pipeline/build_manifest.py`](https://github.com/fsantibanezleal/CAOS_6D_Sounds/blob/main/data-pipeline/build_manifest.py).

## See also

- [Tonnetz explained](Tonnetz-Explained)
- [Audio features](Audio-Features) — what feeds each method
- [References](References) — bibliography
