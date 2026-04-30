# Visual mapping

Auralis turns a 6D vector into a frame on screen. This page
documents exactly how that happens and the controls the user has.

## The 5 visual roles

For each frame, the 6D vector `v = [v₁, v₂, v₃, v₄, v₅, v₆]` is split
across five roles plus implicit time:

| Role | Default dim | Range | Effect |
|---|---|---|---|
| **X** | 1st | `[-1.5, +1.5]` world | World-x position of the sphere/cloud |
| **Y** | 2nd | `[-1.5, +1.5]` world | World-y |
| **Z** | 3rd | `[-1.5, +1.5]` world | World-z |
| **Color** | 4th | colormap lookup | RGB sampled from the active colormap |
| **Size** | 5th | `[sphereMin, sphereMax]` | Sphere radius / smoke puff radius |
| **Time** (implicit) | 6th | frame index | Trail age — older frames fade out |

The user can re-assign any dimension to any role via the dropdowns
in the right control panel. The mapping is applied **live** — change
it while the audio plays.

## Coordinate transformation

Every embedding track is min-max normalized to `[0, 1]` per axis (in
the data pipeline). The frontend converts that to world coordinates:

$$
\mathrm{world}_{\{x, y, z\}} = (v_{\{1, 2, 3\}} \cdot 2 - 1) \cdot R, \qquad R = 1.5
$$

So the entire 6D space lives inside the unit cube `[-1.5, +1.5]³` in
world units. The default camera sits at `(3.6, 2.4, 4.0)` looking at
the origin.

## Colormaps

Seven perceptually-uniform colormaps are available:

| Colormap | Family | When to use |
|---|---|---|
| **viridis** | sequential | default, maximum perceptual uniformity |
| **magma** | sequential | dark-to-bright purple → orange |
| **plasma** | sequential | dark-to-bright pink → yellow |
| **inferno** | sequential | dark-to-bright black → yellow |
| **cividis** | sequential | colourblind-safe |
| **turbo** | sequential | Google's improved jet |
| **rdbu** | diverging | red ↔ blue, useful when "0.5" is a meaningful midpoint |

Colormaps are stored as 16-stop tables in
[`lib/colormaps.ts`](https://github.com/fsantibanezleal/CAOS_6D_Sounds/blob/main/frontend/src/lib/colormaps.ts);
runtime sampling is linear interpolation. A `Reverse` checkbox flips
the mapping (useful for diverging palettes).

## Trail mechanics

The fundamental concept is a **moving visibility window** around the
audio cursor:

```
                 trailFrames frames
         ┌─────────────────────────────┐
         │                             │
   ··· · · · · · · · ● · · · · · · · · ···
                                       ↑
                                    cursor
                              (current audio time)
```

- Every useFrame tick computes
  `cursor = floor(currentTime / hopSeconds)`.
- The visible window is `[max(0, cursor − trailFrames + 1), cursor]`.
- Frames inside the window are drawn with alpha decaying linearly
  from 1.0 (at the cursor) to 0.0 (at the tail).
- Frames outside the window are hidden (instance scale = 0 + alpha = 0).

The `trailSeconds` slider controls `trailFrames`:
`trailFrames = trailSeconds / hopSeconds`. Default: 4 s = 80 frames.

## Drawing the trail

In **Spheres** mode (default):

1. For each frame in the window, write its world position + colour +
   size + alpha into a custom `instanceRgba` + matrix attribute on a
   single `InstancedMesh`. The custom shader uses the alpha channel
   for real per-instance transparency.
2. A 3D polyline (`THREE.Line` with `vertexColors + vertexAlphas`)
   connects the active frames in order, with the same age-fade alpha.

In **Smoke** mode (released 0.4.0):

1. Each frame emits `density` (default 8) billboarded particles.
2. Particle positions = frame centre + initial random offset +
   `velocity * age`. Particles drift outward.
3. All particles are rendered with **additive blending** + a soft
   gaussian texture, so overlapping clouds visually merge.
4. No polyline — the cloud's continuity comes from overlap.

See: [Render modes](Render-Modes) for the full list and
implementation details.

## Cross-clip overlay (silhouette)

The user can pin a *second* clip as a comparison. That clip's full
trail is drawn as a static, low-alpha **silhouette** behind the
primary (animated) trail. The comparison clip:

- is drawn for **all** of its frames, not just a windowed slice
- uses a **fixed, low** alpha (`SILHOUETTE_ALPHA = 0.18`)
- is **smaller** by 0.55× than its normal sphere size (so it reads
  as background)
- shares the same axis mapping as the primary, so the comparison
  is meaningful

A **swap** button (⇄) flips primary ↔ comparison so you can see the
other clip animated. Currently silhouette mode is implemented for
Spheres only — Smoke silhouette is on the roadmap.

## Camera + scene

- **Default camera:** `(3.6, 2.4, 4.0)` with FOV 45°.
- **Reset Camera** button + `R` key restore the default position.
- **OrbitControls** for pan / zoom / rotate.
- **Axis arrows** (X = red, Y = green, Z = blue) — toggleable.
- **Infinite grid** (drei's `Grid`) on the X/Z plane — toggleable.

## Snapshot

The "Snapshot" button calls `canvas.toBlob(...)` to download the
current frame as a timestamped PNG. The WebGL canvas is initialised
with `preserveDrawingBuffer:true` because without it the buffer is
wiped after compositing and the export is blank — this was the bug
behind the original Snapshot button shipping black PNGs before the
fix.

## Persistence

Everything mapping-related is stored in zustand under
`auralis-state` localStorage key — survives reloads:

- `theme`
- `viz.trackName`
- `viz.axes` (the per-role dim choices)
- `viz.colormap`, `viz.reverseColormap`
- `viz.sphereMin`, `viz.sphereMax`
- `viz.trailSeconds`
- `viz.showTrailLine`, `viz.showAxes`, `viz.showGrid`
- `viz.renderMode` + smoke parameters
- `loopAudio`

## See also

- [Render modes](Render-Modes)
- [Audio features](Audio-Features) — what the dimensions mean
- [Embedding methods](Embedding-Methods) — where the dimensions
  come from
