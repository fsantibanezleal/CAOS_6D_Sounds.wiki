# Render modes

Auralis offers more than one way to *draw* the 6D trail. The
underlying data is the same — a sequence of 6-vectors, one per
50 ms frame — but each mode gives the trail a different visual
character.

## Implemented

### Spheres (default)

Each frame in the active visibility window draws a small lit
sphere via `THREE.InstancedMesh`. A single 3D polyline (with
per-vertex RGBA + `vertexAlphas:true`) connects consecutive
spheres so the eye reads them as a continuous trajectory.

Per-instance transparency uses a **custom ShaderMaterial** that
reads a custom `instanceRgba` attribute (Three.js's stock
`instanceColor` is RGB-only). The fragment shader uses the alpha
channel as real transparency rather than the older
"multiply RGB by alpha" hack — so the trail dissolves cleanly
against any background, dark or light.

Code: [`Visualization6D.tsx → Trail6D`](https://github.com/fsantibanezleal/CAOS_6D_Sounds/blob/main/frontend/src/components/Visualization6D.tsx).

**Look:** discrete, geometric, technical. Good for analysis.

### Smoke (released 0.4.0)

Each frame emits a cluster of `density` (default 8) billboarded
particles around its 6D-mapped position. Each particle is a
camera-aligned quad textured with a **soft gaussian** and rendered
with **additive blending** + `depthWrite=false`.

The puffs **drift outward over time** (each particle has a static
random radial velocity, applied per useFrame as
`offset = velocity * age`). Per-particle alpha decays linearly
with frame age. There is **no polyline** in Smoke mode — the
overlapping clouds fill the gap between consecutive frames
naturally, producing smooth colour-and-size transitions.

User controls (right panel, only visible when Smoke is active):

| Control | Range | Effect |
|---|---|---|
| Density | 2–16 | Particles per frame. Higher = denser cloud. |
| Spread | 0–0.4 | Initial radius of the cluster around each frame's centre. |
| Drift | 0–0.4 | Outward dispersion velocity (world units / s). |

Code:
- [`lib/smokeMaterial.ts`](https://github.com/fsantibanezleal/CAOS_6D_Sounds/blob/main/frontend/src/lib/smokeMaterial.ts)
  — gaussian texture + custom `THREE.ShaderMaterial`.
- [`components/SmokeTrail.tsx`](https://github.com/fsantibanezleal/CAOS_6D_Sounds/blob/main/frontend/src/components/SmokeTrail.tsx)
  — InstancedMesh of `numFrames * density` particles.

**Performance:** the shader does the billboarding (pulls the
view-space centre from `(modelViewMatrix * instanceMatrix)[3]`
and offsets in view space by the quad's local xy). The full
67-clip corpus comfortably runs at 60 fps with ~50 K particles
in a single instanced draw call.

**Look:** diffuse, fluid, painterly. Felipe's idea, 2026-04-30.

### Bursts (released 0.4.2)

Each frame draws a tiny explosion of K rays from the centre in
random unit directions. Ray length scales with the frame's size
axis times an age-grow factor (older bursts have longer flares).
Each ray colour-fades from bright at the centre to nearly
transparent at the tip; bursts persist with overall age-decaying
alpha. The polyline is **not** drawn in Bursts mode.

User controls (right panel, only visible when Bursts is active):

| Control | Range | Effect |
|---|---|---|
| Rays | 4–32 | Number of rays per frame |
| Size | 0.2–2.0× | Global multiplier on ray length |

Code:
- [`components/BurstsTrail.tsx`](https://github.com/fsantibanezleal/CAOS_6D_Sounds/blob/main/frontend/src/components/BurstsTrail.tsx)
  — single `THREE.LineSegments` with `vertexColors + vertexAlphas
  + AdditiveBlending` and depth-write disabled.
  ``numFrames * rays * 2`` vertices in one draw call (~70 K
  vertices for the 67-clip corpus).
- Static per-ray data (random unit direction + length jitter)
  seeded with a fixed RNG so a given frame's burst is stable
  across replays.

**Look:** energetic, explosive, animated. Pairs especially well
with percussive clips (cricket chirps, drum kicks, alligator
bellows, woodpecker drumming).

Felipe's third mode idea, 2026-04-30.

### Constellation (released 0.5.0)

A minimalist "graph" aesthetic. Tiny bright nodes (additive
billboards with a soft halo, much smaller than Spheres mode)
joined by thin glowing edges that brighten where they overlap
(additive `lineBasicMaterial` + per-vertex RGBA). Per-node alpha
pulses subtly via a deterministic sine of the frame index — so
scrubbing back replays the same pulsation pattern.

User controls (right panel):

| Control | Range | Effect |
|---|---|---|
| Node size | 0.2–2.0× | Multiplier on top of the user's `sphereMin`/`Max` mapping |
| Edge brightness | 0–1 | Overall alpha of the connecting polyline |

Code: [`components/ConstellationTrail.tsx`](https://github.com/fsantibanezleal/CAOS_6D_Sounds/blob/main/frontend/src/components/ConstellationTrail.tsx).
Reuses `lib/smokeMaterial.ts` (the same gaussian-textured additive
material gives the nodes their halo).

**Look:** minimal, schematic, glowing.

### Aurora (released 0.5.0)

Vertical curtains of light. Each frame in the visibility window
draws a thin vertical ribbon rising upward from its 6D-mapped
position. Custom shader fades alpha smoothly from full at the base
to zero at the top and applies a deterministic sine sway whose
amplitude scales with local height — base barely moves, top
flutters. Additive blending so dense clusters of frames produce
luminous curtains.

User controls:

| Control | Range | Effect |
|---|---|---|
| Curtain height | 0.1–3.0× | Global multiplier on the ribbon vertical length |
| Sway | 0–0.4 | Horizontal amplitude of the sine wobble |

Code: [`components/AuroraTrail.tsx`](https://github.com/fsantibanezleal/CAOS_6D_Sounds/blob/main/frontend/src/components/AuroraTrail.tsx),
[`lib/auroraMaterial.ts`](https://github.com/fsantibanezleal/CAOS_6D_Sounds/blob/main/frontend/src/lib/auroraMaterial.ts).

**Look:** ethereal, vertical, peaceful.

### Tube ribbon (released 0.6.0)

A thick, camera-aligned ribbon flowing along the trail. Two
vertices per audio frame (top + bottom of the strip) form a triangle
strip; the ribbon's width at each frame is the size axis × the
user's `tubeWidth` slider. The perpendicular direction is computed
in world space from `camera.viewDir × segmentDir`, so the ribbon
always faces the camera regardless of orbit angle — no edge-on
disappearance.

User controls:

| Control | Range | Effect |
|---|---|---|
| Ribbon width | 0.2–3.0× | Multiplier on the size-axis-driven half-width |

Code: [`components/TubeTrail.tsx`](https://github.com/fsantibanezleal/CAOS_6D_Sounds/blob/main/frontend/src/components/TubeTrail.tsx)
(stock `meshBasicMaterial` with `vertexColors + vertexAlphas +
DoubleSide`; index buffer pre-allocated, only the position + colour
attribute arrays are rewritten per useFrame).

**Look:** solid, sculptural, geometric. Reads the trail as one
continuous object instead of discrete particles — pairs especially
well with sustained tonal music and the Tonnetz embedding track.

### Galaxy (released 0.6.0)

A permanent star-field. Each frame seeds K static points around its
6D-mapped centre; the points do not drift and do not fade with age.
Every point twinkles independently via a sine of the frame index +
per-point random phase (multiplicative brightness modulation). The
result reads as a constellation that grows as the audio plays — the
*whole 6D path* stays visible, not just the last few seconds.

User controls:

| Control | Range | Effect |
|---|---|---|
| Stars per frame | 1–20 | Density of each per-frame cluster |
| Cluster radius | 0–0.4 | Spread of each cluster around its frame centre |
| Twinkle | 0–0.8 | Amplitude of the brightness modulation |

Code: [`components/GalaxyTrail.tsx`](https://github.com/fsantibanezleal/CAOS_6D_Sounds/blob/main/frontend/src/components/GalaxyTrail.tsx)
(InstancedMesh of `numFrames × density` particles, reuses the smoke
gaussian texture and additive ShaderMaterial).

**Look:** cosmic, dense, dreamy. Different from the others because
**Galaxy ignores the trail visibility window** — every frame from
clip start up to the cursor remains visible. Best on long-evolving
clips (music, ambience, speech) where the global shape of the path
is the interesting thing.

### Comet (released 0.5.0)

One bright "head" billboard at the cursor + a stretched fading
trail of smaller billboards behind it. Two `InstancedMesh` (trail
+ head) sharing the gaussian-textured additive material from
Smoke. The head is rendered at ``frame.size * cometHeadScale``
(default 5×). Trail alpha decays with `pow(1 - age, cometTailDecay)`,
so the user can crank the falloff sharper or softer.

User controls:

| Control | Range | Effect |
|---|---|---|
| Head size | 1–10× | Head glow size multiplier |
| Tail decay | 0.5–4 | Higher = the tail dies off faster (sharper edge) |

Code: [`components/CometTrail.tsx`](https://github.com/fsantibanezleal/CAOS_6D_Sounds/blob/main/frontend/src/components/CometTrail.tsx).

**Look:** streamlined, cinematic, focused.

### Flowfield (released 0.7.0)

A swarm of glowing particles advecting along the trail's tangent
vectors — the most kinetic of the modes.

Each particle in the pool (~240 by default) is **anchored** to a
specific frame inside the visibility window. On every render tick:

1. The particle reads the local tangent at its anchor frame (vector
   from anchor frame to the next).
2. It blends its current velocity toward that tangent direction
   (smooth steering, blend factor 0.18 per tick).
3. It advects: ``position += velocity * dt``.
4. After ``lifetime`` seconds it respawns with a new anchor inside
   the current visibility window. Anchor choice uses a stable hash
   of the particle index so the swarm distributes evenly across
   the trail without an expensive nearest-neighbour search per
   particle per frame.

User controls:

| Control | Range | Effect |
|---|---|---|
| Particle count | 32–800 | Density of the swarm |
| Flow speed | 0.05–1 | Advection speed (world units / second) |
| Particle lifetime | 0.5–6 s | Time before a particle respawns at a new anchor |

Code: [`components/FlowfieldTrail.tsx`](https://github.com/fsantibanezleal/CAOS_6D_Sounds/blob/main/frontend/src/components/FlowfieldTrail.tsx)
(InstancedMesh of additive billboards, the same gaussian texture +
ShaderMaterial used by Smoke / Constellation / Comet).

Per-particle alpha follows a 3-phase envelope: fast fade-in (0–15 %
of lifetime) → hold (15–70 %) → fade-out (70–100 %). The result
reads as a continuous wake rather than abrupt spawn-despawn.

**Look:** organic, fluid, alive. Different ergonomics from Smoke
because the particles move *between* frames rather than disperse
*around* a frame — Flowfield emphasises the *path* of the audio,
Smoke emphasises each *position*.

### Light-painting (released 0.8.0)

**One continuous bright streak that traces the entire trajectory
visited so far.** Unlike the other trail modes (which fade older
frames), light-painting accumulates: every visited frame stays
fully bright, the way a slow-shutter long-exposure photograph of
a moving light source freezes its path. The line is drawn with
additive blending so where the trajectory loops back over
itself, the streak gets brighter — visually encoding repetition
density.

**Look:** clean, archival, photograph-like. The strongest mode
for *static stills* (snapshots of a finished trail), where Comet
or Smoke read better in motion. Pair it with snapshot capture
for posters / one-frame social cards.

Implementation: one `THREE.Line` with `LineBasicMaterial`,
per-vertex colour driven by the same colormap as the spheres, and
`vertexColors + transparent + depthWrite=false` so segments stack
additively without z-fighting. The visible window covers every
frame from start to the playhead, not the trailing N seconds —
that's the whole point of the "long exposure" look.

## Roadmap

The roadmap is empty for the first time since 0.4 — all **10
modes** the original design called for are shipped. Future work
would likely focus on **non-trail modes** (e.g. spectrogram-driven
3D heatmaps) or on **interactive** modes (drag a slice plane
through the cloud, click a frame to anchor a still snapshot). Not
on the schedule today.

## Architecture for adding a new mode

The pattern, refined over Spheres + Smoke:

1. Add `<modename>` to the `RenderMode` literal in
   [`store/useStore.ts`](https://github.com/fsantibanezleal/CAOS_6D_Sounds/blob/main/frontend/src/store/useStore.ts).
2. Add `renderMode` and any per-mode config to the persistent
   store (zustand `partialize`).
3. Add a button to the mode toggle in
   [`ControlPanel.tsx`](https://github.com/fsantibanezleal/CAOS_6D_Sounds/blob/main/frontend/src/components/ControlPanel.tsx)
   plus mode-specific sliders.
4. Branch in
   [`Visualization6D.tsx → SceneContents`](https://github.com/fsantibanezleal/CAOS_6D_Sounds/blob/main/frontend/src/components/Visualization6D.tsx)
   between modes.
5. Each mode is a self-contained component that consumes the same
   `(values, numFrames, hopSeconds, mode)` props.

Each animated mode should ideally be paired with a **silhouette
mode counterpart** for the cross-clip overlay feature:

- Spheres → low-alpha sphere silhouette (✅ implemented)
- Smoke → a lighter, smaller-radius silhouette of the smoke (TODO)
- Bursts → a static "starburst" outline at each frame (TODO)

## See also

- [System architecture](System-Architecture) — where rendering
  fits in the bigger picture
- [Visual mapping](Visual-Mapping) — how each frame's 6D vector
  becomes a screen-space sphere or smoke puff
