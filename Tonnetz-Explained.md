# Tonnetz explained

The **Tonnetz** (German for "tone network") is a planar geometric
representation of pitch where consonant intervals — fifths, major
thirds, minor thirds — become straight lines. Euler sketched it in
1739 to think about temperament; Riemann formalised it in the 19th
century to think about harmony; Harte, Sandler & Gasser (2006)
turned it into a 6-component vector that's perfect for visualising
music in real time.

Auralis ships it as the only **natively-6D embedding track**. No
PCA, no t-SNE — every audio frame's chroma vector is mapped directly
into the 6D tonal-centroid space.

## The three circles

The 6D space is built from three orthogonal **circular subspaces**:

| Axis pair | What it encodes |
|---|---|
| `fifth-x, fifth-y` | Movement around the **circle of fifths** (C → G → D → A → ...) |
| `minor3-x, minor3-y` | Movement around the **circle of minor thirds** (C → Eb → Gb → A) |
| `major3-x, major3-y` | Movement around the **circle of major thirds** (C → E → G♯) |

Each pair `(x, y)` is a unit-circle representation of a chromatic
position. Rotating ¼ of the way around the fifth circle moves you
**three perfect fifths** in pitch (e.g., C → A). Rotating ¼ of the
way around the major-third circle moves you a **major third**
(C → E).

## The math

For each chroma class `k ∈ {0, ..., 11}` (C=0, C♯=1, ..., B=11):

$$
\Phi[\,:\,, k] =
\begin{bmatrix}
\sin\!\left(\tfrac{7 \pi k}{6}\right) \\
\cos\!\left(\tfrac{7 \pi k}{6}\right) \\
\sin\!\left(\tfrac{3 \pi k}{2}\right) \\
\cos\!\left(\tfrac{3 \pi k}{2}\right) \\
\tfrac{1}{2} \sin\!\left(\tfrac{2 \pi k}{3}\right) \\
\tfrac{1}{2} \cos\!\left(\tfrac{2 \pi k}{3}\right)
\end{bmatrix}
$$

The Tonnetz vector for a chroma frame `c ∈ R^12` is just

$$
T(c) = \Phi \cdot c \in \mathbb{R}^6.
$$

Three notes that form a major chord (e.g., C-E-G) all sit *near each
other* in the major-third + fifth subspaces, so the Tonnetz vector
of "C major" is a clean point. A sequence of chords becomes a smooth
trajectory.

## Why this is useful for visualization

Plain chroma puts the 12 pitch classes equally far apart — there's
no sense that C and G are "close" while C and F♯ are "far". The
Tonnetz **encodes that closeness geometrically**: notes a fifth
apart are rotated 30° on the fifth circle, so a I-V chord progression
is a 30° step in the fifth-x/fifth-y plane.

For a clip:

- **Sustained chord** → trail collapses to a point.
- **Chord progression** → trail traces an angular polygon on the
  fifth circle.
- **Modulation between keys** → trail jumps to a far region of the
  fifth circle.
- **Noise / percussion** → trail wanders near the origin (chroma is
  near-uniform → projection is near zero).
- **Solo melody on a single key** → trail traces small arcs locally
  while remaining biased toward the key's centre.

## Pre-processing in our pipeline

The chroma we feed Tonnetz must be from the **harmonic component**
of HPSS, not the raw signal — otherwise transients and percussion
add noise:

```python
y_harm = librosa.effects.harmonic(y)
chroma = librosa.feature.chroma_stft(S=stft, sr=sr, ...)  # raw chroma
tonnetz = librosa.feature.tonnetz(y=y_harm, sr=sr, chroma=chroma).T
```

After per-axis min-max normalisation to `[0, 1]`, the result lives
alongside the other 6D tracks.

## Default axis assignment

When the user picks the `tonnetz` track, the dropdowns automatically
populate with:

| Role | Default dim |
|---|---|
| X | `fifth-x` |
| Y | `fifth-y` |
| Z | `minor3-x` |
| color | `minor3-y` |
| size | `major3-x` |
| time | `major3-y` (implicit) |

That choice puts the most-musically-significant axis (fifth movement)
on the front-facing X/Y plane.

## When Tonnetz "lights up"

Try these clips:

| Clip | What you'll see |
|---|---|
| `music-bach-cello-prelude` | Long arcs along the fifth axis as the prelude moves through key centres |
| `music-vivaldi-spring-allegro` | Tighter loops — Vivaldi stays in E major most of the time |
| `music-mozart-symphony-19` (removed in 0.3.0; bring it back later) | Wider sweeps with clear modulations |
| `music-pentatonic-c` | Five-vertex polygon (one per scale degree) |
| `music-gregorian-chant` | Slow, tight clusters in modal regions |
| `music-bach-violin-allemanda` | Dense fast-moving loops |
| Any `bird-*` or `mammal-*` | Trail collapses near origin (no harmonic content) |

## What it does NOT capture

Tonnetz is *only* about pitch class and chord. It does not encode:

- timbre (a violin and a flute playing the same chord land at the
  same Tonnetz point — pick `yamnet` to separate them)
- rhythm (Tonnetz is per-frame; tempo is a separate clip-level scalar)
- loudness (drive `size` from the RMS feature if you want loudness in
  the visual)

This is by design — Tonnetz is the **harmonic** axis, complementary
to the MFCC-based methods which capture timbre and the YAMNet method
which captures category.

## See also

- [Embedding methods](Embedding-Methods) — the other 5 tracks
- [Audio features](Audio-Features) — chroma is one of the inputs
- [References](References) — Harte 2006 + Chew 2002 + Riemann
