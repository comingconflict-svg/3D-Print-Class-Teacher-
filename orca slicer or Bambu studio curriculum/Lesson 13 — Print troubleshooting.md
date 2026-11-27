# Lesson 13 — Print troubleshooting

**Time:** 45 minutes main lesson  
**Goal:** Students name a print problem, pick one likely cause, and try one fix.

## Learning targets
1. Open Lesson 13 from the student repo.
2. Match a failed or weak print to a cause: first layer, orientation, supports, thin walls, scale, or filament.
3. Change only one thing.
4. Slice the repair on the class printer profile.

## Common classroom problems
- Print peeled at the corner: dirty sheet, no brim, tiny footprint
- Spaghetti: knocked over or first layer failed
- Weak clip: 1 mm wall
- Hole too tight: no clearance
- Ugly underside: supports on a face they care about

## Teacher prep
- [ ] Scrap box of failed prints
- [ ] Clean sheet demo if first-layer issues are common
- [ ] Lesson 13 student file is in the student repo

## Agenda

### 0:00–0:05 — GitHub
Open Lesson 13.

### 0:05–0:18 — Failure table
Students walk the scrap box and write cause + fix.

If someone asks about calibration, the teacher runs it. It is not a student lab today.
- **Orca Slicer** has a **Calibration** menu with Temperature, Max volumetric speed (Max flowrate), Pressure advance, Flow ratio, Retraction, Tolerance (Orca Tolerance Test), and advanced tests like Cornering, Input Shaping, and VFA. The Orca wiki suggests that order. Each test makes a new project. When you finish, start a new project to leave calibration mode. Right-click the plate and choose **Add Handy models** for quick test parts like the tolerance test.
- **Bambu Studio** has a **Calibration** tab with Flow Dynamics and Flow Rate for connected Bambu Lab printers. The manual tests (Temperature, Flow rate, Pressure advance, Retraction test, Max flowrate) appear only after you turn on Developer mode in Preferences.
- The CORE One still does load-cell first-layer calibration on its own. Bambu Lab printers run their own bed leveling and calibration from the print dialog.

Change one setting at a time, in the Filament or Process settings, and save it to the class preset only when the test proves it. Do not invent extra menus.

### 0:18–0:42 — Repair
One change only. Same rule as Lesson 5.

### 0:42–0:45 — Queue
YYYY-MM-DD_Firstname_Repair_v1.stl

## Success check
Student can say the problem, the cause, and the one fix.

## Optional video (voluntary at home)
Next ShakeN'Make video (video 11): How to Edit the Work Plane and Use the Snap Grid  
https://www.youtube.com/watch?v=6g5vA_rC5Zw

Full series:  
https://www.youtube.com/playlist?list=PLqyE0IoSqDnFr9wsf4F1teYSJoPF6c5G-

## Hawk Class Project
