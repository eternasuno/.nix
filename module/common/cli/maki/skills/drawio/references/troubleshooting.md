# Troubleshooting

Structural errors (root cells, IDs, references, self-closing edges, comments) are rejected by `encode_url.py`; this table covers problems that pass validation.

| Symptom | Fix |
|---------|-----|
| Raw markup, broken text or literal `\n` | Check label formatting in the skill’s XML basics |
| Blank box | Replace unknown stencils using the workflow’s shape lookup |
| Overlapping shapes | See Layout tips in `xml-authoring.md` |
| Edges cross shapes or arrowheads overlap bends | See Connector routing in `xml-authoring.md` |
| URL opens an empty diagram | The `#create=…` fragment was cut at `#` or `&` by a shell; pass the URL verbatim |
| Hand-built URL fails on CJK/emoji ("URI malformed") | Regenerate with `encode_url.py` |

If a URL still fails, deliver the `.drawio` file; the diagrams.net editor is the final validator.
