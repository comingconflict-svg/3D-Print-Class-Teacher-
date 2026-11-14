# Lesson 2 — PrusaSlicer, Printables, and MakerWorld

**Time:** 45 minutes main lesson  
**Goal:** Students can download a legal model, open it in PrusaSlicer on the Prusa CORE One profile, slice it, and read Preview well enough to say whether it needs supports.

## Learning targets
1. Get this lesson’s files from the student GitHub repo.
2. Use Printables or MakerWorld.
3. Check the license before downloading.
4. Import STL or 3MF into PrusaSlicer.
5. Confirm printer = Prusa CORE One, nozzle = HF0.4 mm, filament = PLA.
6. Use Class_PLA_0.20: 0.20 mm layer, 2 perimeters, 15% infill, brim on small parts.
7. Slice, open Preview, and explain time, grams, and supports.

## Materials
- Laptops with PrusaSlicer 2.9
- CORE One profile already added
- Last lesson’s demo print
- Allowed search words on the board
- Student repo URL
- Place to collect 3MF files

## Teacher prep
- [ ] On every machine: Configuration > Configuration Wizard > Prusa FFF. Add Prusa CORE One with the HF0.4 mm nozzle (the stock high-flow 0.4 mm nozzle).
- [ ] Class PLA filament preset saved, or Generic PLA selected
- [ ] Print Settings user preset named Class_PLA_0.20 saved. Start from the stock 0.20 mm STRUCTURAL (0.4 mm nozzle) preset, then set 2 perimeters, 15% infill, and brim for small parts.
- [ ] Printables and MakerWorld bookmarked. The Printables tab inside PrusaSlicer is fine too.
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

### 0:12–0:22 — PrusaSlicer tour
Stay in Simple mode (the mode menu is at the top right: Simple, Advanced, Expert).

On the Plater, find: the Printer, Filament, and Print settings drop-downs in the right panel; Supports, Infill, and Brim; the Add / import button; Slice now; Preview; the layer slider; time and grams.

Also point at the top tabs: Plater, Print Settings, Filament Settings, Printer Settings, and Printables.

Say: STL is the shape. PrusaSlicer cuts it into layers. The CORE One reads those layers as G-code or bgcode. If Preview looks wrong, the print will be wrong.

Show Place on Face and Rotate so a flat face sits on the bed. Leave paint-on supports and seam painting for later lessons.

### 0:22–0:40 — Download and slice lab
1. Search one approved term
2. Write designer + license
3. Download STL or 3MF
4. Import. Max size this lesson: 80 mm
5. Largest flat face on the bed
6. Apply Class_PLA_0.20 and click Slice now

If estimate is over 2 hours, scale down or pick a smaller model.

### 0:40–0:45 — Collect files
File name: YYYY-MM-DD_Firstname_LibraryModel.3mf  
Use File > Save project so the 3MF keeps the model and settings. Export G-code (or bgcode, if that printer profile has binary G-code turned on) only when you are ready to send a print by USB, PrusaLink, or Prusa Connect.

## Success check
Slice one downloaded model on the CORE One profile and explain Preview.

## Common failures
| What you see | Fix |
|---|---|
| Empty plate | Import again; try STL |
| Tiny speck | Scale to 30–60 mm |
| Air in preview | Rotate or turn supports on |
| Huge time | Scale down |
| Generic printer | Switch to Prusa CORE One, HF0.4 mm nozzle |

## Hawk Class Project
