# kompas-local — MCP server for KOMPAS-3D

A local [Model Context Protocol](https://modelcontextprotocol.io) server that lets AI assistants
(Claude Code, Claude Desktop, Cursor, Cline, …) build **3D parts and 2D drawings in KOMPAS-3D**
through its COM API.

<p align="center"><img src="docs/ped-117/cutaway.png" alt="Cutaway model of a submersible induction motor built by the assistant in KOMPAS-3D" width="760"></p>

- **Runs fully offline** on the engineer's own machine: no cloud, no accounts.
- **Self-checking.** Every operation reports the volume change and bounding box, so the AI verifies
  its own work; failed operations are removed from the model automatically.
- **The AI sees the result.** Screenshots of the model and drawing sheets are returned to the
  assistant after each step.
- **Native KOMPAS objects.** Dimensions, roughness symbols, datums, tolerance frames, section lines and
  texts are created as real KOMPAS objects that stay editable.

> The source code is private. This repository is a public showcase of the project.

## Showcase: submersible motor ПЭД-117

A complete design package for a submersible induction motor. This kind of motor drives the
electric submersible pump (ESP) in an injection well of a reservoir pressure maintenance
system. The AI assistant built everything in KOMPAS-3D through kompas-local, without touching the mouse:

- **3D model**: 20 separate bodies with real clearances and a quarter cutaway. It contains the hollow
  shaft, three rotor packs, intermediate and lower bearings, an 18-slot stator core with winding,
  the housing, the base with an oil filter, the head with a thrust bearing, the cable entry, the spline
  coupling and the flange fasteners.
- **Assembly drawing, A1, 1:1**: half section and half view with a break, section A-A, 16 position
  leaders, dimensions, a technical characteristic and technical requirements. All annotations are native,
  editable KOMPAS objects. Adjacent parts are hatched differently, and the shaft and fasteners are not sectioned
  (GOST 2.305/2.306).
- **Specification** per GOST 2.106 (form 1): 17 positions, numbered in specification order.

Model, drawing and specification come from one geometry description, so changing a dimension
rebuilds all three in a single call.

<p align="center"><img src="docs/ped-117/ped-117-build.gif" alt="The model being built in KOMPAS-3D, sped up" width="560"></p>

Screen recording of the whole run, model → drawing → specification (about 1 min, sped up):
[ped-117-build.mp4](docs/ped-117/ped-117-build.mp4)

| Assembly drawing (A1) | Specification (A4) |
|---|---|
| <a href="docs/ped-117/PED-117-assembly-drawing.pdf"><img src="docs/ped-117/assembly-drawing.png" alt="Assembly drawing of the motor" width="520"></a> | <a href="docs/ped-117/PED-117-specification.pdf"><img src="docs/ped-117/specification.png" alt="Specification" width="250"></a> |

Click an image for the PDF. This is a teaching model: the active section is shortened.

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

## Disclaimer

This is a non-commercial educational project. It is not affiliated with, endorsed by or sponsored by ASCON.
KOMPAS-3D is a trademark of ASCON; it is mentioned only to describe compatibility.

© 2026 vf-engineering. All rights reserved.
