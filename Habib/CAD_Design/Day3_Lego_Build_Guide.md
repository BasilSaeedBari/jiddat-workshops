# Day 3 LEGO-Style Step-by-Step Build Manual
## Articulated Parallelogram Robotic Arm, Synchronized Geared Gripper & 2D Release Package

> **Software:** SolidCraft (Base Installation — **Zero External Plugins Needed!**)  
> **Units:** Millimeters (`mm`) | **Up Axis:** `+Z`  
> **Target Audience:** EE & CE Students (Capstone Integration — Combines Master-Model Kinematics, Lightweighting, Closed 4-Bar Loops, Synchronized Gears & ISO 2D Drawings!)  
> **Completed Reference File:** [`models/Day3_Parallelogram_Arm_Gripper.sc`](models/Day3_Parallelogram_Arm_Gripper.sc)  
> **SEPM Verification Dossier:** [`Day3_SEPM_Verification_Report.md`](Day3_SEPM_Verification_Report.md)  
> **Clean Manufacturing Release Folder:** [`Release_v1.0/`](Release_v1.0/)

---

## Page 1 — What You Are Building Today (Capstone Manipulator)

| Nominal Horizontal Pose (`0°`) | Elevated & Gripping Pose (`Yaw +25°, Shoulder -36°, Grip +14°`) |
|---|---|
| ![Nominal Arm](images/day3/day3_01_assembled_nominal_iso.png) | ![Elevated Pose](images/day3/day3_02_elevated_gripping_pose.png) |

![Day 3 Exploded Assembly](images/day3/day3_04_exploded_view.png)

### Parts Inventory ("Bricks in the Box" — 9 Components · `0.49 kg` Total)
| # | Component | Qty | Mass (g) | Engineering Function |
|---:|---|---:|---:|---|
| **1** | `Base_Plate` | 1 | `151.5` | Grounded circular flange (`Ø110 × 20 mm`) with yaw boss & 4× M5 mounting holes |
| **2** | `Base_Turret` | 1 | `185.3` | Yaw turret (`±150°`) + twin clevis towers + **rear servo counterweight** |
| **3** | `Primary_Arm_Link` | 1 | `30.6` | `160 mm` truss-pocketed lower parallelogram link (`Y ∈ [-12, -4]`) |
| **4** | `Parallel_Arm_Link` | 1 | `25.0` | `160 mm` truss-pocketed upper stabilizer link (`Y ∈ [+4, +12]`) |
| **5** | `Wrist_Gripper_Palm` | 1 | `76.9` | Self-leveling wrist clevis + filleted gripper palm + twin `Ø5 × 15 mm` dowel pins |
| **6–7** | `Grip_Gear_L` & `Grip_Gear_R` | 2 | `8.4` | Meshed `1:1` `16T : 16T` involute spur gears (`m = 1.5, C = 24.0 mm`) |
| **8–9** | `Grip_Jaw_L` & `Grip_Jaw_R` | 2 | `10.0` | Safety-orange parallel gripper jaws with **ECO-301 `Ø13 mm` 360° pivot eye-bosses** |

---

## STEP 0 — Pen & Paper First: Kinematic Stick-Figure (15 Minutes)

1. Draw a simple **4-bar parallelogram rectangle** (`A` at bottom-left, `B` directly above `A` by `28 mm`, `C` `160 mm` right of `A`, `D` directly above `C`).
2. Sketch the arm lifted `-30°` upward: notice `C–D` stays **strictly vertical** so the gripper palm stays **strictly level** without needing a wrist servo!
3. Check the **transmission angle $\mu$** at the wrist across `-40°` to `+45°` shoulder travel: $\mu \in [50^\circ, 135^\circ]$ — safely inside the $40^\circ$–$140^\circ$ smooth-motion zone!

---

## STEP 1 — Parameters & Master Kinematic Skeleton (`2D SKETCH`)

**Active Component:** `Root`  
**Goal:** Build one single parametric skeleton sketch (`dof = 0`) that controls the geometry of EVERY moving link from the top down!

1. Open **`SOLID > MODIFY > Change Parameters`** and create 4 user parameters:
   - `L_arm = 160 mm` | `h_para = 28 mm` | `t_link = 8 mm` | `Z_sh = 70 mm`
