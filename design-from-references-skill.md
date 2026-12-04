---
name: design-from-references
description: Use when designing or redesigning a website or app screen from real interface references. Turn observed layout, hierarchy and interactions into an original direction grounded in the user's task.
---

# Design from references

Start with one sentence naming the audience, the action they came to perform and the content they need to see to perform it. Use the brief, existing screens and brand constraints already provided. Ask a question only if the answer would change the composition.

## Inspect comparable screens

Start with the user's references. Otherwise inspect two shipped screens that solve a comparable problem. Choose by task: a timetable and a delivery tracker can both teach how to keep time, location and status together. Add a third source only to resolve a specific missing decision.

Open the screen, a first-party screenshot or a documented component example. Record its URL or supplied filename and the viewport or state when known. A search snippet cannot establish geometry. If visual access fails, use an accessible reference or ask for a screenshot. Label any provisional direction as a proposal.

## Read the composition

Trace the path from arrival to the main action. Record only observations that will influence this design:

- **Geometry:** Find the shared alignment edges, content width, column proportions, gutters and vertical rhythm. Identify which regions grow, wrap, scroll or stay anchored.
- **Hierarchy:** Identify the first visual focus and what makes it prominent. Describe type size and weight, contrast, line length and the relationship between a label and its value.
- **Color and form:** Map color to roles such as action, selection, surface and status. Explain where borders, radii, shadows or whitespace distinguish groups. Check how a selected item remains identifiable without color alone.
- **Behavior:** Inspect the narrow layout and relevant states when available. Locate primary actions in relation to the object they change. Verify sticky behavior by scrolling or consulting documentation.

Distinguish measured values from estimates and your own choices. Cite a computed style or published specification for exact source values. Treat screenshot distances as image pixels unless scale is known. A single desktop screenshot leaves mobile behavior unknown.

## Make the direction usable

Deliver a short decision sheet in the user's language. For each consequential choice give the observed evidence, its source, and the decision for this product. Specify the dominant region, alignment anchors, palette roles and what moves first on a narrow screen. Use real labels and representative content to check whether the composition holds up.

For example, on a transit map the selected hour changes the meaning of the colors. Keep the hour beside the legend on desktop and carry both into the same mobile sheet. Test a long route name before fixing the sheet width.

Use the project's own assets and visual identity. Include a badge, card, gradient or decorative headline only when it serves a named purpose on this screen. If implementation was requested, apply the decisions using existing components and inspect the rendered result at a wide and narrow viewport. Report only checks actually performed.
