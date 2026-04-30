# Audio features

Auralis extracts **27 scalar features per audio frame** plus **2
clip-level scalars**. Frames are 100 ms long with a 50 ms hop, so a
1 s clip produces 20 frames at 22 050 Hz mono.

This page documents every feature with its formula, the intuition
behind it, and what kind of axis it makes in the 6D viz.

## Time domain

### `rms` — Root-mean-square energy

$$
\mathrm{RMS}_i = \sqrt{\frac{1}{N} \sum_{n=0}^{N-1} x_i[n]^2}
$$

The most basic loudness proxy. High during loud sections, near zero
during silence. Range: typically `[0, 0.5]` for normalized audio.

### `loudness_db` — Loudness in decibels

$$
L_i = \mathrm{clip}\!\left(20 \log_{10}(\mathrm{RMS}_i),\ -80,\ 0 \right)
$$

A perceptual proxy in the dB scale. Not a full ITU-R BS.1770 LUFS
implementation, but enough for a meaningful axis. Range: `[-80, 0]`.

### `zero_crossing_rate` — ZCR

Fraction of consecutive sample pairs in the frame that flip sign.
High for noisy / unvoiced sounds, low for pure tones.

$$
\mathrm{ZCR}_i = \frac{1}{N-1} \sum_{n=1}^{N-1} \mathbb{1}\!\left[x_i[n-1]\, x_i[n] < 0\right]
$$

Useful for separating speech (mid ZCR), music (low-mid), white noise
(very high), and synthesizer tones (very low).

## Spectral shape

For frame `i` the magnitude spectrum is `S_i[k] = |STFT_i[k]|`. Let
`f[k]` be the centre frequency of bin `k`.

### `spectral_centroid` — centre of mass

$$
C_i = \frac{\sum_k f[k]\, S_i[k]}{\sum_k S_i[k]}
$$

The "brightness" of the sound. Speech: ~500–2000 Hz. Cymbals:
8000+ Hz. Bass guitar: ~100 Hz.

### `spectral_rolloff` — energy concentration

The frequency below which 85 % of the spectral energy is contained:

$$
R_i = \min\!\left\{ f_r : \sum_{k:f[k] \le f_r} S_i[k]^2 \ge 0.85 \sum_k S_i[k]^2 \right\}
$$

Insensitive to gain; more robust to dynamics than centroid.

### `spectral_bandwidth` — width around centroid

$$
B_i = \sqrt{\frac{\sum_k (f[k] - C_i)^2 \, S_i[k]}{\sum_k S_i[k]}}
$$

Tonal content has narrow bandwidth (energy concentrated near the
fundamental + a few harmonics); noise has wide bandwidth.

### `spectral_flatness` — Wiener entropy

$$
F_i = \frac{\exp\!\left(\frac{1}{K} \sum_k \log S_i[k]\right)}{\frac{1}{K} \sum_k S_i[k]}
$$

Geometric mean over arithmetic mean. Close to 1 for white noise
(uniform spectrum), close to 0 for tonal content (peaky spectrum).

### `spectral_contrast_mean` — peak-to-valley ratio

Average peak-to-valley ratio across log-spaced sub-bands. High for
harmonic music (clear peaks at the fundamental + harmonics + clear
valleys); low for diffuse / noisy textures.

We average across bands to produce a single per-frame scalar.

### `spectral_entropy` — Shannon entropy of the spectrum

$$
H_i = -\sum_k \tilde S_i[k] \log_2 \tilde S_i[k], \qquad
\tilde S_i[k] = \frac{S_i[k]^2}{\sum_j S_i[j]^2}
$$

Normalised by `log_2(K)` to live in `[0, 1]`. High entropy = noise-
like; low entropy = energy concentrated in a few bins.

### `spectral_skewness`, `spectral_kurtosis` — 3rd / 4th moments

Treating bin index as the random variable weighted by the normalised
spectrum:

$$
\mathrm{skew}_i = \frac{m_3}{\sigma^3}, \qquad
\mathrm{kurt}_i = \frac{m_4}{\sigma^4} - 3
$$

* Skewness < 0 → energy concentrated in higher bins (tilt-down).
* Skewness > 0 → lower bins dominate.
* Excess kurtosis > 0 → peakier-than-Gaussian distribution (a
  formant or fundamental dominates).

### `spectral_irregularity` — Krimphoff jaggedness

$$
I_i = \frac{\sum_k \bigl(S_i[k+1] - S_i[k]\bigr)^2}{\sum_k S_i[k]^2}
$$

