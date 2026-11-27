# Lesson 2 — Orca Slicer or Bambu Studio, Printables, and MakerWorld

**Time:** 45 minutes main lesson  
**Goal:** Students can download a legal model, open it in Orca Slicer (or Bambu Studio) on the class printer profile, slice it, and read Preview well enough to say whether it needs supports.

> **Which slicer?** Orca Slicer and Bambu Studio come from the same family and look almost the same. Use **Orca Slicer** for the Prusa CORE One. It has a built-in CORE One profile (Orca Slicer 2.3.1 or newer). Use **Bambu Studio** if your class prints on a Bambu Lab printer (A1, P1S, X1, H2D, and so on). Bambu Studio has no CORE One profile. Where the two differ, this plan says so in a **Bambu Studio:** line.

## Learning targets
1. Get this lesson’s files from the student GitHub repo.
2. Use Printables or MakerWorld.
3. Check the license before downloading.
4. Import STL or 3MF into the slicer.
5. Confirm printer, nozzle, and filament. Orca Slicer: Prusa CORE One HF, 0.4 mm nozzle, Generic PLA. Bambu Studio: your Bambu Lab printer, 0.4 mm nozzle, Generic PLA or Bambu PLA Basic.
6. Use Class_PLA_0.20: 0.20 mm layer, 2 wall loops, 15% sparse infill density, brim on small parts.
7. Slice, open Preview, and explain time, grams, and supports.

## Materials
- Laptops with Orca Slicer 2.3.1 or newer (current stable recommended), or Bambu Studio for Bambu Lab printers
- Class printer profile already added
- Last lesson’s demo print
- Allowed search words on the board
- Student repo URL
- Place to collect 3MF files

## Teacher prep
- [ ] On every machine, add the printer.
  - **Orca Slicer:** the Configuration Wizard runs on first launch. Under Prusa Research, tick **Prusa CORE One HF** with the 0.4 mm nozzle (the stock high-flow nozzle). To add it later, open the Printer drop-down and choose **Select/Remove printers (system presets)**.
  - **Bambu Studio:** the Setup Wizard runs on first launch. Pick your login region, then your Bambu Lab printer and nozzle under Printer Selection, then filaments under Filament Selection.
- [ ] Filament preset chosen. Orca Slicer: **Generic PLA @Prusa CORE One HF 0.4**, or a class PLA preset you saved. Bambu Studio: **Generic PLA** or **Bambu PLA Basic**.
- [ ] Process preset named **Class_PLA_0.20** saved.
  - **Orca Slicer:** start from **0.20mm SPEED @CORE One HF 0.4**.
  - **Bambu Studio:** start from **0.20mm Standard @BBL** plus your printer (for example **0.20mm Standard @BBL A1**).
  - Then, in both: Strength tab, set **Wall loops** to 2 and **Sparse infill density** to 15%. On the Others tab, set **Brim type** to Auto, or Outer brim only, for small parts. Click the save icon next to the Process preset and name it Class_PLA_0.20.
- [ ] Printables and MakerWorld bookmarked. **Bambu Studio:** the Home tab can also browse MakerWorld inside the app.
- [ ] Three approved models test-sliced
- [ ] Lesson 2 student file is in the student repo

## Approved first downloads
No weapons. No copyrighted movie-accurate helmets.

Searches: calibration cube, phone stand, cable clip, fidget low poly, hook, benchy

Sites: https://www.printables.com and https://makerworld.com

## License talk
- Read the license on the model page
- Classroom use is usually fine on these two sites
- Remix allowed means you may change it later
- Non-commercial means you do not sell the print
- Credit the designer if you share a photo
- If the page is vague, pick another model

## Agenda

### 0:00–0:05 — GitHub
Open the student repo and the Lesson 2 file first.

### 0:05–0:12 — Print autopsy
Where did it touch the plate? Can you see layers? Would this shape have needed supports?

### 0:12–0:22 — Slicer tour
Keep the settings view simple today.
- **Orca Slicer:** the mode selector on the sidebar has Simple, Advanced, and Expert (plus Developer, set in Preferences). Stay in Simple.
- **Bambu Studio:** leave the **Advanced** toggle next to the Process settings off.

On the **Prepare** tab, find:
- the **Printer**, **Filament**, and **Process** sections in the left sidebar
- the Process tabs: Quality, Strength, Speed, Support, and Others (Orca Slicer also has Multimaterial)
- **Wall loops** and **Sparse infill density** on the Strength tab
- **Enable support** on the Support tab
- **Brim type** on the Others tab
- the **Add** button (first button on the top toolbar, Ctrl+I)
- **Slice plate** at the top right
- **Preview**, the layer slider, and the time and filament estimate

Also point at the main tabs across the top: Home, Prepare, Preview, Device, Project, and Calibration. Some versions also show Multi-device.

Say: STL is the shape. The slicer cuts it into layers. The CORE One runs plain G-code from Orca Slicer. A Bambu Lab printer runs a .gcode.3mf from Bambu Studio. If Preview looks wrong, the print will be wrong.

Show **Rotate** (R) and **Place on Face** (F) so a flat face sits on the bed. Bambu Studio calls the second tool **Lay on face** (also F). **Auto orient** is there too, but students choose by hand first. Leave Support Painting and Seam Painting for later lessons.

### 0:22–0:40 — Download and slice lab
1. Search one approved term
2. Write designer + license
3. Download STL or 3MF
4. Import with Add or by dragging onto the plate. If a 3MF asks whether to open it as a project or import only the geometry, choose geometry only so the class settings stay. Max size this lesson: 80 mm
5. Largest flat face on the bed
6. Pick Class_PLA_0.20 in the Process drop-down and click **Slice plate**

If estimate is over 2 hours, scale down or pick a smaller model.

### 0:40–0:45 — Collect files
File name: YYYY-MM-DD_Firstname_LibraryModel.3mf  
Use **File > Save Project** (Ctrl+S) so the 3MF keeps the model and settings. Send a print only when you are ready.
- **Orca Slicer → CORE One:** open the drop-down next to **Print plate** and choose **Export G-code file** (Ctrl+G) to save to a USB drive. Or set up the printer once in the **Physical Printer** dialog with **Host Type** PrusaLink or Prusa Connect, then use **Print plate** / **Upload and Print**. The CORE One profile defaults to PrusaLink.
- **Bambu Studio → Bambu Lab printer:** **Print plate** sends the job over the network. **Send** puts it on the printer’s storage. **Export plate sliced file** saves a .gcode.3mf for the SD card.

## Success check
Slice one downloaded model on the class printer profile and explain Preview.

## Common failures
| What you see | Fix |
|---|---|
| Empty plate | Import again; try STL |
| Tiny speck | Scale to 30–60 mm |
| Air in preview | Rotate or turn supports on |
| Huge time | Scale down |
| Generic printer | Orca Slicer: switch to Prusa CORE One HF 0.4 nozzle. Bambu Studio: switch to your Bambu Lab printer. |
| A downloaded 3MF changed the settings | Re-import as geometry only, or pick Class_PLA_0.20 again |

## Hawk Class Project
