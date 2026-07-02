# amigahid-pico case

Parametric two-part snap-fit enclosure for the [**amigahid-pico**](https://github.com/borb/amigahid-pico/) PCB.

![Screenshot of the case](assets/amigahid-pico-case.png)

(LLM involved in the case generation, because of my curiosity. (What can be done with proper instructions?)

---

## Prerequisites

- **OpenSCAD** — rendering, preview, and `.csg`/`.stl` export.
- **FreeCAD** — converting the OpenSCAD CSG into a STEP.

---

## Views

The model has a `view` parameter selecting what gets rendered. Override it from the
command line with `-D 'view="..."'` (no need to edit the file):

| `view` | Purpose |
| --- | --- |
| `print` *(default)* | Both parts laid flat for printing — lid flipped lip-up. |
| `parts` | Shell + lid upright, side by side. **Use this for a combined STEP export.** |
| `assembled` | Lid mated onto the shell. |
| `section` | Assembled, sliced through a clip to inspect the snap wedge. |
| `boss_section` | Shell sliced through an insert boss to inspect the blind bore. |
| `shell` | Bottom shell only — one solid. Use this for single-part cable-exit variants. |
| `lid` | Top lid only — one solid. Use this for single-part header/oled variants. |

`shell`/`lid` intentionally export at their natural coordinates (the lid's lip
legitimately hangs to `z < 0`) rather than being re-centred: FreeCAD's `importCSG`
silently drops a `translate()` that wraps a lone top-level object (there's no sibling
to force a real boolean union, unlike `parts`), so any attempt to shift a single-part
view before export would silently not apply.

---

## OpenSCAD — render and export

**Export an STL** (e.g. straight-to-slicer, print layout):

```sh
"$OPENSCAD" -o /tmp/case-print.stl amigahid-pico-case.scad
```

**Export the CSG** needed for the STEP pipeline — use the `parts` view so the two
solids come out upright and cleanly separated:

```sh
"$OPENSCAD" -o /tmp/check.csg -D 'view="parts"' amigahid-pico-case.scad
```

**Render a preview PNG** (handy for sanity-checking a change):

```sh
"$OPENSCAD" -o /tmp/preview.png --imgsize=1200,900 -D 'view="assembled"' amigahid-pico-case.scad
```

---

## FreeCAD — convert CSG → STEP

OpenSCAD's own STEP export is mesh-based; FreeCAD's `importCSG` instead rebuilds
the geometry as a true B-rep (mathematically round cylinders, exact planes), which
is what you want for CAD reuse. The helper scripts live in `tools/`:

**1. Export the STEP** — `tools/to_step.py` opens the CSG, recomputes, and exports the
top-level solid(s):

```sh
"$FREECAD_CLI" tools/to_step.py /tmp/check.csg amigahid-pico-case.step
```

The script reports any failed objects and the top-level solid count/volume. The
`Recompute failed` lines it prints for intermediate nodes are harmless as long as
`FAILED objects: none` and the final object reports `valid=True`.

**2. Verify the STEP** — `tools/verify_step.py` reports solids, face counts, bounding
box, and per-solid volume:

```sh
"$FREECAD_CLI" tools/verify_step.py amigahid-pico-case.step
```

Expected: **2 solids** (shell + lid), both `valid=True`.

---

## End-to-end: regenerate the STEP after editing the SCAD

```sh

# 1. SCAD -> CSG (parts view)
"$OPENSCAD" -o /tmp/check.csg -D 'view="parts"' amigahid-pico-case.scad

# 2. CSG -> STEP
"$FREECAD_CLI" tools/to_step.py /tmp/check.csg amigahid-pico-case.step

# 3. Verify the result
"$FREECAD_CLI" tools/verify_step.py amigahid-pico-case.step
```

### Optional: confirm no features were dropped

The CSG importer is robust but worth spot-checking after structural edits. Render
the same `parts` view to STL, measure its mesh volume, and compare to the STEP's
solid volume — they should match within rounding (~1 mm³):

```sh
"$OPENSCAD" -o /tmp/check.stl -D 'view="parts"' amigahid-pico-case.scad
"$FREECAD_CLI" tools/mesh_vol.py /tmp/check.stl        # OpenSCAD mesh volume
"$FREECAD_CLI" tools/verify_step.py amigahid-pico-case.step   # STEP solid volume(s)
```

A large mismatch means a feature failed to import — re-check the
`to_step.py` output for failed objects.

---

## CI: pre-built variant matrix

[`.github/workflows/case-build.yml`](.github/workflows/case-build.yml) runs the
recipe above headlessly and publishes STEP + STL + a preview PNG for every current
combination of the configurable options, so you don't need OpenSCAD/FreeCAD
installed just to grab a part:

- **Bottom shell** (`oled` doesn't apply — it's lid-only): with and without the
  back-wall cable-exit notch (`keyboard_cable_opening`).
- **Top lid**: the 1x08-header opening style (`keyboard_cable_opening`) crossed with
  the OLED window (`oled`) — 2 x 3 = 6 combinations.

Each variant is uploaded as its own artifact (`amigahid-pico-case-<label>-<sha>`) and
also merged into one bundle (`amigahid-pico-case-<sha>`) on the workflow run's
Summary page. Trigger it manually from the Actions tab (`workflow_dispatch`) or by
pushing a change to the SCAD file on `main`.

---

## Printing notes

- Material: **PETG** (the snap lip flexes; PETG tolerates the relief slits well).
- Mounting: **2× M3 (Voron standard) heat-set inserts**.
  Print orientation is built into the `print` view: the lid comes out lip-up so
  the snap bumps' 45° retention bevels print without overhang.
- After a test print, the main tuning knobs in the SCAD are `pcb_clearance`
  (board fit), the `snap_*` group (snap feel/retention), and the `usba_*` group
  (`usba_height` / `usba_z_above_pcb` for the USB-A opening size and height).
  The OLED display window and internal lid standoffs are controlled by the
  `oled_*` group. Set `oled_display_size` to `"1.3"` or `"0.96"`; the 0.96"
  profile uses a 21.74 x 10.86 mm active-area window.
- The keyboard cable exit is selected with `keyboard_cable_opening`: `"top"`
  keeps the original rectangular lid window, while `"side"` moves it to a
  5 mm U-shaped notch in the middle of the far/back wall of the bottom shell.
