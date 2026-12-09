---
name: anti-slop
description: Design or review new UI and meaningful visual redesigns with product-specific art direction, honest copy and real usability. Skip backend work and mechanical UI fixes.
license: MIT
---

# Anti-Slop

Design for the product and its users, not for an AI aesthetic. Restraint is a default, not a substitute for art direction. Do not trade one generic template for another.

## Direction

Inspect the relevant screen, design tokens, components, brand assets, actual content and constraints. Identify the primary task, information hierarchy and intended character. Choose a coherent visual direction; do not generate several speculative mockups or invent a design system for a small change.

Preserve established identity and behavior. Limit edits to the requested surface. Existing design systems and explicit briefs override aesthetic defaults below, but never excuse inaccessible or deceptive behavior. For mechanical fixes, reuse existing styles without loading extra references or restyling unrelated screens.

## Required quality

- Use real content and working controls. Never pass off fabricated metrics, testimonials, capabilities, mock data or placeholder interactions as real. Label prototypes and demo data honestly.
- Make navigation, actions, focus, labels, validation, loading, empty and error states understandable where applicable. Do not remove necessary instructions to make a layout look cleaner.
- Keep accessible names, keyboard use, visible focus, adequate contrast, readable text, usable target sizes and reduced-motion support. Verify relevant responsive layouts and content expansion; do not hide essential information on mobile.
- Reuse semantic elements and established components. Adapt library defaults to the product rather than adding decorative wrappers, assets or dependencies merely for novelty.

## Aesthetic defaults for new surfaces

- Avoid Inter, Instrument Serif, Geist (including Geist Mono) and general-purpose monospace UI by default. Choose typography for identity, legibility, language coverage and licensing. Monospace remains appropriate for code and technical data. Do not replace working fonts solely to satisfy a rule.
- Prefer Regular and Bold and at most four intentional type sizes per surface. Use at most two base color families including neutrals, with up to three tonal variants each. Allow necessary semantic colors, accessible contrast, data visualization, content imagery and responsive typography.
- Avoid stock AI combinations: purple/neon gradients, glassy dark dashboards, beige editorial pages with oversized italic serif and burnt-orange accents, gratuitous mesh/grid textures and template-like hero sections. No color, layout or library is inherently bad.
- Avoid decorative pills, repeated rounded cards, nested cards, default bento layouts, excessive borders/dividers, arbitrary colored side stripes, centered-everything composition and redundant icon boxes. Use spacing, alignment, meaningful grouping and density instead.
- Avoid emoji as functional icon substitutes, gratuitous sparkles/rockets, generic abstract line art, invented dashboards and unrelated stock imagery. Select coherent icons and purposeful imagery.
- Avoid tiny repeated captions, uppercase eyebrows, decorative italics or randomly emphasized title fragments, em dashes in new UI copy, empty marketing claims and redundant subtitles. Write natural, specific labels; preserve quotations, supplied text and essential context.
- Avoid decorative entrance/loop effects, parallax, hover transforms and long transitions. Keep useful feedback, meaningful state changes and requested motion; games and expressive products may need different defaults.

For a redesign where cliché detection helps, read [visual patterns](references/visual-patterns.md). For substantial copy work, read [interface copy](references/copywriting.md). For complex or critical UI review, use [quality checklist](references/quality-checklist.md). Load only what changes the task; these are not mandatory extra stages.

## Implement and verify

1. Establish reading order and primary action; choose layout, type, spacing and color from the direction above.
2. Build the smallest coherent surface with real behavior and relevant states. Reuse tokens and components.
3. Inspect the actual rendered UI at representative viewport sizes when feasible. Exercise affected controls, keyboard interaction, focus, overflow, readability and consistency. Reuse existing checks; no extra test framework or mandatory browser setup for every edit.
4. Remove elements that do not improve meaning, hierarchy or interaction. Keep deliberate expressive choices when they serve the product.

Report meaningful changes, actual visual/interaction checks and any material gaps or justified exceptions. A build or screenshot alone does not prove usability or accessibility. Keep review read-only unless implementation was requested. Never claim a render or test ran when it did not.
