# CLAUDE.md — amigahid-pico case

Project-specific notes for working on the 3D-printed enclosure. Read this before
editing [`amigahid-pico-case.scad`](amigahid-pico-case.scad).

## What this is

A parametric two-part snap-fit case for the amigahid-pico PCB, authored in OpenSCAD
and exported to STEP via FreeCAD. See [`README.md`](README.md) for the command-line
workflow. The PCB it wraps is [`amigahid-pico.step`](amigahid-pico.step) (reference).

## Toolchain (Windows, run from Git Bash)

```sh
OPENSCAD="/c/Users/fboldog/Applications/OpenSCAD-2026.06.21-x86-64/openscad.exe"
FREECAD="/c/Users/fboldog/Applications/FreeCAD_1.1.1-Windows-x86_64-py311/FreeCADCmd.exe"
```

- Helper scripts live in `tools/` (`to_step.py`, `verify_step.py`, `mesh_vol.py`).
- Scratch output (`.csg`, `.stl`, `.png`) goes in `tmp/` — **never** the project root
  and never the system temp.
- Regenerate STEP: SCAD → `tmp/check.csg` (view="parts") → `tools/to_step.py` → STEP.
  Full recipe is in the README.

## CI (GitHub Actions)

[`.github/workflows/case-build.yml`](.github/workflows/case-build.yml) runs the same
recipe headlessly on `ubuntu-latest`, triggered on push to `main` (paths: the SCAD
file, `tools/**`, or the workflow itself) or manual `workflow_dispatch`.

- OpenSCAD and FreeCAD are fetched as Linux AppImages (extracted via
  `--appimage-extract`, no FUSE needed) and cached between runs. **`OPENSCAD_VERSION`
  / `FREECAD_VERSION` (and their `_URL`s) at the top of the workflow must be bumped in
  lockstep with the versions pinned above** whenever the local toolchain is upgraded —
  nothing enforces this automatically.
- The job fails loudly (not silently falls back) if a pinned AppImage's internal
  layout ever changes: it locates `openscad`/`FreeCADCmd` via `find` and errors out
  with a directory listing if the binary isn't where expected, rather than guessing.
- Mirrors the README's feature-completeness check: fails the build if
  `to_step.py` reports failed objects, if the STEP doesn't contain exactly 2 solids,
  or if mesh vs. STEP volume diverges by more than 5 mm³.
- Uploads `amigahid-pico-case.step`, `tmp/case-print.stl`, and `tmp/preview.png` as a
  build artifact.
- Only builds the default variant — it does **not** matrix-build the
  `oled_display_size` / `keyboard_cable_opening` combinations.

## Hard-won lessons (don't relearn these)

### Coordinate frame / mirroring
- KiCad is **Y-down** and its STEP exporter **negates Y**. The case is oriented with
  USB-A on the front wall, so the board sits 180°-rotated vs the KiCad STEP frame.
- **Every board-referenced X must go through `board_x()`** (mirror). This applies to
  connector cutouts *and* insert bosses. Forgetting it produces an X-flipped layout
  that looks plausible but puts openings on the wrong side. This was a real bug.

### FreeCAD CSG → STEP
- FreeCAD's `importCSG` rebuilds true B-rep solids (round cylinders, exact planes) —
  that's why we export via CSG, not OpenSCAD's mesh-based STEP.
- **`offset()` breaks the importer.** Rounded boxes use `rounded_box()` (primitive
  union of cubes + corner cylinders), not an `offset()`'d 2-D profile. Don't
  reintroduce `offset()`.
- **`hull()` breaks the importer too** — same failure (`Null input shape`, `FAILED
  objects` non-empty). The edge chamfers (`chamfer_band()`/`chamfered_box()`) are
  built from primitives — trapezoid prisms for the straight runs + frustum cones for
  the corners — *not* a `hull()` loft between two profiles. Don't reintroduce `hull()`.
  General rule: anything that makes the importer compute a convex hull or a 2-D
  offset is off-limits; stick to primitive unions/differences of cubes/cylinders/cones.
- `to_step.py` prints `Recompute failed` for intermediate nodes — **harmless** as
  long as `FAILED objects: none` and the top-level object is `valid=True`.
- **Always cross-check feature completeness** after structural edits: STL mesh volume
  (`mesh_vol.py`) vs STEP solid volume (`verify_step.py`) should match within ~1 mm³.
  A big mismatch = a cutout/boss silently failed to import.

### 3D-printing constraints (user prints PETG, lid prints lip-up)
- The lid is printed flipped (lip-up) so snap bumps print without overhang. This is
  why the **bump retention face is a 45° bevel, not a flat shelf** — a flat shelf
  would be a downward overhang on the lid. Don't "fix" it back to a flat shelf.
- Retention/looseness is tuned on the **pocket (shell) side**, not the bump. The 45°
  bevel drops the bump's catch corner by `snap_protrusion`; the pocket ceiling
  (`snap_pocket_z_top`) is aligned to that corner so the seated lid has only
  `seat_clearance` of vertical play. Keep the pocket ceiling flat (90°) — matching it
  to 45° would cam the lid out, not retain it.
- Relief slits sit just **outside** the bump edges (inner edge flush with the bump),
  so they never undercut the bump and leave printable side overhangs.
- Heat-set inserts: Voron M3×5×4 (CNC Kitchen) → 4.4 mm bore, ≥1.6 mm wall, blind
  hole L+1 = 5 mm with ~1 mm base. `$fa=4 / $fs=0.3` keep the bores round (defaults
  would facet and undersize them).

### Connector openings (which get a cutout, which don't)
- **Openings**: USB-A (front wall), 2× IDC 2×5 (top lid), 1×08 header (top lid).
- **No opening (internal)**: RPi Pico micro-USB (firmware only), 1×04 (future
  display), 1×06 (debug pins).
- Connector positions are **body centres**, not pin-1/footprint anchors. IDC pads run
  long along **Y**, not X — orientation matters.

## Layout gotchas

- Two PCB **support studs** (no insert) mirror the bosses on the opposite side so the
  board rests on four points. The **front stud sits under the 1×08 header** and fouls
  its legs — it's pulled toward USB-A by `stud_usba_offset` (5 mm). Only the front
  stud is offset; the back one is at its mount-hole position.

## Conventions

- Parameters are named for their function (e.g. `pcb_clearance`, `snap_protrusion`,
  `usba_z_above_pcb`), grouped in labelled sections at the top of the file. When you
  add a tunable value, **lift it to a top-level parameter** rather than burying a
  literal in a module — the user has asked for this repeatedly.
- `$fa`/`$fs`/`$fn` are reserved OpenSCAD specials — they can't be renamed.
- Main tuning knobs after a test print: `pcb_clearance` (fit), the `snap_*` group
  (snap feel), the `usba_*` group (USB-A opening), `stud_usba_offset` (stud clearance).