(Krimphoff, 1994.) Sum of squared differences between consecutive
bin amplitudes, normalised by total spectral energy. Reads as "how
jagged is the amplitude envelope between adjacent bins". High for
inharmonic / noisy content; low for smooth tonal envelopes where
adjacent bins have similar magnitudes.

## Sub-band energies (linear)

Per-frame RMS energy in four octave-spaced bands:

| Feature | Range (Hz) |
|---|---:|
| `energy_low` | 0–250 |
| `energy_mid_low` | 250–1000 |
| `energy_mid_high` | 1000–4000 |
| `energy_high` | 4000–Nyquist |

Useful when the user wants axes that map to "bass-iness" or
"brightness" robustly to overall volume changes — these are
*localised* energy measurements rather than global gain.

## Mel-band energies (perceptual)

Four additional bands computed via librosa's mel filterbank (80
mel bins grouped into 4 equal-width sub-bands), each square-rooted
to give a per-frame RMS-like value.

| Feature | Approx range (Hz at 22050 Hz sample rate) |
|---|---:|
| `mel_band_0` | 0–500 (lowest mel quartile) |
| `mel_band_1` | 500–1500 |
| `mel_band_2` | 1500–4000 |
| `mel_band_3` | 4000–Nyquist |

Why both linear and mel? The linear bands map cleanly to "audible
Hz", which is intuitive when picking an axis. The mel bands are
**perceptually uniform** — equal mel distance corresponds to equal
*pitch perception*, which matches better with how humans interpret
spectral content. Mel bands typically give cleaner separation
between mid-range timbres than the linear bands do.

## Pitch + harmonic content

### `dominant_pitch`, `pitch_confidence`

Either via **CREPE** (deep model, 0..1 calibrated confidence) when
the pipeline is run with the heavy dependencies, or via
**`librosa.piptrack`** (peak-of-spectrum) as the lightweight
fallback. CREPE on a synthetic 440 Hz pure tone produces a median
estimate of 440.4 Hz; piptrack returns a noisy peak.

Pitch is silenced (set to 0) for frames with confidence below 0.3 to
avoid spurious pitch contours dominating the visualization.

### `chroma_dominant`

Index of the strongest of the 12 chroma bins per frame, divided by
11 to live in `[0, 1]`. Gives a coarse "which note class is loudest
right now" axis. For tonal music this traces a melodic line; for
noise it's near-uniform.

### `harmonic_ratio`

Per-frame share of energy in the harmonic component of an HPSS
decomposition:

$$
r_i = \frac{\sum_k H_i[k]^2}{\sum_k H_i[k]^2 + \sum_k P_i[k]^2}
$$

* `r ≈ 1` for tonal / sustained pitched content.
* `r ≈ 0` for transients / noise.
* Drums: low r. Singing voice: high r. Cymbal hit: low r.
  Sustained note on a violin: very high r.

## Rhythm

### `tempo_proxy`

Rolling standard deviation of the onset envelope over an 8-frame
window. A coarse, per-frame indicator of "rhythmic activity" without
committing to a global BPM. Spikes around onsets.

### `onset_strength`

Half-rectified spectral flux summed across bands. Each onset (note
attack, drum hit, consonant burst) produces a peak.

### `onset_density`

Number of detected onset peaks in a 1-second sliding window centred
on the current frame, in onsets/s. Reads as "rhythmic density now".

### `tempo_bpm` (clip-level)

Global tempo estimate via `librosa.feature.tempo` on the onset
envelope. One number per clip. Range: typically `[40, 240]` BPM.

### `key` (clip-level)

Estimated via the **Krumhansl-Schmuckler key-finding algorithm**:
the mean chroma vector across the clip is correlated with each
rotated copy of the standard major and minor profiles, and the
highest correlation wins. Output: `(pitch_class ∈ 0..11, mode ∈
{minor, major})`.

## Default axis assignments

The interpretable "features" 6D track surfaces six of these in a
pre-curated order:

1. spectral_centroid → X
2. spectral_rolloff → Y
3. spectral_bandwidth → Z
4. RMS → colour
5. ZCR → size
6. spectral_flatness → time (implicit)

The user can re-assign any feature to any role via the right panel.

## See also

- [Embedding methods](Embedding-Methods) — how all 22 features
  collapse to a 6D space for visualization
- [Tonnetz explained](Tonnetz-Explained) — the only natively-6D track
- [References](References) — papers behind every feature
