---
name: drawio
description: Honor the requested format or editor. Use for draw.io, .drawio or diagrams.net output, including editor links and iterative layout edits to .drawio files.
---

# Drawio

An explicit format or editor wins. Otherwise use `excalidraw` for live-canvas edits. Skip standalone PNG/SVG/PDF output without a draw.io requirement.

## Workflow

1. **Style.** Keep existing styles unless explicitly restyling. For new diagrams or requested restyles, read `references/style-presets.md` if a look is requested or `~/.drawio-skill/styles/` exists. Otherwise use XML basics below.
2. **Diagram type.** In `references/diagram-types.md`, read the matching section for ERD, UML class, sequence, C4, architecture, ML model, SysML, BPMN or network diagrams. For enhanced flowcharts read Flowchart (enhanced). For swimlanes read both Cross-Functional Flowchart and Flowchart (enhanced). Skip for simple flowcharts. Ask only if the type is genuinely ambiguous.
3. **Author.** Write `.drawio` using XML basics. Read `references/xml-authoring.md` for complex layout, multiple connections on a node, containers or legends (add one for 3+ semantic colors). Use the XML guide and the diagram-type section already read. Consult `references/shapes.md` only if neither covers the shape. Never guess `mxgraph.*` names.
4. **Validate and encode.**

   ```bash
   nix run nixpkgs#python3 -- <this-skill-dir>/scripts/encode_url.py diagram.drawio   # or: ... < diagram.drawio
   ```

   Use plain `python3` instead when it is already on PATH. Maki's `code_execution` sandbox lacks `zlib`, `xml`, and `urllib` and cannot run the script.

   Accepts uncompressed `mxGraphModel` or `mxfile`. It rejects comments/DTDs, missing root cells `0`/`1`, duplicate IDs, bad parent/source/target references, parent cycles, and edges without a relative `mxGeometry` child, exiting nonzero without a URL. Fix the XML and rerun until it prints the URL.
5. **Deliver** the URL as a plain, unmodified string plus the local `.drawio` path. State that structural checks passed and rendering is unverified. If the URL exceeds about 8 KB (browsers, shells, and chat clients truncate it), deliver only the file and tell the user to open it in diagrams.net (File → Open or drag in).

If the user reports rendering problems, read `references/troubleshooting.md`, fix the XML, and regenerate.

## XML basics

```xml
<mxfile host="drawio" version="26.0.0">
  <diagram id="containers" name="Containers">
    <mxGraphModel>
      <root>
        <mxCell id="0" />
        <mxCell id="1" parent="0" />
        <mxCell id="2" value="Service" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#dae8fc;strokeColor=#6c8ebf;" vertex="1" parent="1">
          <mxGeometry x="100" y="100" width="160" height="60" as="geometry" />
        </mxCell>
        <mxCell id="3" value="DB" style="shape=cylinder3;whiteSpace=wrap;html=1;fillColor=#d5e8d4;strokeColor=#82b366;" vertex="1" parent="1">
          <mxGeometry x="460" y="100" width="120" height="60" as="geometry" />
        </mxCell>
        <mxCell id="10" style="edgeStyle=orthogonalEdgeStyle;rounded=1;orthogonalLoop=1;jettySize=auto;html=1;" edge="1" parent="1" source="2" target="3">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
      </root>
    </mxGraphModel>
  </diagram>
</mxfile>
```

- Omit XML comments. Keep root cells `0` and `1`, unique cell IDs per page and `parent="1"` outside containers. For cross-page links, match `link="data:page/id,containers"` to the page ID above.
- Set `html=1` for text. Escape `&amp;`, `&lt;`, `&gt;`, `&quot;` in attributes. Use `&#xa;` for label breaks.
- Default to `rounded=1` for services/modules, `ellipse;` for start/end, `rhombus;` for decisions, `shape=cylinder3;` for databases and `swimlane;` for titled containers.
- Give every edge existing endpoints and a relative geometry child. Use the example’s orthogonal routing and rounded corners unless the diagram type or preset specifies otherwise.

### Color palette (fillColor / strokeColor)

Default colors without a preset.

| Color name | fillColor | strokeColor | Use for |
|-----------|-----------|-------------|---------|
| Blue | `#dae8fc` | `#6c8ebf` | services, clients |
| Green | `#d5e8d4` | `#82b366` | success, databases |
| Yellow | `#fff2cc` | `#d6b656` | queues, decisions |
| Orange | `#ffe6cc` | `#d79b00` | gateways, APIs |
| Red/Pink | `#f8cecc` | `#b85450` | errors, alerts |
| Grey | `#f5f5f5` | `#666666` | external/neutral |
| Purple | `#e1d5e7` | `#9673a6` | security, auth |
