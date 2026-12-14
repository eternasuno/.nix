# Style Presets — Apply

Keep diagram-type semantics first, then active preset properties, then generic defaults.

## Locations and lookup order

For new diagrams or requested restyles, look up presets in order.

1. `~/.drawio-skill/styles/<name>.json` — optional user presets.
2. `<this-skill-dir>/styles/built-in/<name>.json` — built-ins shipped with the skill:

| Preset | When |
|---|---|
| `default` | baseline look |
| `dark` | dark fills + page background, light strokes; needs the `extras.fontColor`/`edgeColor`/`background` rules below |
| `handdrawn` | sketch/`sketch=1` look |
| `corporate` | restrained business palette |
| `colorblind-safe` | Okabe-Ito palette, distinguishable under color-vision deficiency, thicker strokes |

A user preset shadows a built-in of the same name. Only user presets can have `"default": true`.

An explicit user-selected look takes precedence. Otherwise inspect user preset JSON files, when the directory exists, for `"default": true`: select the sole marked preset, ask the user to choose if multiple are marked, or resolve the name `default` through the lookup order when none is marked. Read and validate the selected JSON before applying it; do not load every built-in preset. Report malformed user JSON instead of silently ignoring a possible default.

**Name normalisation:** always lowercase a preset name before looking up files.

## Applying a preset

Strip leading and trailing `;` from each style fragment and join non-empty fragments with `;`.

**Color lookup.** Use the fill/stroke pair in `palette[roles[role]]`. If missing or empty, try the role’s canonical slot in this list: `service→primary`, `database→success`, `queue→warning`, `gateway→accent`, `error→danger`, `external→neutral`, `security→secondary`. If still empty, use the first populated slot in the listed order. Stay within the preset.

**Decision and container shapes** are not in `preset.roles` — they have shape vocabulary (`preset.shapes.decision`, `preset.shapes.container`) but no role-to-slot mapping. Pick their colors as follows:
- **Decision** → `warning`, then the first populated slot.
- **Container** (swimlane) → use the palette slot matching the tier/grouping the container represents (e.g. a "Services" tier container uses `primary`; a "Data" tier uses `success`). If no tier signal is available, default to `primary`; if that slot is empty, the first populated slot.

**Shape keywords.** Use `preset.shapes[role]` as the **prefix** of the vertex style string (before `whiteSpace=wrap;html=1;...`). Example: for a database role, if `preset.shapes.database = "shape=cylinder3"`, the vertex style starts `shape=cylinder3;whiteSpace=wrap;html=1;fillColor=...`. The six named shape keys are `service`, `database`, `queue`, `decision`, `external`, `container`. Roles `gateway`, `error`, and `security` reuse `preset.shapes.service` unless the preset explicitly populates a key with their name.

**Edges.** Apply routing from `edges.style`, arrowheads from `edges.arrow` and `dashed=1` for relations matching `edges.dashedFor` only where the diagram type leaves each property unspecified. Preserve UML inheritance triangles, ER cardinalities, solid messages and arrowless connections. Add per-edge entry/exit points as needed.

**Fonts.** Append `fontFamily=<preset.font.fontFamily>;fontSize=<preset.font.fontSize>` to every vertex style. Container headers and swimlane titles additionally get `fontSize=<preset.font.titleFontSize>;fontStyle=1` when `preset.font.titleBold` is `true`.

**Extras.**
- `preset.extras.sketch === true` → append `sketch=1` to every vertex style and every edge style.
- `extras.globalStrokeWidth` defaults to `1`. For other values, append `strokeWidth=<n>` to vertices and edges.
- `preset.extras.fontColor` (present) → append `fontColor=<hex>` to every vertex and container style. Required for dark palettes — without it, dark fills render unreadable black text.
- `preset.extras.edgeColor` (present) → append `strokeColor=<hex>;fontColor=<hex>` to every edge style (edges otherwise default to black, invisible on dark backgrounds).
- `preset.extras.background` (present) → set `background="<hex>"` on the `<mxGraphModel>` element.

Preserve structural keywords such as ERD `shape=table;childLayout=tableLayout` and `fillColor=none`. Preset colors override illustrative colors in type examples.

## Preset file validation

When loading any preset, do a lightweight structural check:
- Required top-level fields present (`name`, `version`, `palette`, `roles`, `shapes`, `font`, `edges`).
- `version === 1`.
- Require at least one populated palette slot. Every populated slot must have both `fillColor` and `strokeColor` as `#RRGGBB`.
- `confidence` ∈ {`"low"`, `"medium"`, `"high"`} if present.

On validation failure: warn the user, fall back to built-in conventions for this one diagram, do not mutate the file.
