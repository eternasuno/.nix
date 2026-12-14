# Authoring .drawio XML

Use XML basics and the diagram-type section already read.

### Containers and groups

For architecture diagrams with nested elements, use draw.io's parent-child containment — do **not** just place shapes on top of larger shapes.

- Add `pointerEvents=0;` to container styles that should not capture connections between children.
- Children set `parent="containerId"` and use coordinates **relative to the container**.

```xml
<mxCell id="svc1" value="User Service" style="swimlane;html=1;startSize=30;fillColor=#dae8fc;strokeColor=#6c8ebf;" vertex="1" parent="1">
  <mxGeometry x="100" y="540" width="300" height="200" as="geometry"/>
</mxCell>
<mxCell id="api1" value="REST API" style="rounded=1;whiteSpace=wrap;html=1;" vertex="1" parent="svc1">
  <mxGeometry x="20" y="40" width="120" height="60" as="geometry"/>
</mxCell>
<mxCell id="db1" value="Database" style="shape=cylinder3;whiteSpace=wrap;html=1;" vertex="1" parent="svc1">
  <mxGeometry x="160" y="40" width="120" height="60" as="geometry"/>
</mxCell>
```

### Connector routing

Extend the XML basics example with decision `4` and edges `11` and `12`. Pin edge `10` with `exitX=1;exitY=0.5;entryX=0;entryY=0.5;`.

```xml
<mxCell id="4" value="Check?" style="rhombus;whiteSpace=wrap;html=1;fillColor=#fff2cc;strokeColor=#d6b656;" vertex="1" parent="1">
  <mxGeometry x="100" y="310" width="160" height="80" as="geometry" />
</mxCell>

<mxCell id="11" value="HTTP/REST" style="edgeStyle=orthogonalEdgeStyle;rounded=1;orthogonalLoop=1;jettySize=auto;html=1;exitX=0.5;exitY=1;exitDx=0;exitDy=0;entryX=0.5;entryY=0;entryDx=0;entryDy=0;" edge="1" parent="1" source="2" target="4">
  <mxGeometry relative="1" as="geometry" />
</mxCell>

<mxCell id="12" value="" style="edgeStyle=orthogonalEdgeStyle;rounded=1;orthogonalLoop=1;jettySize=auto;html=1;exitX=0.5;exitY=1;entryX=1;entryY=0.5;" edge="1" parent="1" source="3" target="4">
  <mxGeometry relative="1" as="geometry">
    <Array as="points">
      <mxPoint x="520" y="350" />
    </Array>
  </mxGeometry>
</mxCell>
```

**Edge style rules:**
- **Animated connectors:** add `flowAnimation=1;` to any edge style to show a moving dot animation along the arrow. Animated in the editor — ideal for data-flow and pipeline diagrams. Example: `style="edgeStyle=orthogonalEdgeStyle;flowAnimation=1;rounded=1;..."`
- Other options: `curved=1;`, `endArrow=none;`, `endArrow=open;` / `endArrow=classicThin;`, `dashed=1;dashPattern=8 8;`, `labelBackgroundColor=#ffffff;`.
- Pin `exitX/exitY/entryX/entryY` on every edge when a node has 2+ connections — distributes lines across the shape perimeter: pick the side facing each peer and spread that side's edges over even slots, so they don't stack or cross at the boundary
- Add `<Array as="points">` waypoints when an edge must detour around an intermediate shape
- **Leave room for arrowheads:** the final straight segment between the last bend and the target shape must be ≥20px long. If too short, the arrowhead overlaps the bend and looks broken. Fix by increasing node spacing or adding explicit waypoints

### Distributing connections on a shape

| Position | exitX/entryX | exitY/entryY | Use when |
|----------|-------------|-------------|----------|
| Top center | 0.5 | 0 | connecting to node above |
| Top-left | 0.25 | 0 | 2nd connection from top |
| Top-right | 0.75 | 0 | 3rd connection from top |
| Right center | 1 | 0.5 | connecting to node on right |
| Bottom center | 0.5 | 1 | connecting to node below |
| Left center | 0 | 0.5 | connecting to node on left |

