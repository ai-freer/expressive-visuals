# Expressive Visuals

[English](README.md) | [中文](README_CN.md)

A skill for conceiving, making, improving, and reviewing visual work across images, web pages, film, animation, interactive pieces, and 3D models and scenes. Routine UI maintenance and purely technical fixes rarely need it.

Hold a shot of an emptying platform a few seconds longer and we might notice someone still waiting. Leave with the train and we experience the other side of that parting. **The way we look can carry meaning of its own.**

## What changed in 2.0

The [core skill](SKILL.md) keeps expressiveness, *yijing* (意境), and 信达雅 (fidelity, clarity, elegance) as invitations to think about content, form, and the viewer. Each work can pose its own questions about what to convey faithfully, what should become clear, and what gives the form its force. The maker can challenge those aesthetic premises too.

Within the user’s goals and constraints, a story, a material, a technical experiment, or an accident might be the starting point. The maker can discover a direction in the work and choose tools, methods, and checks to suit it. Three.js remains the main example in the modeling guide. A still can be made directly in whichever medium fits.

## Optional references

The core skill stands on its own. Each reference can be consulted independently, combined with others, or skipped. No written answers or additional analysis are expected.

| Reference | Where it might help |
|---|---|
| [Creative prompts](references/creative-prompts.md) | Eleven open questions for finding another angle or revisiting content, visual language, attention, and time. |
| [3D reconstruction](references/concept-to-3d.md) | Distinguishing evidence from inference in concept art and survey records, or diagnosing camera, structure, occlusion, and lighting discrepancies. |
| [Code-driven 3D](references/code-driven-3d.md) | Exploring relationships between form, material, light, and motion, or addressing editability, browser performance, and delivery. |
| [Interaction in 2D and 3D](references/code-driven-3d-interaction.md) | Discovering what a viewer can learn through action, or separating problems of control, feedback, and comprehension. |

## Evaluating 2.0

These are possible experiments. Their outcomes for 2.0 are still unknown.

Compare the same tasks with no skill, with 1.7.1, and with 2.0, keeping the model, tools, budget, and user assistance comparable. Reviewers could judge the work blind before looking at how it was made. Recording any key diagnosis supplied by the user helps distinguish independent work from guided trials.

- **Open creation.** Specify the subject, audience, and purpose, leaving form and method open. Compare distinctiveness, fit to the brief, and what any extra work contributed to the result.
- **Reconstruction across styles.** Choose unfamiliar concepts with different visual traits and give the viewing conditions and essential constraints. Did the maker identify the defining quality and respond to discrepancies by retaining, revising, or changing the approach as warranted? One case tells us little about transfer across styles.
- **Original modeling.** Request a specific revision such as widening one arch while preserving the adjoining bays and the intended view. Compare unintended changes and rework.
- **Interaction.** Let a first-time viewer explore without a walkthrough. Can they discover the control, perceive its response, and reproduce the consequence? Replay checks the rule. Understanding needs separate evidence.

## Usage

Install this repository as the `expressive-visuals` skill directory in a client that supports `SKILL.md`. In clients that support invocation by name, use `$expressive-visuals`. Discovery and loading depend on the client.

Version 2.0.0 · [MIT License](LICENSE)
