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

## Roadmap (not yet implemented)

Documented from highest- to lowest-priority based on Felipe's
expressed preferences.

### Comet

A single bright "head" billboard at the cursor with a long
stretched glow trailing behind. The trail tail uses a single
elongated quad whose UV is mapped to the colormap so the colour
gradient is baked into the texture.

**Look:** streamlined, cinematic.

### Aurora curtains

Vertical ribbons rise from each frame's xy position toward +z.
Each ribbon is a thin quad with a gradient fading to transparent
at the top. A small per-frame lateral offset + sine wobble adds
organic motion.

**Look:** ethereal, vertical, peaceful.

### Tube ribbon

A single 3D `TubeGeometry` along the trail path; thickness
modulates with the size axis; colour painted along the tube via
a per-vertex attribute.

**Look:** solid, geometric, sculptural.

### Galaxy

Each frame seeds a small cluster of static points (no drift, no
fade) but with random alpha jitter ("twinkle"). Background is
starfield-like.

**Look:** cosmic, dense, dreamy.

### Wireframe constellation

Minimal: a vertex per frame, edges between consecutive frames;
only those, no fill, glowing on a dark background.

**Look:** minimalist, schematic.

### Flowfield (advanced)

Derive a 3D vector field from the trail path (each segment
contributes its tangent direction in a small neighbourhood).
Spawn a separate swarm of secondary particles that follow that
field.

**Look:** organic, complex, alive.
**Cost:** high — needs a separate compute step per frame.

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