2. Click **`SOLID > CREATE > Create Sketch`** on plane **`XZ`** (remember: on `XZ`, sketch `-y` is World `+Z` UP!) → Name: **`Master_Kinematic_Sketch`**.
3. Toggle **`Construction` (<kbd>X</kbd>)** ON and draw the 4-bar parallelogram linking:
   - **`A = (0, -Z_sh)`** (`Z = 70`) → **`B = (0, -(Z_sh + h_para))`** (`Z = 98`) → **`D = (L_arm, -(Z_sh + h_para))`** → **`C = (L_arm, -Z_sh)`** → back to `A`.
4. Dimension (<kbd>D</kbd>) horizontal span = `L_arm`, vertical height = `h_para`, bottom elevation = `Z_sh` → verify **`dof = 0`** → click **`FINISH SKETCH`**.
5. **CHECKPOINT 1:** Save as `Day3_MasterSketch_Done.sc`!

![Step 1 — Master Kinematic Sketch](images/day3/step_01_master_kinematic_sketch.png)

---

## STEP 2 — Model & Ground the Circular `Base_Plate`

**Active Component:** `Base_Plate`  
**Goal:** Build a heavy, grounded circular mounting base (`Ø110 mm`) with a concentric yaw journal boss and 4× M5 bolt holes.

1. Create & activate **`New Component`** → **`Base_Plate`**.
2. **Base Disc (`Base_Disc`):** `Cylinder` `Ø110 × 12.5 mm` on `XY` (`Z = 0..12.5`), chamfer top outer edge by **`2.0 mm`**.
3. **Center Yaw Journal (`Base_Center_Hub`):** `Cylinder` (`Join`) `Ø26.0 × 7.5 mm` (`Z = 12.5..20.0`) centered at `[0, 0]`.
4. **4× Bench Mounting Holes (`Base_Mount_1..4`):** `Hole` (<kbd>H</kbd>) `Ø5.5 mm` through at `(±34, ±34)` (`45°` bolt circle `Ø96 mm`).
5. Right-click **`Base_Plate:1` → `Ground`** and return to **`root`**.

![Step 2 — Grounded Circular Base Plate](images/day3/step_02_base_plate.png)

---

## STEP 3 — Build `Base_Turret` with Rear Servo Counterweight

**Active Component:** `Base_Turret`  
**Goal:** Build the rotating yaw turret carrying twin clevis towers aligned to Master pivots `A` & `B`, PLUS a **rear-mounted servo counterweight** behind `X = 0` to cut shoulder torque!

1. Create & activate **`New Component`** → **`Base_Turret`**.
2. **Turret Disk (`Turret_Disk`):** `Cylinder` `Ø86 × 12 mm` (`Z = 12.5..24.5`), cut **`Turret_Center_Bore`** (`Ø26.2 mm`, `Z = 12..20.5`) to ride cleanly on the base yaw boss.
3. **Twin Clevis Towers (`Turret_Tower_NegY` & `PosY`):** Two `Box` (`Join`) `28 × 8 × 86 mm` spanning `Z = 24.5..110.5` at `Y = -20..-12` and `Y = +12..+20` *(leaving a `24 mm` wide clevis slot in the middle for both arm links!)*.
4. **Rear Brace & Base-Mounted Servo Counterweight (`Base_Servo_Housing`):** Join a `24 × 36 × 38 mm` actuator block BEHIND the shoulder axis (`X = -46..-22`)—keeping heavy motor mass near the base instead of out at the wrist!
5. **Pivot Bores (`Ø6.0 H7`):** Cut `Turret_PivotA_Bore` (`Ø6.0 mm` at `X = 0, Z = 70`) and `Turret_PivotB_Bore` (`Ø6.0 mm` at `X = 0, Z = 98`). Color cobalt blue (<kbd>A</kbd>).

![Step 3 — Base Turret with Rear Counterweight](images/day3/step_03_base_turret_counterweight.png)

---

## STEP 4 — Derive `Primary_Arm_Link` Top-Down from Master Sketch (`2D SKETCH`)

**Active Component:** `Primary_Arm_Link`  
**Goal:** Sketch the `160 mm` primary arm link directly onto the Master Sketch pivots `A → C` using a **Center-to-Center Slot** so changing `L_arm` automatically resizes the link!