**Rule:** if a shape has N connections on one side, space them evenly (e.g., 3 connections on bottom → exitX = 0.25, 0.5, 0.75)

### Legend (auto-generate from the palette)

For 3+ semantic colors, include only roles present.

```xml
<mxCell id="legend" value="Legend" style="rounded=0;whiteSpace=wrap;html=1;fillColor=none;strokeColor=#666666;verticalAlign=top;fontStyle=1;" vertex="1" parent="1">
  <mxGeometry x="40" y="890" width="180" height="102" as="geometry"/>
</mxCell>
<mxCell id="leg1" value="" style="rounded=0;html=1;fillColor=#dae8fc;strokeColor=#6c8ebf;" vertex="1" parent="legend">
  <mxGeometry x="10" y="34" width="30" height="16" as="geometry"/>
</mxCell>
<mxCell id="leg1t" value="Service" style="text;html=1;align=left;verticalAlign=middle;" vertex="1" parent="legend">
  <mxGeometry x="50" y="32" width="120" height="20" as="geometry"/>
</mxCell>
<mxCell id="leg2" style="rounded=0;fillColor=#d5e8d4;strokeColor=#82b366;" vertex="1" parent="legend">
  <mxGeometry x="10" y="58" width="30" height="16" as="geometry"/>
</mxCell>
<mxCell id="leg2t" value="Database" style="text;html=1;align=left;verticalAlign=middle;" vertex="1" parent="legend">
  <mxGeometry x="50" y="56" width="120" height="20" as="geometry"/>
</mxCell>
<mxCell id="leg3" style="rounded=0;fillColor=#fff2cc;strokeColor=#d6b656;" vertex="1" parent="legend">
  <mxGeometry x="10" y="82" width="30" height="16" as="geometry"/>
</mxCell>
<mxCell id="leg3t" value="Decision" style="text;html=1;align=left;verticalAlign=middle;" vertex="1" parent="legend">
  <mxGeometry x="50" y="80" width="120" height="20" as="geometry"/>
</mxCell>
```

Rules: swatch colors come from the active palette (preset or the XML basics) with the **role name** as the label (Service, Database, Queue, …); height = `30 + 24 × rows`; the legend is a container (`parent="legend"`, relative coordinates); skip it entirely for single-color diagrams.

### Layout tips

**Spacing — scale with complexity:**

| Diagram complexity | Nodes | Horizontal gap | Vertical gap |
|-------------------|-------|----------------|--------------|
| Simple | ≤5 | 200px | 150px |
| Medium | 6–10 | 280px | 200px |
| Complex | >10 | 350px | 250px |

**Routing corridors:** between shape rows/columns, leave an extra ~80px empty corridor where edges can route without crossing shapes. Never place a shape in a gap that edges need to traverse.

**Grid alignment:** snap main node positions and sizes to multiples of 10.

**Layout defaults:**
- Plan a grid before assigning x/y coordinates
- Group related nodes in the same horizontal or vertical band
- Use `swimlane` cells for logical grouping with visible borders
- Place heavily-connected "hub" nodes centrally with satellites around them so short edges radiate outward instead of crossing
- To force straight vertical connections, pin entry/exit points explicitly on edges:
  `exitX=0.5;exitY=1;exitDx=0;exitDy=0;entryX=0.5;entryY=0;entryDx=0;entryDy=0`
- Center a single child below its parent. Distribute multiple children evenly.
- Prefer a central event bus in the service row and horizontal peer connections where they reduce crossings.

**Avoiding edge-shape overlap:**
- Aim to avoid crossings. Check every edge for occlusion by unrelated shapes and adjust positions or waypoints as needed.
- For tree/hierarchical layouts: assign nodes to layers (rows) to minimize crossings
- When an edge must span multiple rows/columns, route it along the outer corridor, not through the middle of the diagram

