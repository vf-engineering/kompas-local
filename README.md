# kompas-local — MCP server for KOMPAS-3D

A local [Model Context Protocol](https://modelcontextprotocol.io) server that lets AI assistants
(Claude Code, Claude Desktop, Cursor, Cline, …) build **3D parts and 2D drawings in KOMPAS-3D**
through its COM API.

<p align="center"><img src="docs/drawing.png" alt="A drawing made by the assistant through kompas-local" width="720"></p>

- **Runs fully offline** on the engineer's own machine: no cloud, no accounts.
- **Self-checking.** Every operation reports the volume change and bounding box, so the AI verifies
  its own work; failed operations are removed from the model automatically.
- **The AI sees the result.** Screenshots of the model and drawing sheets are returned to the
  assistant after each step.
- **Native KOMPAS objects.** Dimensions, roughness symbols, datums, tolerance frames, section lines and
  texts are created as real KOMPAS objects that stay editable.

> The source code is private. This repository is a public showcase of the project.

## Example

Request to the assistant:

> Create a 60×40×10 mm steel plate in KOMPAS with four Ø6 through holes, R5 corner fillets and a
> 1 mm chamfer on the top edges. Then make an A4 drawing of it with dimensions and a title block.

The assistant calls `new_part` → `sketch` → `extrude` → `fillet` → `sketch` → `extrude(cut)` →
`chamfer` → `screenshot`, checking the volume after each step (four Ø6×10 holes remove exactly
1131 mm³), then `new_drawing` → `draw` → `stamp` → `drawing_screenshot` → `save_drawing`.

The 3D part below and the drawing at the top of this page were both produced this way — by the
server itself, without touching the mouse:

<p align="center"><img src="docs/part.png" alt="Plate built by the assistant in KOMPAS-3D" width="360"></p>

## Capabilities

### 3D parts
- sketches on standard or offset planes and on planar faces: circles, rectangles, lines, arcs, polygons, axis lines
- extrusion and cut: one side, both sides, symmetric, through all, with draft
- revolved bodies and revolved cuts
- fillets and chamfers (edges picked by points lying on them)
- material and density, mass properties, feature tree, bounding box
- model screenshots in any standard view
- export to `.m3d`, STEP, STL, IGES, X_T, SAT, VRML, JT

### 2D drawings
- new sheets A0…A4 with frame and title block (GOST 2.104), filling the title block
- a whole batch of 2D shapes in one call: lines, arrows, texts with real sub/superscripts,
  dimensions, roughness, datums, geometric tolerances, section lines, leaders, technical requirements
- **labels avoid lines automatically**: every label is moved to the nearest free spot, or taken out
  with a thin leader when it's crowded; the response lists what was moved
- **frame check** after every batch: anything crossing the frame or the title block is reported
- builders for mechanism-analysis coursework: velocity/acceleration plans, force polygons,
  kinematic diagrams with graphical differentiation
- rebuilding a sheet or a whole set of sheets from scripts in a single call, with `.cdw` + `.pdf` output

### Scripting
- arbitrary Python with access to the KOMPAS API for anything not covered above

## Requirements

- Windows with KOMPAS-3D installed (tested on KOMPAS-3D v25)
- Python 3.11+
- any MCP client: Claude Code, Claude Desktop, Cursor, Cline, …

## Related projects

- [bbb-lectures](https://github.com/vf-engineering/bbb-lectures) — turns BigBlueButton lecture recordings into frames, OCR text and a transcript
- [odt-notes](https://github.com/vf-engineering/odt-notes) — edits ODT/DOCX engineering reports via LibreOffice

## Contact

Interested in using it or in a demo — open an issue in this repository or write on X:
[@Vasiliypvm3b](https://x.com/Vasiliypvm3b).

© 2026 vf-engineering. All rights reserved.
