---
name: excalidraw
description: Live Excalidraw canvas creation and element-level editing. Use when a diagram requires iterative visual refinement, precise layout control, screenshots, or Excalidraw round-trip editing.
---

# Excalidraw

Live-canvas work: iterative refinement, precise element editing, screenshots, image export, and `.excalidraw` round trips. Draw.io XML and diagrams.net links belong to `drawio`.

## Interface and resources

1. Prefer Excalidraw MCP tools when available.
2. Otherwise use an installed compatible CLI, or `npx -y mcp-excalidraw-server <command>` only when network/package execution is permitted; never install persistently without asking.
3. Use REST only as a last resort.

Read only the relevant sections of `references/cheatsheet.md` for CLI/MCP/REST syntax, snapshots, server options, export, exit codes, or troubleshooting; check the active tool version.

Canvas-touching, screenshot, image-export, Mermaid, and viewport operations need an open browser tab. Before work, run `status` and record pre-existing services and tabs. Preserve user-owned resources and unrelated canvas content; stop only what this task started unless delivery needs it, and disclose what remains running.

## Creation mode

- Mermaid when the input is Mermaid or maps cleanly to a standard flowchart, sequence, or ER diagram.
- Direct elements for custom architecture, annotated cloud diagrams, exact coordinates, or layouts Mermaid expresses poorly.

## Workflow

1. Plan the coordinate grid: `(0, 0)` is top-left, x grows right, y grows down. Shape width `max(160, labelCharCount * 12)`, height about 60px for one line, 80px for two.
2. Create shapes with stable IDs, then arrows bound to them (`text` on shapes, `startElementId`/`endElementId` on arrows in CLI/MCP; raw REST formats differ — see the cheatsheet). Build complex diagrams in meaningful batches.
3. After each batch, take a screenshot and actually view it. If the quality gate fails, fix and re-screenshot before continuing.
4. To edit an existing diagram, run `describe` first and locate elements by stable ID or label, never coordinates alone. Save a snapshot before risky changes. Bound arrows reroute when endpoints move.
5. Export locally by default. Upload externally (`share`, `export_to_excalidraw_url`) only on explicit user request with a clear content scope, and only after the final screenshot passes.

## Quality gate

- Text fully visible; body ≥16px, titles ≥20px. Solid fills for shapes, dashed strokes for zones or async flows.
- No overlapping shapes; zones contain children with about 50px padding; ≥40px between elements and ≥120px where arrows carry labels.
- Arrows do not cross unrelated elements: add curved routes for fan-out or gentle detours and elbowed routes for cross-lane paths; route around zones along the perimeter instead of long diagonals.
- Arrow labels are short and necessary; omit them on dense diagrams.
- Large background zones use an independent text element near the top edge, not bound `text`/`label.text`.
- If bound text appears duplicated, inspect text elements with `containerId` and let auto-sync settle before cleaning up.

Done when the requested diagram or export is delivered, the final screenshot has been inspected, and unrelated canvas content and user work are preserved. Without a browser tab, visual verification is blocked: report the result as unverified, not complete.
