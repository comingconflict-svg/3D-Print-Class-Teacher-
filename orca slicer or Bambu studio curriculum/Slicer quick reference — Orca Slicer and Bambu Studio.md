# Slicer quick reference — Orca Slicer and Bambu Studio

Use this page when a lesson says "the slicer." Orca Slicer and Bambu Studio share most of their layout, so most rows are the same. The **PrusaSlicer** column shows the name the original lessons use, for teachers switching over. A dash means the original lessons don't use that feature.

Checked against the Orca Slicer wiki (orcaslicer.com/wiki) and the Bambu Lab wiki (wiki.bambulab.com) in November 2026. Menus can move between versions. If something is not where this page says, check that wiki before teaching.

## Which slicer for which printer
| Printer | Slicer | Printer preset |
|---|---|---|
| Prusa CORE One (stock high-flow 0.4 mm nozzle) | Orca Slicer 2.3.1 or newer | Prusa CORE One HF, 0.4 mm nozzle |
| Bambu Lab A1, A1 mini, P1S, X1, H2D, and others | Bambu Studio (or Orca Slicer) | Your printer, 0.4 mm nozzle |

Bambu Studio has no Prusa CORE One profile. Its Prusa list is only the MK3S and MINI.

## Class presets
| Preset | Orca Slicer (CORE One) | Bambu Studio (Bambu Lab printer) |
|---|---|---|
| Printer | Prusa CORE One HF 0.4 nozzle | e.g. Bambu Lab A1 0.4 nozzle |
| Filament | Generic PLA @Prusa CORE One HF 0.4 | Generic PLA, or Bambu PLA Basic |
| Process to start from | 0.20mm SPEED @CORE One HF 0.4 | 0.20mm Standard @BBL A1 (or your printer) |
| Class_PLA_0.20 changes | Wall loops 2, Sparse infill density 15%, Brim type Auto or Outer brim only for small parts | Same |

Save a preset with the save icon next to its drop-down.

## Where things are
| Job | PrusaSlicer (original lessons) | Orca Slicer | Bambu Studio |
|---|---|---|---|
| Add a printer | Configuration Wizard | Configuration Wizard, or Printer drop-down > Select/Remove printers (system presets) | Setup Wizard, Printer Selection |
| Main screen | Plater | Prepare tab | Prepare tab |
| Hide hard settings | Simple / Advanced / Expert | Mode selector on the sidebar: Simple / Advanced / Expert (Developer in Preferences) | Advanced toggle in the Process section |
| Import a model | Add button | Add (top toolbar, Ctrl+I), File > Import, or drag and drop | Add (top toolbar, Ctrl+I), or drag and drop |
| Perimeters / walls | Print Settings > Layers and perimeters | Process > Strength > Wall loops | Process > Strength > Wall loops |
| Infill | Right panel | Process > Strength > Sparse infill density | Process > Strength > Sparse infill density |
| Brim | Right panel checkbox | Process > Others > Brim type | Process > Others > Brim type |
| Supports | Right panel Supports menu | Process > Support > Enable support, Type, On build plate only | Same |
| "Support on build plate only" | Supports menu | Enable support + On build plate only | Same |
| "For support enforcers only" | Supports menu | Type normal(manual) or tree(manual) | Same |
| Paint supports | Paint-on supports | Support Painting (L) | Support Painting (L) |
| Paint the seam | Seam painting | Seam Painting (P) | Seam painting (P) |
| Lay a face flat | Place on Face | Place on Face (F) | Lay on face (F) |
| Auto orient | — | Auto orient (Q) | Auto orient button |
| Rotate / Scale / Move | Rotate | R / S / M | R / S / M |
| Cut | — | Cut (C) | Cut (C) |
| Text in the slicer | — | Text (T) | Text tool |
| Per-object settings | — | Process: switch Global to Objects | Process: switch Global to Objects |
| More than one plate | — | Add plate (top toolbar) | Add plate (top toolbar) |
| Slice | Slice now | Slice plate (Ctrl+R), or Slice all | Slice plate (Ctrl+R), or Slice all |
| Save project | File > Save project | File > Save Project (Ctrl+S) | File > Save Project (Ctrl+S) |
| Send a print | Export G-code / bgcode, PrusaLink, Prusa Connect | Export G-code file (Ctrl+G), or Print plate / Upload and Print through a Physical Printer (PrusaLink or Prusa Connect) | Print plate, Send, or Export plate sliced file (.gcode.3mf) |
| Calibration tests | None | Calibration menu | Calibration tab (Flow Dynamics, Flow Rate). Manual tests after you turn on Developer mode in Preferences |
| Browse models | Printables tab | Your web browser | Home tab (MakerWorld), or your web browser |

## Screenshots
These lessons do not use screenshots. If you add some for your class, take them from your own installed version so the menus match.