1. Create & activate **`New Component`** → **`Primary_Arm_Link`**.
2. Create sketch **`Primary_Arm_Sketch`** on `XZ` offset to **`Y = -12 mm`** (flush against the inner face of the `-Y` turret tower!).
3. Use **`SKETCH > CREATE > Center to Center Slot`** from pivot `A (0, -70)` to pivot `C (L_arm, -70)` with **Width = `22 mm`** (`R11` rounded ends!) → **`FINISH SKETCH`**.
4. Press <kbd>E</kbd> (**Extrude**) **`t_link` (`8.0 mm`)** in `+Y` (`Y = -12..-4 mm`) → silver aluminum appearance!

| Live `Primary_Arm_Sketch` on Master Skeleton | Extruded Solid `Primary_Arm_Link` (`Y = -12..-4`) |
|---|---|
| ![Step 4a — Primary Arm Sketch](images/day3/step_04a_primary_arm_sketch.png) | ![Step 4 — Primary Arm Solid](images/day3/step_04_primary_arm_solid.png) |

---

## STEP 5 — Lightweight `Primary_Arm_Link` with 4 Truss Pockets (`~38%` Mass Saved!)

**Active Component:** `Primary_Arm_Link`  
**Goal:** Cut four rounded neutral-axis slots along the beam centerline—removing low-stress core material while keeping thick top & bottom bending flanges intact!

1. On `XZ` (`Y = -12 mm`), sketch 4 evenly spaced **Center-to-Center Slots** (`Prim_Pocket_Sk_1..4`, width `10 mm`, center span `18 mm`) centered at `X = 30.5, 63.5, 96.5, 129.5`, `Z = 70 mm`.
2. Press <kbd>E</kbd> (**Extrude Cut**, `Through All`, targeting `Primary_Arm_Body`) to carve all 4 truss pockets.
3. Cut **`Prim_Bore_A`** (`Ø6.0 mm` at `X = 0, Z = 70`) and **`Prim_Bore_C`** (`Ø6.0 mm` at `X = 160, Z = 70`).

| 4× Neutral-Axis Truss Pocket Sketches | Lightweighted `Primary_Arm_Link` + `Ø6 H7` Bores |
|---|---|
| ![Step 5a — Truss Pocket Sketches](images/day3/step_05a_truss_pocket_sketches.png) | ![Step 5 — Lightweighted Primary Link](images/day3/step_05_primary_arm_lightweighted.png) |

---

## STEP 6 — Derive `Parallel_Arm_Link` with Zero-Collision Lateral Layering

**Active Component:** `Parallel_Arm_Link`  
**Goal:** Build the upper `160 mm` stabilizer link on **`Y = +4..+12 mm`**—laterally separated by `8.0 mm` from `Primary_Arm_Link` so the two links can NEVER collide across full shoulder travel!

1. Create & activate **`New Component`** → **`Parallel_Arm_Link`**.
2. Sketch **`Parallel_Arm_Sketch`** on `XZ` offset to **`Y = +4 mm`**: **Center-to-Center Slot** from `B (0, -98)` to `D (L_arm, -98)`, width **`18 mm`**.
3. Extrude **`t_link` (`8.0 mm`)** in `+Y` (`Y = +4..+12 mm`), cut 4 matching neutral-axis truss pockets (`Para_Pocket_1..4`), and drill `Ø6.0 mm` bores at `B (0, 98)` and `D (160, 98)`.

| Live `Parallel_Arm_Sketch` (`B → D`) | Complete Twin Truss-Pocketed Parallelogram Links |
|---|---|
| ![Step 6a — Parallel Arm Sketch](images/day3/step_06a_parallel_arm_sketch.png) | ![Step 6 — Twin Parallelogram Links](images/day3/step_06_twin_parallelogram_links.png) |

---

## STEP 7 — Build `Wrist_Gripper_Palm` with Twin `Ø5 × 15 mm` Dowel Pins

**Active Component:** `Wrist_Gripper_Palm`  
**Goal:** Bridge distal pivots `C (160, 70)` and `D (160, 98)` with a three-cheek wrist clevis, extend a horizontal gripper palm platform (`Z = 78..86 mm`), and add two full-height `Ø5 × 15 mm` pivot pins!

