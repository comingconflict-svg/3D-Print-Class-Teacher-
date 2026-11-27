# Lesson 5 — Critique, iteration, and Orca Slicer or Bambu Studio settings that matter

**Time:** 45 minutes main lesson  
**Goal:** Students inspect last lesson’s prints, name what failed, change one thing, and learn which Orca Slicer or Bambu Studio settings change strength and time.

## Learning targets
1. Open Lesson 5 from the student repo.
2. Critique a print using first layer, walls, warping, stringing, and function.
3. Make a v2. Change one variable only.
4. Compare 15% vs 30% sparse infill density and 2 vs 3 wall loops in Preview.
5. Keep the class printer profile: Prusa CORE One HF 0.4 nozzle in Orca Slicer, or your Bambu Lab printer in Bambu Studio. PLA or PETG only if that is what is loaded.

## Critique questions
- Did layer 1 stick?
- Are edges sharp or fuzzy?
- Did it warp or lift?
- Is it strong enough for the job?
- Did it actually work?

## Teacher prep
- [ ] Lesson 4 prints labeled on the table
- [ ] A few failed prints if you have them
- [ ] Orca Slicer or Bambu Studio open on the Prepare tab with a two-plate comparison project ready: the same model on plate 1 at 15% sparse infill and on plate 2 at 30% (see below)
- [ ] Lesson 5 student file is in the student repo

## Agenda

### 0:00–0:05 — GitHub
Open the Lesson 5 student file.

### 0:05–0:18 — Print critique
Each student gets their print or a neighbor’s print. Write three observations and one change for v2.

### 0:18–0:28 — Settings that matter
Both slicers can hold more than one plate in a project, so students can compare side by side:
1. Click **Add plate** (second button on the top toolbar).
2. Copy the model (Ctrl+C), click the new plate, and paste (Ctrl+V). Or drag the copy onto plate 2.
3. Select the copy. At the top of the Process settings, switch from **Global** to **Objects**. Change one setting for that object only.
4. Open the drop-down next to **Slice plate** and choose **Slice all**. Then compare each plate’s time and grams in Preview.

Students may also slice once, change one setting, and slice again. Either way is honest as long as only one thing changes.

- Layer height stays 0.20 mm (Quality tab)
- **Wall loops** 2 vs 3 (Strength tab)
- **Sparse infill density** 15% vs 30% (Strength tab)
- Brim on or off for tiny footprints (**Brim type** on the Others tab)
- Supports only if Preview shows air (Support tab: **Enable support**. Tick **On build plate only** to keep supports off the model.)

Board: Change one thing. Then you know what worked.

Keep the simple view unless you need a hidden setting. Orca Slicer: stay in Simple mode (Advanced and Expert show more). Bambu Studio: leave the **Advanced** toggle off.

### 0:28–0:43 — Build v2
Edit Tinkercad or re-slice with one setting change. File name ends with _v2.

### 0:43–0:45 — Queue
Accept v2 files that name the one change on the student sheet.

## Success check
Student can point to one defect and name the one change they made.

## Optional video (voluntary at home)
Next ShakeN'Make video (video 3): How To Manipulate the Camera in Tinkercad  
https://www.youtube.com/watch?v=wv7OvuN6OaE

Full series:  
https://www.youtube.com/playlist?list=PLqyE0IoSqDnFr9wsf4F1teYSJoPF6c5G-

## Hawk Class Project
