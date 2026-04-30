# Cookbook

Practical workflows for common Auralis tasks. If you're new, start
here — every recipe is a direct sequence of clicks / keys.

## "I just want to see something pretty"

1. Open <https://auralis.fasl-work.com>.
2. Wait two seconds — the House Sparrow clip is auto-loaded in
   **Comet** mode.
3. Press **Space** to play.

Then experiment from there:

- Cycle the **render mode** (right panel, top): Spheres → Smoke →
  Bursts → Constellation → Aurora → Comet → Tube → Galaxy. Each
  reads the same data differently.
- Cycle the **embedding track** (right panel, second section):
  Features → PCA → t-SNE → UMAP → Tonnetz → YAMNet.

## Find the cleanest cluster separation

Goal: see different clip categories form distinct regions in 6D
space.

1. Pick **YAMNet** in the embedding-track dropdown — its semantic
   embeddings cluster by AudioSet category.
2. In the library left panel, filter by tag (e.g. expand the **Filter
   by tag** facet, click `bird` and `mammal`).
3. Use the **Compare** (`+ compare`) button on a second clip from a
   different category. The comparison clip shows as a faint
   silhouette behind the active animated trail.
4. Switch the active clip; the silhouette stays. You can now see
   visually how the two categories occupy different parts of the
   YAMNet 6D space.

Try the same with **PCA** or **UMAP** — the clusters move.

## Recreate a "harmonic shape" video

Goal: a beautiful shareable video of a music clip's chord
progression in tonal space.

1. Pick a music clip — `music-bach-cello-prelude` is a great choice.
2. Switch the embedding track to **Tonnetz** (right panel).
3. Switch render mode to **Smoke** or **Aurora** for a softer look.
4. Set **Trail length** to 17–20 s so the whole arc stays visible.
5. Hit **Reset camera**, then orbit until the trail traces a clean
   pentagon-ish shape on the fifth-x/fifth-y plane.
6. Press **Space** to play, then click **Record video**. The button
   counts up; click again to stop. A `.webm` downloads automatically.

See [Tonnetz explained](Tonnetz-Explained) for why music clips trace
specific shapes in this space.

## Compare two species side by side

Goal: see whether two birds occupy the same region of MFCC space.

1. Click `bird-american-robin` in the library — it loads.
2. Hover any other bird (e.g. `bird-rooster`) → click `+ compare`.
3. The rooster's full trail now shows as a faint Spheres silhouette.
4. Use the swap button (⇄) to flip primary ↔ comparison and verify
   both are in similar regions.

For a *more dramatic* contrast, use a YAMNet track and compare a
bird against a speech clip — they sit in clearly different YAMNet
regions because YAMNet was trained to discriminate exactly that.

## Make a bird-call detector cheat-sheet

Goal: a still image with multiple bird trails at once.

1. Pick a bird clip; play to its first 4–5 s.
2. **Snapshot** (PNG download).
3. Pick the next bird; **Snapshot** again.
4. ...repeat across the bird category.
5. Open the downloaded PNGs side by side in your image viewer.

(The "compare" feature pins two clips at once; for more, the
snapshot-batch workflow is the simplest path.)

## Show only short reference clips

Goal: hide the long Vivaldi / speech / whale clips while exploring.

1. In the library, the **Max duration** slider lives in the toolbar.
2. Drag it down to e.g. 10 s.
3. Now only the synthetic seeds + short calls appear.
4. Set it back to ∞ when done.

## Filter to creative-commons-only clips

Goal: ensure no NC-licensed audio is shown (commercial fork).

1. **License** dropdown in the library toolbar → **Permissive**
   (CC-BY + PD), or **Public domain only** for the strictest filter.
2. The American Robin clip (CC-BY-NC-SA-3.0) disappears from the
   list. Everything that remains is safe to redistribute
   commercially.

## Tweak a colour palette to match a brand

Goal: a Smoke video coloured for a specific brand identity.

1. Switch render mode to **Smoke**.
2. Open the **Colormap** dropdown (right panel) and try them all.
3. Click **Reverse** to flip. Most diverging maps (e.g. RdBu) look
   completely different reversed.
4. Crank **Smoke spread** + **Smoke drift** for a more diffuse look,
   or shrink them for a tighter cloud.

## Land on a specific axis mapping

Goal: see RMS as the X axis instead of the colour.

1. Right panel, second section: each role (X / Y / Z / Color / Size)
   has its own dropdown listing the active track's dimensions.
2. Pick a track with named axes (Tonnetz: fifth-x, fifth-y, ...) or
   the interpretable Features track (RMS, ZCR, centroid, ...).
3. Reassign whatever dim you want to whatever role. The mapping is
   live — change it while the audio plays.

## Apply a saved mapping across many clips

The store persists every viz setting in `localStorage` under
`auralis-state`. Once you've tuned a setup you like:

1. Note that the persistent state survives refresh.
2. Click any other clip — the new clip inherits the same axis
   mapping, render mode, colormap, etc.
3. Press **Reset camera** if the new clip's bounding box looks far
   from the centre.

## Make a wake video with Flowfield

Goal: a hypnotic "wake" of coloured particles flowing through a
musical trail.

1. Pick `music-vivaldi-spring-allegro` or `music-bach-cello-prelude`.
2. Switch render mode to **Flowfield**.
3. Bump **Particle count** to ~500 for a denser swarm.
4. Tune **Flow speed** to ~0.4 — fast enough to read motion, slow
   enough to enjoy each particle.
5. Set **Particle lifetime** to 3–4 s so the wake stays visible.
6. Set **Trail length** to a generous 15+ s so particles have room
   to flow.
7. Press **Space** to play, then **Record video**.

Flowfield is the most CPU-intensive mode. If your laptop drops
below 60 fps with 800 particles, drop to 240 — it still looks great.

## Filter by tag for a focused exploration

Goal: only see clips tagged "songbird" + "domestic".

1. Expand the **Filter by tag** facet in the library left panel.
2. Click the `songbird` pill — it activates with the accent colour.
3. Click `domestic` — both are now active (OR semantics).
4. The library narrows to clips matching either tag.
5. **Clear** resets the selection.

The tag filter composes with the existing License + Max-duration
filters and the search box.

## Reset everything to a clean slate

If your settings look broken, use the browser DevTools (F12) →
**Application** → **Local Storage** → delete the `auralis-state`
key, then refresh.

A version-bump in the codebase will do this automatically when we
add new fields, so manual reset is rarely needed.

## See also

- [Visual mapping](Visual-Mapping) — the math behind axes & roles
- [Render modes](Render-Modes) — every mode with its parameters
- [Embedding methods](Embedding-Methods) — which 6D space to pick
- [Recording and snapshots](Recording-And-Snapshots) — capture details