1. Create & activate **`New Component`** → **`Wrist_Gripper_Palm`**.
2. Model the 3-cheek clevis block (`X = 150..180, Z = 60..108`) with matching pockets for `Y = -12..-4` and `Y = +4..+12`, and drill `Ø6.0 mm` bores at `C (160, 70)` and `D (160, 98)`.
3. Join **`Gripper_Palm_Plate`** (`X = 180..218, Y = -28..+28, Z = 78..86`) and fillet (<kbd>F</kbd>) both front corners (`R6 mm`).
4. Join twin **`Ø5.0 × 15.0 mm`** vertical pivot dowel pins (`Grip_Pin_L` at `[198, -12, 86]` & `Grip_Pin_R` at `[198, +12, 86]` — extending cleanly up to **`Z = 101.0 mm`** per **ECO-301**!).

![Step 7 — Wrist Gripper Palm and Twin Pins](images/day3/step_07_wrist_gripper_palm.png)

---

## STEP 8 — Generate 1:1 Synchronized `16T : 16T` Gripper Gears (`C = 24.0 mm`)

**Active Component:** `Grip_Gear_L` → then `Grip_Gear_R`  
**Goal:** Place two identical `16`-tooth involute spur gears (`m = 1.5 mm, d = 24.0 mm`) directly on the twin palm pins (`Y = ±12`) so driving one gear automatically mirrors the other!

1. Create & activate **`Grip_Gear_L`** → **`SOLID > INSERT > Insert Gear`**:
   - `m = 1.5 mm`, `z = 16`, `α = 20°`, `face_width = 8.0 mm`, `backlash = 0.15 mm`, `bore = 5.2 mm` on `XY` at **`[198, -12, 86.5]`**.
2. Create & activate **`Grip_Gear_R`** → **`Insert Gear`** with the exact same specs at **`[198, +12, 86.5]`** (center distance = **`24.000 mm`** exact!) and **Tooth Phase = `+11.25 deg`** (`360° / 16 / 2`).

| Live `16T` Involute Gear Sketch (`+11.25°` Phased) | Meshed 1:1 `16T : 16T` Synchronized Gripper Gears |
|---|---|
| ![Step 8a — Gripper Gear Sketch](images/day3/step_08a_gripper_gear_sketch.png) | ![Step 8 — Meshed Gripper Gears](images/day3/step_08_meshed_gripper_gears.png) |

---

## STEP 9 — Model Gripper Jaws with ECO-301 Full 360° Pivot Bosses

**Active Component:** `Grip_Jaw_L` → then `Grip_Jaw_R`  
**Goal:** Model both safety-orange parallel gripper jaws AND wrap full **`Ø13.0 mm` 360° cylindrical eye-bosses** cleanly around both `Ø5.0 × 15 mm` pivot pins (**ECO-301** — never leave an open half-moon notch at a pivot root!).

1. Create & activate **`Grip_Jaw_L`**, sketch **`Jaw_L_Sketch`** on `XY` (`Z = 94.6 mm`, `0.1 mm` axial clearance above the gear face!) and extrude **`6.0 mm`** (`Z = 94.6..100.6 mm`).
2. **ECO-301 360° Pivot Boss (`Jaw_L_Pivot_Boss`):** `Cylinder` (`Join`) **`Ø13.0 × 6.0 mm`** centered at **`[198.0, -12.0, 94.6]`**, then cut concentric **`Jaw_L_Pivot_Bore_ECO301`** (`Ø5.2 mm` through) — giving a full `3.9 mm` 360° structural ring hugging the flush dowel pin!
3. Repeat symmetrically for **`Grip_Jaw_R`** at **`[198.0, +12.0, 94.6]`**. Color both safety orange (<kbd>A</kbd> → `#ea580c`).

| Live Gripper Jaw 2D Sketches | ECO-301 Finished 360° Eye-Bosses & Flush Pins (`0` Clashes!) |
|---|---|
| ![Step 9a — Gripper Jaw Sketch](images/day3/step_09a_jaw_sketch.png) | ![Step 9 — ECO-301 Close-Up](images/day3/day3_03_gripper_closeup_top.png) |

---

## STEP 10 — Wire Closed 4-Bar Parallelogram Loop & 1:1 Gripper Motion!

**Active Component:** `root`  
**Goal:** Assemble 7 revolute joints + 2 rigid groups + 1 gear link into a zero-conflict closed kinematic loop and watch the wrist stay strictly horizontal while lifting!

