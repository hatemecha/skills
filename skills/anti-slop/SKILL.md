---
name: anti-slop
description: Design or review new UI and meaningful visual redesigns. Skip backend work, mechanical UI fixes and changes with no design decision.
license: MIT
---

# Anti-Slop

Make the interface serve its purpose and belong to its product. Restraint is a default, not a substitute for art direction. Do not replace one generic template with another.

## Establish direction

- Inspect the existing interface, design tokens, typography, components, brand assets, and user requirements before changing anything.
- Identify the primary user task, content hierarchy, and intended visual character. Choose a coherent direction rather than combining fashionable motifs.
- Preserve established project identity and functional behavior. For new surfaces, choose typography, spacing, and color deliberately; do not invent a new design system for a small fix.
- Apply these constraints to the surface being changed, not unrelated screens or files. If an existing design system or explicit brief conflicts with a default below, preserve it unless the user requests a redesign.

For mechanical fixes, reuse existing tokens and verify the affected surface; do not audit or restyle unrelated UI. Do not replace fonts or introduce assets/dependencies merely to comply with defaults.

## Default constraints

### Typography and copy

- Do not choose Inter, Instrument Serif, Geist (including Geist Mono), or monospace as the general UI typeface. Select a suitable alternative based on character, language coverage, readability, and available licensing. Monospace is appropriate for code and genuinely aligned technical data.
- Use only Regular (400) and Bold (700) weights, with no more than four intentional type sizes per surface. Responsive variants of the same role may adapt for readability; reuse existing tokens instead of introducing arbitrary sizes.
- Do not use em dashes in newly authored UI copy. Use natural punctuation in the target language; preserve quotations and user-provided text.
- Do not add tiny explanatory text below every component, eyebrow labels, redundant subtitles, or generic marketing claims. Keep essential instructions, validation messages, accessibility labels, legal disclosures, and meaningful supporting context.
- Write labels that describe actual actions and content. Do not invent metrics, testimonials, or product capabilities to fill space.

### Color and composition

- Use at most two base colors, including the neutral family, with up to three tonal variants per color in the authored UI palette. Use contrast, spacing, alignment, and typography before introducing another color. Necessary semantic status colors, data encoding, focus indicators, and content imagery are exceptions.
- Do not add pills, decorative badges, arbitrary status dots, bento grids, or repeated rounded cards by default. Use plain layout, lists, and native controls where they communicate the structure better.
- Do not surround every element with borders or insert decorative dividers. Use whitespace and alignment; keep boundaries when needed to identify controls, convey grouping, or make dense data readable.
- Do not add gratuitous gradients, glassmorphism, ambient glow, heavy shadows, or ornamental geometric graphics. Use imagery only when it contributes to the content or art direction.
- Do not create complex decorative line art, fake dashboards, or abstract illustrations to fill empty space. Prefer real content, purposeful imagery, and simple composition.

### Motion and interaction

- Do not add decorative animations, looping effects, entrance sequences, parallax, or hover transforms by default.
- Keep necessary interaction feedback, progress indication, meaningful state transitions, and motion intrinsic to games or explicitly requested experiences. Respect reduced-motion preferences.
- Never remove keyboard focus, accessible names, error feedback, usable hit areas, or adequate contrast in pursuit of minimalism. Do not hide actions or make text smaller merely to meet the aesthetic rules.

## Implementation

1. Identify what needs to be communicated and what can be removed. Establish a clear reading order and a primary action when the task has one.
2. Choose a restrained palette, typography roles, spacing rhythm, and appropriate layout. Reuse compatible project tokens and semantic HTML/native widgets.
3. Build the smallest coherent surface with real content and meaningful empty, loading, error, and success states where relevant. Avoid extra dependencies and decorative wrapper components.
4. Review the rendered interface at representative desktop and mobile sizes when possible. Check keyboard interaction, focus, readability, overflow, and visual consistency; use available project checks.
5. Remove elements that do not improve hierarchy, meaning, or interaction. Do not claim a visual review was performed if only source code was inspected.

## Completion

- Report the visual direction, material changes, actual verification, and any deliberate exceptions to the constraints.
- If rendering or interaction could not be checked, say so. A passing build or screenshot alone does not establish accessibility or design quality.
- Do not rebrand unrelated surfaces, replace established fonts across an application, or add dependencies without a demonstrated need.
