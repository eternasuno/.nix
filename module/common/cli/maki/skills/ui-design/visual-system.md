# Visual System

## Hierarchy

- Decide what a viewer should see first, second, and third, and check in the rendered result that it reads in that order. Cues include size, weight, contrast, position, and space; combining two gives a clear step, one a subtle step.
- Visual structure is information. Borders, dividers, numbering, labels, and cards must encode something about the content. Use numbered markers only for real sequences; use a card only when the content is a separable, actionable unit.
- De-emphasize secondary content with lower contrast or smaller size rather than adding emphasis to everything.

## Typography

- One or two families. When two, make them clearly distinct (e.g., serif display + sans body), not two similar sans-serifs. Choose faces for the subject, not the family you would use on any project.
- Use a modular scale (ratio 1.2–1.333 for dense UI, up to 1.5 for expressive pages). Body text ≥ 16px on web; UI labels ≥ 12px.
- Keep a comfortable measure for the script: roughly 45–80 characters for Latin text, roughly 30–40 characters for CJK. Line-height ~1.5 for body (slightly more for serif), 1.1–1.25 for large headings. Tighten letter-spacing on large display text; add tracking only to small caps or very small text.
- Limit weights to the ones the hierarchy needs (often regular, medium/semibold, bold).
- Use tabular numerals for columns, prices, and changing values. Avoid widows in headings; use `…` and curly quotes.
- For CJK text, prefer system or proper CJK fonts and avoid letter-spacing on body text. Never use synthetic italic; emphasize with weight, color, or locale conventions unless the face has a designed italic.

## Color

- Build roles, not swatches: background, surface(s), text (primary/secondary/disabled), border, primary accent, and semantic success/warning/danger/info. Components reference roles (semantic tokens), not raw hex.
- Mostly neutrals with a restrained accent; let the accent mark interactivity and the one thing that matters. Tinting neutrals slightly toward the brand hue is an option for warmth or coherence.
- On colored backgrounds, check rendered contrast of text and borders; tinting them toward that hue often looks more coherent than neutral gray.
- Dark mode is a separate palette checked on its own. Common options: lighter surfaces for higher elevation, desaturated accents, softened extremes. Re-check every contrast pair.
- Hover, active, focus, and selected states stay distinguishable from rest (contrast change, outline, or fill). Disabled states reduce emphasis but keep text legible.
- Charts: color-blind-safe palettes, direct labels or legends, and a non-color cue for critical series.

## Space and layout

- Use a spacing scale (4/8 base) and apply it by relationship: items inside a group are closer than groups are to each other (proximity carries grouping).
- Every element aligns with something intentional: grid, baseline, edge, or optical center. Correct optically (±1px, icon nudges) when geometry looks wrong.
- Choose alignment deliberately: start-aligned (logical start, so RTL works) for reading and scanning; centered only for short, symmetric content.
- Give content a maximum width; increase gutters on wide screens rather than stretching text.
- Let layouts survive short, average, and very long content without overlap or clipping.

## Depth, shape, and imagery

- Decide the elevation levels the product needs (flat, raised, overlay), keep them consistent, and check that elevated surfaces stay distinguishable in context. Techniques: two-layer shadows (ambient + direct), a subtle semi-transparent border for crisp edges.
- Border radius follows hierarchy. For concentric corners, inner radius = max(0, outer radius − inset between the edges, including border and padding); handle asymmetric insets separately. Do not apply one radius to everything by reflex.
- Icons: one family, one style (outline or filled) per hierarchy level, consistent stroke and size tokens, aligned to text. Never emoji as structural icons. Use official brand assets unmodified.
- Images serve the subject; prefer real photography or purpose-made illustration over generic stock and decorative gradients.
