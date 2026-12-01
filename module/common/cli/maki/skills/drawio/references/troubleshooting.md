# Troubleshooting

Structural errors (root cells, IDs, references, self-closing edges, comments) are rejected by `encode_url.py`; this table covers problems that pass validation.

| Symptom | Fix |
|---------|-----|
| Label shows raw entities or markup | Add `html=1` to the cell style |
| Literal `\n` in a label | Use `&#xa;` inside `value` |
| Broken text around `&`, `<`, `>`, `"` | Escape as `&amp;` `&lt;` `&gt;` `&quot;` |
| Shape renders as a blank box | Guessed `shape=mxgraph.*` name; replace with a style from `shapes.md` |
| Overlapping shapes | Use the spacing table in `xml-authoring.md`; leave routing corridors |
| Edges cross shapes | Add waypoints, distribute entry/exit points, or increase spacing |
| Arrowhead overlaps a bend | Make the final segment ≥20px: more spacing or waypoints |
| URL opens an empty diagram | The `#create=…` fragment was cut at `#` or `&` by a shell; pass the URL verbatim |
| Hand-built URL fails on CJK/emoji ("URI malformed") | Regenerate with `encode_url.py` |

If a URL still fails, deliver the `.drawio` file; the diagrams.net editor is the final validator.
