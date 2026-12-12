# 3D reconstruction from concept art and real-world sources

A convincing view, a dimensionally accurate model, and a space that works in motion can call for different decisions. The questions below are independent ways into a reconstruction or a visual mismatch, in whatever tool suits the work.

## What does the reference settle?

A concept offered for inspiration leaves the composition open. An approved image can establish the intended framing, silhouette, and overlap. A style name seldom captures the particular direction of marks, edge quality, value groups, or response to light that makes that image distinctive. A revision may change only some of those choices.

A drawing or survey can establish physical relationships that the image leaves open. A concept artist may bend perspective, proportions, or construction for the sake of the frame. That freedom can be useful from a fixed view. A camera moving around the subject may expose the compromise. If the art and the records disagree, the purpose of the reconstruction determines which relationships to preserve. An intentional departure that affects a claim of accuracy deserves to be clear.

### When a missing measurement changes a decision

The supplied records may already settle the question. If a gap matters, the most useful additional source depends on the relationship at stake.

| Question | Evidence that helps | Limit to watch for |
|---|---|---|
| How far does a phone’s camera protrude? | A manufacturer’s dimensioned outline or a side view of the exact revision. | The overall thickness may include the bump. A single number gives no separate depth. |
| Where does a historic pavilion’s eave meet its support? | A measured plan for the column spacing and a section from a conservation survey for the joint. | A design drawing can differ from the building as it stood on the target date. An as-built survey or dated site photos can clarify. |
| Where does a path cross a headland? | A mapping agency’s contours or elevation grid for relief and dated aerial imagery for the path and shoreline. | Coordinate system, elevation datum, date, and resolution affect alignment. A grid that resolves the ridge may miss a narrow path. |

A source link, page or drawing number, units, and measurement endpoints make a dimension traceable. Apparent conflicts often involve a different variant, date, or definition. A comparable pavilion can suggest a joint. Any dimension borrowed from it is an estimate for this building and should be labeled as such.

## Why do several parts look wrong together?

An error shared by unrelated objects is a clue about framing, camera, or overall placement. Correcting every object separately can pull a coherent scene apart. An error confined to one part points more toward local proportion, orientation, or construction. Neither pattern proves the cause.

- **Projection.** A known dimension anchors scale in world units. Camera position changes perspective, while focal length at a fixed position changes framing. Horizon, vanishing directions, visible faces, and the relative sizes of near and far objects can constrain a camera together. A painted view may admit no exact fit.
- **Readability.** A thumbnail makes broad silhouettes and light and dark masses easy to compare. The intended display size reveals which gaps and overlaps actually read. An off-center crop or a different aspect ratio can explain a surprising displacement.
- **Measurement.** When the discrepancy is hard to judge by eye, a contour overlay or grid can locate the span or gap. Fractions of image width and height transfer across resolutions with the same crop. A misty edge may support a range of positions. A hidden edge supplies no measurement. For repeated edits, saving the view, crop, and a few marked landmarks can make a second comparison cheap.

## Could two different spaces produce this image?

The pavilion at the far end of a walkway looks smaller than the one at its entrance. Is it built smaller, or is it the same size and farther away? Both layouts can fit the roof outline from a fixed camera.

A plan might locate the threshold. A person under the lintel gives a clue to its height. In a walkable scene, approaching at eye level might reveal that uniform scaling leaves too little headroom. A narrower pavilion with a full-height doorway is still plausible. If several layouts serve the intended view or walk equally well, the unresolved depth may be harmless.

Some relationships matter beyond the frame. The bridge deck and entrance floor can appear to meet from the opening view while a section through the threshold shows a step. A thicker beam can bring its top edge closer to the drawing while reducing clearance below the eave. The projected gap and physical clearance answer different questions.

## Is the form wrong, or is it hard to see?

Suppose a roof looks heavy.

- If the silhouette extends too far from a comparable view, roof depth, tilt, and profile can all explain its projected size.
- If the outline fits and the underside merges with the supports, a lighter shadow might recover the structure. A temporary plain material or less haze can help when the cause is unclear.
- If the reference deliberately loses that edge in mist, making it crisp may weaken the resemblance.

A small step to the side can expose an occlusion problem in a scene meant for exploration. In a fixed illustration, the view that matters may already work.

## What should move with the effect?

A watercolor bleed might be painted onto a surface or generated at a light–shadow boundary. Moving the light with camera and subject fixed separates those behaviors. The painted edge stays put and the lighting-driven edge moves. A single frame can leave both plausible. If the difference never becomes visible, cost, ease of revision, or the character of the mark may decide.

A coherent style can have several local treatments. Hard edges may explain construction, separated marks articulate foliage, and broad value planes carry rock volume. Object and material masks are convenient approximations. Even on one object, the density and contrast of marks can vary with their visual role.

## Which comparison would change the decision?

A comparison earns its cost when plausible explanations suggest different next edits. For example, fixed lighting helps compare pigment patterns. A grazing view or moving light can help distinguish pigment from relief. Stable random samples in unchanged regions make procedural edits easier to interpret. Several independent repairs can share an iteration. Changing several variables together tells you about their combined effect.

**When tuning stalls**, what observation would rule out the current explanation? If a roof still looks heavy with the fog off, more adjustments to fog alone are unlikely to help. Occlusion or compositing can also hide an edit. Local brightening and global grading can compound, and several softening passes can erase useful edges.

**When a metric improves**, stronger gradients might reflect either clearer form or more noise. Matching value distributions says little about where light and dark occur. Comparisons are most informative across regions with corresponding visual roles.

### Did a fix introduce a regression?

The concept shows where a roof peak belongs. An earlier successful render shows whether raising it has newly blocked an entrance. A gap that was already too narrow is a remaining mismatch. A post that now obscures the opening is a regression, even if both column positions stayed fixed. An overlay may be enough. Repeated automated checks are more useful when they measure the visible opening itself.

A diagnostic view isolates a cause. The full image with the intended materials and atmosphere reveals what survived the edit at viewing size. Better mist might bring the scene closer to the painting while the bridge still misses the floor.

### How far does the evidence reach?

- **Dimensions.** A matching skyline from one lookout leaves the ridge elevation uncertain. A survey can establish the elevation while the view still reads poorly.
- **Geometry.** Projecting concept art onto a surface can reproduce the opening frame. That match alone establishes neither the depth nor the shape behind the image. A side view or section can reveal what the geometry contributes.
- **Behavior.** A still or a file list cannot establish editability or playability. Trying the promised edit or action in the working project tests that claim.

Related questions include [how to represent the form in code](code-driven-3d.md) and [what the viewer can discover by moving](code-driven-3d-interaction.md).