1. **Rigid Groups (`ASSEMBLE > Rigid Group`):** Lock `Grip_Gear_L:1` + `Grip_Jaw_L:1`, and lock `Grip_Gear_R:1` + `Grip_Jaw_R:1`.
2. **7 Revolute Joints (`ASSEMBLE > As-Built Joint > Revolute`):**
   - `Yaw_Rev` (`Base_Plate ↔ Base_Turret`, axis `+Z` at `[0, 0, 12.5]`, limits `±150°`)
   - `Shoulder_Rev` (`Base_Turret ↔ Primary_Arm_Link`, axis `+Y` at `[0, -8, 70]`, limits `-40°..+45°`)
   - `Stabilizer_Base_Rev` (`Base_Turret ↔ Parallel_Arm_Link`, axis `+Y` at `[0, +8, 98]`)
   - `Wrist_Primary_Rev` (`Primary_Arm_Link ↔ Wrist_Gripper_Palm`, axis `+Y` at `[160, -8, 70]`)
   - `Wrist_Parallel_Rev` (`Parallel_Arm_Link ↔ Wrist_Gripper_Palm`, axis `+Y` at `[160, +8, 98]`) *(closes the 4-bar loop!)*
   - `Grip_Gear_L_Rev` (`Wrist_Gripper_Palm ↔ Grip_Gear_L`, axis `+Z` at `[198, -12, 86.5]`) & `Grip_Gear_R_Rev` (`[198, +12, 86.5]`).
3. **1:1 Gear Link (`ASSEMBLE > Motion Link`):** Link `Grip_Gear_L_Rev` (`r = 12`) ↔ `Grip_Gear_R_Rev` (`r = 12`), **Reverse = ON** (`ratio = -1.0`).
4. **Live Motion Proof:** Drive `Shoulder_Rev` to **`-30°`** → verify wrist lifts **`80.000 mm`** exact at **`0.000°`** tilt, then drive `Yaw_Rev = +25°`, `Shoulder_Rev = -36°`, `Grip_Gear_L_Rev = +14°` → `0` conflicts, `0` interferences!

| Live Pose 1 (`Shoulder = -15°`, `+40 mm` Level Lift) | Live Pose 2 (`Yaw +15°, Shoulder -30°, +80.0 mm` Lift!) |
|---|---|
| ![Step 10a — Lift -15 deg](images/day3/step_11a_motion_lift_15deg.png) | ![Step 10b — Lift -30 deg](images/day3/step_11b_motion_lift_30deg.png) |

---

## STEP 11 — Generate ISO A3 2D Engineering Drawing & Clean `Release_v1.0/` Package

**Active Component:** `root`  
**Goal:** Finish like a real mechanical engineer: generate a vector 2D engineering drawing, verify sections, and ship a clean `Release_v1.0/` manufacturing folder!

1. **Hatched Section Audits (`INSPECT > Section Analysis`):** Inspect `XZ (Y = -8 mm)` (base yaw hub + counterweight + truss links) and `YZ (X = 198 mm)` (ECO-301 pins + gears + 360° eye-bosses).
2. **Create 2D Engineering Drawing (`DRAWING LAYOUT > Create Drawing`):**
   - **Template:** `iso-a3-assembly` | **Projection:** **Third Angle** | **Standard Views:** Checked (Front, Top, Right + Isometric at `Scale 1:3`, auto-calculated `Mass 0.49 kg`, ISO Title Block & General Tolerances).
3. **Export Clean `Release_v1.0/` Folder:**
   - **`Release_v1.0/Day3_Parallelogram_Arm_Gripper.step`** (`File > Export > STEP`)
   - **`Release_v1.0/Day3_Parallelogram_Arm_Drawing.pdf`** (`DRAWING REVIEW > Export Sheet > PDF`, `outside_sheet = 0`)
   - **`Release_v1.0/Day3_Parallelogram_Arm_BOM.csv`** (`ASSEMBLE > Bill of Materials > Export CSV`)

![Step 11 — SolidCraft Vector ISO A3 Engineering Drawing](images/day3/day3_05_2d_engineering_drawing.png)

> **CONGRATULATIONS — ALL 3 DAYS OF THE HABIB UNIVERSITY CAD WORKSHOP COMPLETE!**
