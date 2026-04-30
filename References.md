# References

Curated bibliography for everything that's cited in the Auralis
codebase or the wiki. Organised by topic.

## Dimensionality reduction

- **PCA** — Pearson, K. (1901). *On lines and planes of closest fit
  to systems of points in space.* Philosophical Magazine, 2(11),
  559–572.

- **t-SNE** — van der Maaten, L., & Hinton, G. (2008). *Visualizing
  data using t-SNE.* Journal of Machine Learning Research, 9(86),
  2579–2605.
  [pdf](https://www.jmlr.org/papers/volume9/vandermaaten08a/vandermaaten08a.pdf)

- **UMAP** — McInnes, L., Healy, J., & Melville, J. (2018). *UMAP:
  Uniform Manifold Approximation and Projection for Dimension
  Reduction.* arXiv:1802.03426.
  [arXiv](https://arxiv.org/abs/1802.03426) ·
  [docs](https://umap-learn.readthedocs.io/)

- **Survey** — Espadoto, M., Martins, R. M., Kerren, A., Hirata, N.
  S. T., & Telea, A. C. (2021). *Toward a Quantitative Survey of
  Dimension Reduction Techniques.* IEEE TVCG.

- **2025 review** — *Comprehensive review of dimensionality reduction
  algorithms: challenges, limitations, and innovative solutions.*
  PeerJ Computer Science (2025).

## Audio features

- **MFCCs** — Logan, B. (2000). *Mel Frequency Cepstral Coefficients
  for Music Modeling.* ISMIR.

- **Spectral descriptors** — Peeters, G. (2004). *A large set of
  audio features for sound description (similarity and
  classification) in the Cuidado project.* IRCAM.

- **Pitch tracking** — De Cheveigné, A., & Kawahara, H. (2002).
  *YIN, a fundamental frequency estimator for speech and music.*
  Journal of the Acoustical Society of America, 111(4), 1917–1930.

- **CREPE** — Kim, J. W., Salamon, J., Li, P., & Bello, J. P. (2018).
  *CREPE: A Convolutional Representation for Pitch Estimation.*
  ICASSP. [arXiv](https://arxiv.org/abs/1802.06182) ·
  [github](https://github.com/marl/crepe)

- **librosa** — McFee, B., et al. (2015). *librosa: Audio and Music
  Signal Analysis in Python.* Proceedings of the 14th Python in
  Science Conference.

- **HPSS** — Fitzgerald, D. (2010). *Harmonic/percussive separation
  using median filtering.* DAFX.

## Tonal / harmonic spaces

- **Tonnetz / Tonal Centroid** — Harte, C., Sandler, M., & Gasser,
  M. (2006). *Detecting Harmonic Change in Musical Audio.* AMCMM.
  [acm](https://dl.acm.org/doi/10.1145/1178723.1178727)

- **Spiral Array** — Chew, E. (2002). *The Spiral Array: An Algorithm
  for Determining Key Boundaries.* ICMAI.

- **Krumhansl-Schmuckler key-finding** — Krumhansl, C. L., &
  Schmuckler, M. A. (1986). *Key-finding algorithm.* (As used in
  ``librosa.feature`` chroma-based key estimation.)

- **Tonal harmony** — Riemann, H. (1880). *Skizze einer neuen Methode
  der Harmonielehre.* Historical roots of the Tonnetz.

## Deep audio embeddings

- **YAMNet** — Hershey, S., et al. (2017). *CNN Architectures for
  Large-Scale Audio Classification.* ICASSP. The model used by the
  ``yamnet`` track in our pipeline.
  [TF Hub](https://tfhub.dev/google/yamnet/1)

- **AudioSet** — Gemmeke, J. F., et al. (2017). *Audio Set: An
  ontology and human-labeled dataset for audio events.* ICASSP. The
  corpus YAMNet (and OpenL3 / PANNs) was trained on.

- **OpenL3** — Cramer, J., Wu, H.-H., Salamon, J., & Bello, J. P.
  (2019). *Look, Listen, and Learn More: Design Choices for Deep
  Audio Embeddings.* ICASSP. Considered for Auralis but rejected
  because OpenL3's setup.py uses the deprecated `imp` module
  (removed in Python 3.12).
  [github](https://github.com/marl/openl3)

- **PANNs** — Kong, Q., Cao, Y., Iqbal, T., Wang, Y., Wang, W., &
  Plumbley, M. D. (2020). *PANNs: Large-Scale Pretrained Audio
  Neural Networks for Audio Pattern Recognition.* arXiv:1912.10211.
  [arXiv](https://arxiv.org/abs/1912.10211)

- **PaSST** — Koutini, K., Schlüter, J., Eghbal-zadeh, H., & Widmer,
  G. (2022). *Efficient Training of Audio Transformers with
  Patchout.*
  [pdf](https://proceedings.mlr.press/v166/koutini22a/koutini22a.pdf)

## Visualization with audio

- **Real-time sound viz via clustering** — Vidiella, B., Borrelly,
  J. J., & Sayama, H. (2021). *Real-time Sound Visualization via
  Multidimensional Clustering and Projections.* ICAIT.
  [acm](https://dl.acm.org/doi/10.1145/3468784.3471604)

- **Comparative analysis** — Fedden, L. *Comparative Audio Analysis
  with WaveNet, MFCCs, UMAP, t-SNE and PCA.* (Practical reference
  for tuning perplexity and `n_neighbors` on audio data.)

- **Sound-AI** — *Sound-AI: A Pedagogical Tool for Exploring AI in
  Audio and Bioacoustic Research.* AAAI 2025. Pedagogical pipeline
  that combines MFCC / OpenL3 + PCA / t-SNE / UMAP — closely aligned
  with Auralis's design choices.

## Sound corpora

- **xeno-canto** — Citizen-science bird recordings.
  Licensed CC-BY-NC-SA per recording.

- **Wikimedia Commons audio** — Public-domain and CC-licensed audio.
  The bulk of our curated library.

- **Internet Archive** — Large public-domain audio archive
  (speeches, vintage music, NASA recordings).

- **NASA Audio Collection** — NASA-produced material is public
  domain unless otherwise noted; the source for our ``space``
  category.

- **Free Music Archive** — Creative Commons-licensed music.

## Three.js / WebGL technique

- **Three.js docs** — <https://threejs.org/docs/>.

- **InstancedMesh** — Three.js feature added in r118 that ships
  per-instance matrices in a single draw call. The Auralis 6D
  spheres + smoke modes both use it.

- **`vertexAlphas`** — Three.js material flag (r0.151+) that lets a
  4-component `color` BufferAttribute carry per-vertex alpha. We use
  this on the trail polyline.

- **`@react-three/fiber`** — React renderer for Three.js. Used here
  for declarative scene-graph code at 60 fps with thousands of
  instances.

- **`@react-three/drei`** — Helper components (Grid, OrbitControls).

## Colormaps

- **viridis / magma / plasma / inferno / cividis** — matplotlib
  default LUTs, BSD-compatible
  ([matplotlib license](https://github.com/matplotlib/matplotlib/blob/main/LICENSE)).

- **turbo** — Mikko's "Turbo" colormap (Apache 2.0, Google Research).

- **RdBu** — ColorBrewer diverging palette (Cynthia Brewer, Apache
  2.0).

## See also

- [`docs/references.md`](https://github.com/fsantibanezleal/CAOS_6D_Sounds/blob/main/docs/references.md)
  — same bibliography in the in-repo docs
- [`ATTRIBUTION.md`](https://github.com/fsantibanezleal/CAOS_6D_Sounds/blob/main/ATTRIBUTION.md)
  — per-clip licensing for every audio asset
