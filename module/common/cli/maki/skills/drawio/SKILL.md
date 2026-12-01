---
name: drawio
description: Draw.io XML authoring and diagrams.net editor URLs. Use when the requested deliverable must be editable draw.io source or an app.diagrams.net editor link.
---

# Drawio

Produce `.drawio` XML files and `app.diagrams.net` editor URLs. Not for live-canvas or iterative element editing (use `excalidraw`) or PNG/SVG/PDF output without a draw.io source requirement.

## Workflow

1. **Style.** If the user requests a look/preset or `~/.drawio-skill/styles/` exists, read `references/style-presets.md`; otherwise use the defaults in `references/xml-authoring.md`. Preserve existing styling unless re-theming is requested.
2. **Diagram type.** For ERD, UML class, sequence, C4, architecture, ML model, SysML, BPMN, network, or swimlane diagrams, read only the matching section of `references/diagram-types.md`. Simple flowcharts do not need it. Ask only if the type is genuinely ambiguous.
3. **Author.** Read `references/xml-authoring.md`, then write the `.drawio` file. Read `references/shapes.md` before using any shape not listed in xml-authoring; never guess an `mxgraph.*` stencil name (it renders as a blank box).
4. **Validate and encode.**

   ```bash
   nix run nixpkgs#python3 -- <this-skill-dir>/scripts/encode_url.py diagram.drawio   # or: ... < diagram.drawio
   ```

   Use plain `python3` instead when it is already on PATH. Maki's `code_execution` sandbox lacks `zlib`, `xml`, and `urllib` and cannot run the script.

   Accepts uncompressed `mxGraphModel` or `mxfile`. It rejects comments/DTDs, missing root cells `0`/`1`, duplicate IDs, bad parent/source/target references, parent cycles, and edges without a relative `mxGeometry` child, exiting nonzero without a URL. Fix the XML and rerun until it prints the URL.
5. **Deliver** the URL as a plain, unmodified string plus the local `.drawio` path. State that structural checks passed and rendering is unverified. If the URL exceeds about 8 KB (browsers, shells, and chat clients truncate it), deliver only the file and tell the user to open it in diagrams.net (File → Open or drag in).

If the user reports rendering problems, read `references/troubleshooting.md`, fix the XML, and regenerate.
