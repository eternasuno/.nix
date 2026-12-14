---
name: excalidraw
description: Live Excalidraw creation, precise layout, visual refinement, screenshots and round-trip edits. Explicit format wins. Not for draw.io XML, .drawio files, or diagrams.net links (use drawio).
---

# Excalidraw

## Interface and resources

1. Prefer MCP. Inspect with `describe_scene` (no status tool).
2. Otherwise run CLI `status`. Use an installed compatible CLI or, if network/package execution is permitted, `npx -y mcp-excalidraw-server <command>`. Ask before persistent installation.
3. REST last. Check `GET /health` when reachable.

Record visible services and tabs before work. Preserve unrelated content and existing resources, including those of uncertain ownership. Stop only what this task started unless needed for delivery. Disclose what stays running.

Check the active version. Read [cheatsheet](references/cheatsheet.md) sections as needed for interface syntax, snapshots, server options, export or exit codes. Read Element fields when creating or modifying elements and Palette when choosing colors.

Element operations, snapshots and scene JSON I/O work without a browser. Screenshots, image export, Mermaid and viewport control need an open browser tab.

## Workflow

1. Before editing, inspect via MCP `describe_scene`, CLI `describe` or REST `GET /api/elements`. Identify targets by ID or label before writing, never by coordinates alone. Snapshot before risky changes (replace, clear or bulk delete). Bound arrows reroute when endpoints move.
2. For creation, precise layout always requires direct elements. Use them also for custom architecture, annotated cloud diagrams and layouts Mermaid handles poorly. Otherwise, for Mermaid input or a clean fit to a standard flowchart, sequence or ER diagram, render Mermaid and skip to step 4.
3. Direct drawing only: plan from top left `(0, 0)`, x right, y down. Estimate width from the longest line at actual font size (CJK wider), minimum 160px. Allow ~60px height for one line, ~80px for two. Batch complex diagrams. Create shapes with stable IDs before binding arrows.
4. Inspect a screenshot after each batch or Mermaid render. Check fit visually. Fix and recheck failures before continuing.
5. Export locally by default. Upload (`share`, `export_to_excalidraw_url`) only on explicit request with clear scope after the final screenshot passes.

## Quality gate

- Show all text. Body ≥16px, titles ≥20px. Solid shape fills, dashed strokes for zones or async flows.
- Independent same-level nodes must not overlap. Leave ≥40px between them (≥120px for labeled arrows). Use ~50px padding around zone children. Exempt bound text and connection endpoints.
- Route around unrelated elements and along zone perimeters. Curve fan-outs and detours, use elbows across lanes.
- Keep arrow labels short and necessary. Omit on dense diagrams.
- Use independent text near large zones' top edges instead of bound labels.
- For duplicate bound text, inspect `containerId` and let auto-sync settle before cleanup.

Done on delivery with user work preserved and final screenshot checked. Only if no browser is available, report visual quality as unverified.
