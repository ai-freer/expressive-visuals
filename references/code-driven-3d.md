# Code-driven 3D

Code can express a relationship once and let you see what changes when you alter it. A vase’s shoulder controls both its silhouette and the sweep of reflected light. A ridge can hide a summit until a particular bend in the path. Either relationship might be worth exploring for a single image.

The examples use Three.js where it helps illustrate a choice. A script in Blender, a Geometry Nodes graph, a hand-shaped mesh, a drawn mark, and a rigged performance can all contribute to the same piece. The useful question is what the maker or viewer gains from controlling a particular relationship. Each section stands on its own.

## Which parts benefit from being described in code?

A handful of radius–height pairs revolved into a mesh can describe a vessel. A [museum record](concept-to-3d.md#what-does-the-reference-settle) might fix its height. A photograph can suggest where the lip, shoulder, and foot fall in a particular view. Neither establishes the unseen wall thickness. An orbit might reveal a missing inner wall, yet say little about whether the original had a handle. The irregularities of a handmade pot may deserve individual cross-sections or a sculpted surface.

For an invented subject, the most useful control may be a gap. In a grove meant to feel sheltered until a glimpse of sky opens up, the lean of a single foreground trunk can matter more than thousands of leaves. A few canopy masses at eye height could be enough to explore that idea. The texture of the leaves might be the starting point for a different grove.

| A visible quality | One possible representation | A revealing change, if relevant |
|---|---|---|
| A shell’s rim turns outward around a deep opening. | Profile rings with editable cross-sections, an inner surface, and a distinct lip. | Widen the opening while preserving the foot. Is the rim convincing from just above it? |
| A tree leans into a clearing while its roots grip a slope. | Tapered curves with attachment points and individually placed roots. | Tilt the trunk. Which roots lift? Does the crown close the clearing? |
| An arcade frames a courtyard. | Shared spring points and arch profiles, with passage width and head clearance specified separately. | Widen one bay. Do the supports still meet without stretching the ornament? |
| A folded-paper bird looks alert. | Faceted planes and crease edges with a carefully shaped head. | Turn the head slightly. What happens to the space under the beak? |
| Abstract ribbons part around a void. | Swept curves with controlled twist and a reserved empty volume. | Vary the density at a fixed camera and seed. Does the void remain the focus? |

In Three.js a profile can become a lathed mesh, a path can carry a tube, and a buffer geometry can hold explicit vertices and faces. Curves, dimensions, or seeds are valuable source material when they preserve the intended edit. If a local correction means retuning many unrelated parameters, a direct edit or painted asset may be easier to control.

A hinge illustrates which relationships can share a definition. One axis can locate the pin, bore, and rotation of the arm. A centered pin establishes alignment, yet a longer arm might catch the casing halfway through its swing. Clearance depends on the whole arc. The giant’s ribs in [The Clockmaker’s Heart](https://claude.ai/artifact/6MjtQjf4ee1ZZjEpafaEpa) show how much individuality this approach allows. Each curve can suit the chest while its ends still meet their sockets.

## What does the view make important?

The gap between containers in [Saltline](https://claude.ai/artifact/BGY1SztrAYcJQHSsnHHGmp) frames distant cranes that also appear in puddles. Altering the gap affects the route, the view, and the reflection. A still can depend on one carefully composed overlap. A walk can depend on the precise moment that overlap breaks.

The closest intended view helps estimate useful detail. A bearing edge that catches light in close-up might earn a bevel. A row of hidden bolts might need no geometry. A cutaway or enlarged part can explain a mechanism as long as any change of scale that affects understanding is clear.

When later edits matter, stable identities and local frames can keep changes local. With a seed per tree, adding one tree needn’t rearrange the forest. [Instancing](https://threejs.org/docs/pages/InstancedMesh.html) can help when many objects share geometry and material. Merging geometry can cost independent pivots or selection, which may matter more than the reduction in draw calls.

## Where do authored assets fit?

A path that must bend around a clearing suits a generator. A particular gesture might be easier to preserve in a rig and clip. In [What the water keeps](https://what-the-water-keeps.vercel.app/src/engine/boat-hero.js), a loaded boat mesh and a shader that paints it can evolve independently while their material assignments and coordinates agree.

- **Import.** For glTF, [GLTFLoader](https://threejs.org/docs/pages/GLTFLoader.html) can use the decoder or texture loader required by the asset’s compression. An existing scene object gives a reference for units, axes, pivot, and contact. A simple collision proxy can describe the hull at the waterline. Shared dimensions can keep the proxy aligned with the mesh. An overlay after resizing can reveal a growing gap.
- **Handoff.** [GLTFExporter](https://threejs.org/docs/pages/GLTFExporter.html) can carry supported meshes and materials. An exported vase might look identical while losing its editable profile. If profile editing is promised, the generator or a native editable source matters. Trying the requested edit in the receiving tool can reveal what survived. Custom shaders may need baking or a material for that tool.

## Why do the materials seem to come from different worlds?

A few shared relationships can tie different assets together. In a painted night scene, a matte coat might hold its color in shadow while a glass lamp carries the sharpest highlight. If an imported figure stays bright as a generated wall recedes into haze, the figure’s material may have missed the fog input. Darkening its texture could disguise the mismatch in one view and ruin it in another. An intentional break from the scene’s lighting can also single out the figure.

### What does a mark follow?

On a turning pot under fixed light, a painted motif stays on the clay while a highlight travels. Three choices help explain the difference.

- **Scale.** A broad dry patch belongs to a meadow, veins to a leaf, fine roughness to its surface. Using one noise frequency for all three obscures scale.
- **Coordinates.** World coordinates can carry the patch across terrain tiles. Local coordinates or UVs keep veins on a turning leaf. Screen coordinates suit marks meant to sit on the image, which can slide across an orbiting object.
- **Lifetime.** Stable detail can be painted, baked, or cached. Wind, light, or a changing waterline may need live updates. A distinctive approved mark can survive intact as an asset.

## What is the light telling us?

**A fold looks flat.** If the depth is uncertain, a grazing light moving across the fold can distinguish fixed pigment from changing shading. A traveling highlight can come from a normal or bump map on a flat mesh. Disabling the maps or inspecting a section or silhouette helps isolate the actual shape. Saturated color may hide a poor profile that a plain material reveals. An unexpected tonal shift can also come from [color-space handling](https://threejs.org/manual/pages/color-management.html). Color textures and roughness or normal data have different roles, and lighting adjustments cannot undo a duplicated display conversion.

**A pale rim disappears.** A broad reflection can describe a pot’s shoulder beautifully. A small bevel gives that reflection room to turn, while a dark card can give it contrast. Trying them separately can show which is missing. With a fixed environment map, a card affects the reflection only if it contributes to the captured environment. A visible plane alone may have no effect. A prefiltered environment such as one produced by Three.js’s `PMREMGenerator` provides reflections at different roughness levels.

**A bright seam divides sea and sky.** The sky and water reflection may be using different fog or horizon colors. [Tidewright](https://claude.ai/artifact/JTgyEMn7sn1q2riWrMb7D4) uses custom WebGL2. Its simplified reflection can meet the sky through a common horizon color. Different Three.js materials can share that color too.

**A painterly pass swallows an important line.** A broad [post-processing](https://threejs.org/manual/pages/post-processing.html) stroke might group a hillside and erase the cable that explains how a bridge is held up. Stroke size varying with depth or a mask around the cable might preserve both. A comparison at fixed exposure with the pass disabled can locate the loss. A moving camera can reveal flicker that a single frame hides.

## What should stay connected in motion?

A lamp near the edge of a boat can give the foreground scale. On its centerline it might hide the bridge the viewer is approaching. The frames around a reveal and the movement between them explain different aspects of the composition. Across a cut, a familiar landmark or heading can help preserve orientation when that matters.

A hand can follow the handle of an animated oar. The blade’s position relative to the water determines when a disturbance begins. Sampling the same wave shape and time for rendering and contact keeps the blade on the visible surface. Shortening a stroke can expose a ripple that starts on schedule while the blade is still in the air. When the viewer can take the oar, [stopping or reversing](code-driven-3d-interaction.md#what-happens-halfway-through) can reveal which effects need to continue independently.

## Which comparison would help with a revision?

A finished view may tell you everything you need. The following comparisons are useful when a specific question survives that first look.

### Is the bowl opening too narrow, or does the glaze make it look that way?

A plain matte version from the same camera can isolate the issue. Matching projection, output size, pixel ratio, lighting, exposure, and asset readiness makes small differences easier to interpret. A saved camera may be enough for a view you revisit.

If the outside contour fits but the matte opening is too narrow, widening only the inner lip might help. An overlay makes it easy to see whether the outer edge moved too. If the opening already reads well in matte, the glaze or reflected light is a better suspect. The important comparison is how clearly the inner wall reads in the finished image at delivery size.

### Did the clearing change shape, or come into view later?

For composition, frames looking the same way at the same distance along a path can reveal a change of shape. For timing, a useful cue might be the first glimpse of the summit above the canopy. If it moves from 8 m to 11 m, the reveal comes later at the same speed even if the two frames look alike. Watching at the intended pace reveals the length of the pause and any flicker.

A saved path may suffice for a static grove. If wind or input changes the view, the relevant starting state, seed, input steps, and elapsed simulation time make the comparison reproducible. One possible capture point is after 120 updates of 1/60 s. Saltline’s object previews and benchmark route are examples for scenes that warrant that precision.

### Would another representation make revision easier?

The same edit illuminates differences between approaches. How much work does it take to lower the canopy while preserving the opening to the sky, the nearest branch’s silhouette, and the path width? Resemblance to one image, ease of revision, and small package size are separate achievements.

## What does a browser piece need?

In a Three.js scene, the browser supplies the canvas, graphics access, frame callbacks, input, and Web Audio. Three.js provides scene objects, cameras, materials, and a [renderer](https://threejs.org/docs/pages/WebGLRenderer.html). The work determines which behavior to add.

A vessel under a fixed camera can render only when something changes. A guided tour can follow a path. If visitors roam freely, collision can keep them from walking through trunks. In Saltline, free movement and moving enemies give capsule collision checks and a leg solver for a mechanical quadruped a purpose. An existing controller or solver may already deliver the desired behavior.

### When performance is a concern

| Symptom | A comparison that can narrow it down |
|---|---|
| Uneven motion | On the intended device, the same route at fixed quality and resolution makes median and tail frame times (p95 or p99) and the location of spikes comparable. Headless captures may use software rendering. With adaptive quality, the actual resolution matters. |
| Expensive reflection | Halving both target dimensions quarters the pixels while retaining scene submission and vertex work. If that helps, reflection, transparency, fog, or post passes merit attention. Other possible limits include simulation, draw submission, synchronization, and the display’s frame cap. |
| A hitch on first approach | Differences between the first and second pass can point to generation, shader compilation, or upload costs. Separate timings can identify which one. |
| Costs rise after restarts | Growing resource counts, repeated effects, or doubled audio suggest ownership or listener issues. Removing a mesh alone does not [free its GPU resources](https://threejs.org/manual/pages/how-to-dispose-of-objects.html). Texture dimensions, mip chains, and render targets matter. A 1024² RGBA8 texture uses 4 MiB before mipmaps. |

### What needs to travel?

For a cam that only rotates, a compressed mesh sent once and turned locally is a useful baseline. A profile and generator may become more attractive if the reader can reshape the cam. A fair comparison gives both versions the same controls, detail, lighting, and editing capability, accounting for any extra code or data.

A hosted piece can be judged by cold-cache bytes and requests, time to a useful view, or time to effective input, depending on the promise. Raw build size answers a different question. Separate assets may benefit from caching across visits. For a promised offline HTML, opening the delivered file with an empty cache and networking disabled can expose a missing dependency.

A still image can travel alone. If someone needs to reproduce or revise the scene, the relevant source, assets, seeds, dependency versions, build notes, or saved views can be part of that handoff.
