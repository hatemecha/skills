# UI quality checklist

Use only for substantial or critical interface work. Select checks relevant to the changed behavior; reuse existing evidence and project commands. Inspect actual behavior where possible.

| Surface | Evidence |
| --- | --- |
| Hierarchy and identity | Primary task is clear; meaningful grouping; content and style fit the product. |
| Responsive layout | Representative narrow and wide widths, long content, zoom/text expansion where relevant; no hidden actions, overlap or horizontal overflow. |
| Controls | Exercise affected navigation, actions, forms and disabled states; confirm actual outcomes and error recovery. |
| Keyboard and semantics | Logical focus order, visible focus, accessible names, appropriate native controls and labels. |
| Readability | Text and UI contrast, legible sizing, hit areas and non-color state indicators. |
| States | Relevant loading, empty, success and failure; no misleading placeholders or fake success. |
| Motion and performance | Respect reduced motion; avoid blocking interaction, gratuitous assets and expensive effects. Measure actual bottlenecks before optimizing. |
| Verification | Use existing browser, accessibility or automated checks when available; automated scans and screenshots cover only part of accessibility and usability. |

WCAG 2.2 is a useful reference for concrete accessibility criteria: https://www.w3.org/TR/WCAG22/. Do not claim conformance based on a partial checklist. Record viewport/state and actual checks; report untested areas rather than inventing screenshots, benchmarks or passes. No mandatory tool installation for ordinary edits.
