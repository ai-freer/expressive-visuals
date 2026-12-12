# Interaction in 2D and 3D

What can someone discover, change, or feel because they act? It might be the instant a mechanism pauses, the view behind a hill, or a sound that tells them their timing mattered. A single gesture can carry the idea. A whole field of small, unpredictable responses can also be the point.

When the value of an interaction is uncertain, a block, a drawing, or an existing model can be enough to try it. An HTML control may suit a diagram. Depth can earn its place through occlusion, contact, or the viewer’s position. Sometimes the behavior only makes sense with the final sound, texture, or scale.

## What can code contribute?

Code can generate a form, coordinate things that belong together, or stage what the viewer notices. A hand-modeled instrument can owe much of its expressiveness to the timing of its response.

| Observed example | An idea it suggests for another work |
|---|---|
| In [The Clockmaker’s Heart](https://claude.ai/artifact/6MjtQjf4ee1ZZjEpafaEpa), individual parts have anchors and inspection views. | A close-up attached to a component can follow it through revisions. A recognizable neighbor in frame can tell the viewer where the detail belongs. |
| [Tidewright](https://claude.ai/artifact/JTgyEMn7sn1q2riWrMb7D4) uses corresponding wave calculations for the rendered sea and boat motion in custom WebGL2. | The waterline and a float’s height could share one tide control. Their relationship could survive a pause or a backward scrub in any renderer. |
| In the embedded legacy build of [Saltline](https://claude.ai/artifact/BGY1SztrAYcJQHSsnHHGmp), cutting a relay extinguishes its beacon, advances the count, and on the last relay changes the objective. | A set of inspected parts could drive marks on a model and its overview. A visitor could reopen a detail without counting it twice. |
| In [Guizang’s 雾锁山门](https://github.com/op7418/guizang-game-skill/tree/21683d9e00bd3736efe52f78d8380debbd2af3d3), the same event changes stamina and triggers a flash, camera response, and sound layered from pitched samples and a synthesized tone. | A virtual instrument could respond to each string crossing during a strum. Stroke strength could shape the sound and vibration together, whether the input came from touch or a pointer. |

## Could the viewer feel a pause?

A drawing can show the profile of a cam. Turning a crank can let someone discover that the follower sometimes stands still while the shaft turns. An index mark on the shaft gives the eye something to track during that pause.

In one simple model, a pointed follower moves along a line through the shaft center. Its tip touches the rotating outline on that line. As a constant-radius arc centered on the shaft passes the tip, a mark on the arc moves and the follower stays still. Extending the arc lengthens the angular span of the dwell. Roller and flat-faced followers have different contact geometry, so this radius rule does not locate their centers or faces.

### Is the difficulty in finding, operating, or interpreting the control?

Someone might miss the handle, lose control of it, or turn it successfully and mistake the pause for a frozen page. Those problems suggest different edits.

- **Discovery.** Shape, placement, and a response to proximity can make the handle inviting. Seeing a new viewer encounter the piece without instructions can reveal cues the maker takes for granted.
- **Control.** A generous hit area can help at thumb size. For a face-on view, signed changes in pointer angle around the pivot can drive rotation. Wrapping the angle difference avoids a sudden full turn at the boundary. Ignoring jitter near the center and keeping the drag until release or cancellation can prevent jumps and conflicts with orbit controls.
- **Access.** Focusable turn controls can share the same angle with pointer input. A reduced-motion presentation can keep the positional change that explains the mechanism while dropping automatic spins or camera sweeps.
- **Interpretation.** A moving index mark can make the dwell legible. A larger hit area would do little for this particular problem. If the response feels late, time to the first effective input may help locate the delay.

A 3D exhibit adds another choice. Should the glass in front of a lid intercept a visitor’s touch? A Three.js [raycaster](https://threejs.org/docs/pages/Raycaster.html) can use the active camera and normalized pointer coordinates within the canvas viewport to return intersections nearest first. The glass might be the first hit. Whether it blocks selection depends on the experience.

## What happens halfway through?

Imagine pausing a rowing stroke. The oar stays in the hand while a ripple already on the water continues to spread. Reversing the stroke, or leaving the tab and coming back, can reveal the distinction between a response tied to the current pose and one that continues after an event.

A crank may need only a redraw when its angle changes. If an intermittent glitch appears around the dwell boundary, a saved start angle and a few pointer positions can help reproduce the reversal and compare shaft angle, contact, and response.

### When timing changes the outcome

For a controlled replay, the same initial state, inputs at the same simulation steps, and the same stopping step make runs comparable. A live loop advancing during a manually stepped test can add unexpected updates. One example of useful debugging hooks is Guizang’s linked build, which exposes `window.G.press` and `window.G.step` and accepts `?stage=boss` to select a starting situation.

In a real-time game, different outcomes at two render rates can point to a need for a fixed simulation step with bounded elapsed time and catch-up work. Stuck movement after focus loss can come from held inputs. A jump on return can come from accumulated time during a pause. Where look controls or audio depend on a user gesture, re-entry can reveal lost control or missing or doubled sound.

Replay can check a rule. Operating the piece on its intended device can reveal how it feels. Observing a first encounter can tell you what that viewer actually noticed. Each supports a different claim.

For related questions, see [modeling and motion](code-driven-3d.md) or [matching an approved view or site](concept-to-3d.md).
