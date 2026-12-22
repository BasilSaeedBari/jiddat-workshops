# Day 2 LEGO-Style Step-by-Step Build Manual
## Frame-Mounted Geared Drive / Actuator Module (`WELDMENTS` + `techsquid-extrusions` Plugin)

> **Software:** SolidCraft + Built-In `WELDMENTS` / `Insert Gear` / `Insert Fastener` + **`techsquid-extrusions` v0.1.0 Plugin**  
> **Units:** Millimeters (`mm`) | **Up Axis:** `+Z`  
> **Target Audience:** EE & CE Students (Builds Directly on Day 1 — Every Single Click, Sketch, Value & Check Included!)  
> **Goal:** Follow every step and image in this booklet from start to finish to build a **production-grade, kinematically simulated, 0-unintended-clash `2.5 : 1` Geared NEMA-17 Actuator** mounted on a hybrid mitered steel weldment + MISUMI 2020 T-slot aluminum frame—complete with bearing race isolation, compression-loaded backside brass inserts, a split-collar clamping hub, and ECO-001 verified hex-key access!  
> **Completed Reference File:** [`models/Day2_Geared_Actuator_Module.sc`](models/Day2_Geared_Actuator_Module.sc)  
> **SEPM Verification Dossier:** [`Day2_SEPM_Verification_Report.md`](Day2_SEPM_Verification_Report.md)

---

## Page 1 — What Is Inside the Box (Your Finished Day 2 Build)

Before clicking a single button, look at the finished **Frame-Mounted Geared Actuator** and every single one of its **35 solid bodies** (`13` BOM items):

| Finished Assembled Actuator | Open Split-Gearbox Drivetrain |
|---|---|
| ![Day 2 Finished Actuator](images/day2/day2_01_assembled_iso.png) | ![Day 2 Open Drivetrain](images/day2/day2_02_open_gearbox_drivetrain.png) |

![Day 2 Exploded View](images/day2/day2_05_exploded_view.png)

### Parts Inventory ("Bricks in the Box" — 13 BOM Rows · 35 Closed Solids)
| BOM # | Component / Part | Source / Tool | Qty | What It Does |
|---:|---|---|---:|---|
| **1** | `Support_Frame` (`20×20×2 mm` SHS) | `WELDMENTS > Frame Member` | 4 tubes | Rigid mitered steel perimeter base (`160 × 130 mm`) |
| **2** | `T-slot 2020 x 160` | `techsquid-extrusions` Plugin | 2 rails | MISUMI 5-series aluminum extrusion mounting rails (`Y = ±36`) |
| **3** | `T-nut M5 post-assembly` | `techsquid-extrusions` Plugin | 4 nuts | MISUMI `HNTP5-5` drop-in M5 slot nuts inside top T-slots |
| **4** | `NEMA17_Motor` (`42.3×42.3×42`) | COTS STEP / Envelope | 1 | Input drive stepper (`Ø22 mm` pilot boss, `Ø5 mm` shaft) |
| **5** | `Pinion_16T` (`m=1.5, z=16`) | `SOLID > INSERT > Insert Gear` | 1 | Input involute pinion (`d = 24.0 mm`, `b = 10 mm`) |
| **6** | `Output_Gear_40T` (`m=1.5, z=40`) | `SOLID > INSERT > Insert Gear` | 1 | Driven involute gear (`d = 60.0 mm`, phased `+4.5°`, `2.5:1`) |
| **7** | `Bearing_608_Front` & `Rear` | `SOLID > INSERT > Insert Fastener` | 2 | ISO 15 `608ZZ` ball bearings (`Ø8 × Ø22 × 7 mm`) |
| **8** | `Output_Shaft_Assembly` | Custom (`Ø8` Shaft + 2× Brass Spacers + Blue Split Hub) | 4 bodies | Output shaft, inner-race brass spacers (`Ø12`) & split clamping hub |
| **9** | `Gearbox_Lower` (Deep Teal) | Custom Part 1 | 1 | Split lower housing: locating shear shoulders, `Ø18` outer-race shoulders, backside insert bores & `Ø6` hex-key channels |
| **10** | `Backside_Inserts` (Golden Brass) | COTS Heat-Set Inserts | 4 bodies | Installed from **underside** (`Z = 68`) so top bolts load them in compression |
| **11** | `Gearbox_Upper` (Cool Gray) | Custom Part 2 | 1 | Split upper cap completing the `Ø22.05` bearing bores |
| **12** | `ISO 4762 M3×16 SHCS` | `SOLID > INSERT > Insert Fastener` | 5 | 4× split-case flange clamps + 1× split-collar hub clamp |
| **13** | `ISO 4762 M5×10 SHCS` | `SOLID > INSERT > Insert Fastener` | 4 | Clamps `Gearbox_Lower` down into the 4× `HNTP5-5` M5 T-nuts |

---

## STEP 0 — Pen & Paper First (Laptops Closed! — 15 Minutes)

**Before opening SolidCraft:** Grab grid paper and draw **two quick diagrams**:
1. **Drivetrain End View (`YZ` plane):** Draw two tangent pitch circles at elevation `Z = 78 mm`: Pinion (`Ø24 mm` at `Y = -21`) and Output Gear (`Ø60 mm` at `Y = +21`). Check the center distance: $C = (24 + 60)/2 = \mathbf{42.0\text{ mm}}$!
2. **Load-Path Arrows:** Draw arrows showing how gear radial forces flow: *Gear Teeth → `Ø8` Shaft → `608ZZ` Inner Race → Balls → Outer Race → `Gearbox_Lower` → Integral `3 mm` Shear Shoulders → `2020` T-Slot Rails → Mitered Steel Weldment Frame*.

> **Golden Rule #3 & #4 Reminder:** *Screws Clamp; Geometry Locates* (use pilot bores & shear shoulders!) and *Isolate Bearing Races* (housing contacts outer race only; shaft spacers contact inner race only!).

---

## STEP 1 — Enable `techsquid-extrusions` Plugin & Enter Global Parameters

**Active Component:** `Root`  
**Goal:** Verify the Extrusions plugin is active and enter the 6 drivetrain parameters once.

### Part 1A — Verify the Extrusions Plugin
1. Open SolidCraft → top menu **`Tools > Plugins Manager`** (or **`Plugins`**).
2. Confirm **`Extrusions` (`techsquid-extrusions v0.1.0`)** is **Installed & Enabled** (green toggle).
   - *Offline Backup:* If a lab machine blocks plugins, you can insert `2020_Rail_160mm.step` and `MISUMI_HNTP5-5.step` from `02_Day2_StarterPack/Offline_Fallback/`.

### Part 1B — Create the 6 Master Drivetrain Parameters
1. Start a fresh document (`File > New Design`), confirm units = **`mm`**, and click **`SOLID > MODIFY > Change Parameters`**.
2. Click **`+ User Parameter`** and add these exact **6 parameters**:

| Parameter | Expression | Engineering Meaning |
|---|---|---|
| `m_gear` | `1.5 mm` | Metric involute spur gear module |
| `z1` | `16` | Input pinion tooth count (`d1 = 24 mm`) |
| `z2` | `40` | Output gear tooth count (`d2 = 60 mm`) |
| `C_dist` | `42 mm` | Exact gear center distance (`1.5 × (16 + 40) / 2`) |
| `Z_shaft` | `78 mm` | Split-case parting plane & common shaft axis Z-height |
| `b_gear` | `10 mm` | Uniform spur gear face width |

3. Click **OK** and save as `Day2_Geared_Actuator_Module.sc` (`Ctrl + S`).

---

## STEP 2 — Sketch the Steel Weldment Skeleton (`2D SKETCH`)

**Active Component:** `Support_Frame`  
**Goal:** Draw a single wireframe centerline rectangle that will automatically drive all four mitered steel tubes.

1. Click **`SOLID > ASSEMBLE > New Component`** → **Name:** `Support_Frame` | Check **Activate** → **OK**.
2. Click **`SOLID > CREATE > Create Sketch`**:
   - **Plane:** `XY` | **Offset:** `10 mm` *(centerline elevation of `20 mm` tall tubes so their bottom sits cleanly at `Z = 0`!)* | **Name:** `Frame_Skeleton_Sketch`.
3. Draw a **2-Point Rectangle** (`R`) from `[-60, -55]` to `[+80, +55]` (`140 × 110 mm` centerline loop → becomes `160 × 130 mm` outer perimeter once `20 mm` tubes are swept along it!).
4. Press **`D`** to dimension width = `140 mm`, depth = `110 mm`, left edge `X = -60 mm`, centered symmetrically on `Y = 0`.
5. Click **`FINISH SKETCH`**.

### Check Your Result
You should see the crisp wireframe centerline loop floating cleanly at `Z = 10 mm`:

![Step 2 — Steel Frame Skeleton Sketch](images/day2/step_02_frame_skeleton_sketch.png)

---

## STEP 3 — Generate Mitered Steel Base Frame (`WELDMENTS`)

**Active Component:** `Support_Frame`  
**Goal:** Turn the 4 sketch lines into 4 mitered `20 × 20 × 2.0 mm` hollow square steel tubes in one click.

1. Switch to the **`WELDMENTS`** ribbon tab → **`CREATE > Frame Member`**.
2. Configure the Frame Member dialog:
   - **Sketch:** `Frame_Skeleton_Sketch` *(auto-selects all 4 lines)*
   - **Profile Kind:** `Rectangular Tube (SHS/RHS)`
   - **Width:** `20 mm` | **Height:** `20 mm` | **Wall:** `2.0 mm` | **Outer Radius:** `2.0 mm`
   - **Anchor:** `Center` | **Corner Treatment:** **`Mitre`** (`45°` automatic mitered corners!)
   - **Body Name:** `Steel_Frame_Tube` | **Feature Name:** `Steel_Base_Weldment`
3. Click **OK** → SolidCraft automatically generates 4 watertight mitered tubes (`Z = 0..20 mm`)!
4. Right-click **`Support_Frame:1`** in the Browser Tree → **`Ground`** so the base frame stays locked in space, then activate **`root`**.

### Check Your Result
Four dark charcoal `20 × 20 × 2.0 mm` hollow tubes meet at crisp `45°` mitered corners with zero overlaps:

![Step 3 — Mitered Steel Base Weldment](images/day2/step_03_steel_base_weldment.png)

---

## STEP 4 — Place Twin MISUMI `2020 × 160 mm` T-Slot Rails (`EXTRUSIONS PLUGIN`)

**Active Component:** `root`  
**Goal:** Use sketch points + the installed `techsquid-extrusions` plugin to drop two exact MISUMI 5-series `2020` aluminum rails atop the steel base.

1. Click **`SOLID > CREATE > Create Sketch`**:
   - **Plane:** `YZ` | **Offset:** `-70 mm` *(left outer edge of the steel frame)* | **Name:** `TSlot_Rail_Centers`.
2. Place **2 Sketch Points** (`SKETCH > CREATE > Point`) at:
   - Point 1: `[-36, 30]` *(World `Y = -36, Z = 30` — sits cleanly on top of `Z = 20` steel frame!)*
   - Point 2: `[+36, 30]` *(World `Y = +36, Z = 30`)*
3. Click **`FINISH SKETCH`**.
4. Select both sketch points in `TSlot_Rail_Centers` and run **`Plugins > Extrusions > Make Extrusion`** (`techsquid-extrusions.make-extrusion`):
   - **Slot Type:** `T-slot` (MISUMI 5-series) | **Size:** `2020` | **Length:** `160 mm` | **End Taps:** `None`
5. Click **OK** — the plugin automatically creates a reusable **`T-slot 2020 x 160`** component placed twice (`:1` and `:2`) so your Cut-List BOM automatically reports **`Qty = 2`**!

### Check Your Result
First the plugin draws the exact MISUMI `2020` cross-section sketch, then extrudes both `160 mm` aluminum rails cleanly across the steel frame:

| Plugin `2020` T-Slot Cross-Section Sketch | Both `2020 × 160 mm` Aluminum Rails Placed |
|---|---|
| ![Step 4a — 2020 T-Slot Section Sketch](images/day2/step_04a_tslot_section_sketch.png) | ![Step 4 — Twin 2020 T-Slot Rails](images/day2/step_04_tslot_2020_rails.png) |

---

## STEP 5 — Insert 4× Drop-In M5 T-Nuts (`EXTRUSIONS PLUGIN`)

**Active Component:** `root`  
**Goal:** Place 4× MISUMI `HNTP5-5` post-assembly M5 T-nuts directly inside the top `6 mm` channels of both `2020` rails.

1. Create a sketch named **`TNut_Positions`** on `XY` at **Offset = `40 mm`** *(exact top face of both 2020 rails)*.
2. Place **4 Sketch Points** at:
   - `[12, -36]`, `[38, -36]`, `[12, +36]`, `[38, +36]`
3. Click **`FINISH SKETCH`**.
4. Select all 4 points and run **`Plugins > Extrusions > Make T-Nut`** (`techsquid-extrusions.make-t-nut`):
   - **Type:** `Post-assembly (HNTP5-5)` | **Thread:** `M5`
5. Click **OK** → 4 spring-ball `HNTP5-5` T-nuts drop directly into the top T-slots (`Qty = 4` grouped automatically in BOM!).

> **CHECKPOINT 1 — Save `Day2_Frame_Done.sc`!** Your hybrid steel + aluminum structural frame is 100% complete!

### Check Your Result
Look inside the top channel of both silver rails to verify all 4 M5 T-nuts sit centered in the slots:

![Step 5 — Four M5 T-Nuts Seated in 2020 Rails](images/day2/step_05_tnuts_m5_seated.png)

---

## STEP 6 — Stage & Ground the NEMA-17 Stepper Motor (`COTS-FIRST`)

**Active Component:** `NEMA17_Motor`  
**Goal:** Place the off-the-shelf NEMA-17 stepper motor first (`Rule #1: Never Model COTS Hardware`) so our gears and split gearbox wrap around its exact pilot boss and `Ø5 mm` shaft.

1. Create & activate **`New Component`** named **`NEMA17_Motor`**.
2. **Option A (Starter Pack):** **`SOLID > INSERT > Insert STEP`** → `NEMA17_42mm.step`, align shaft centerline to `Y = -21, Z = 78`, mounting face at `X = 0` (body extends `-X` from `0` to `-42`).
3. **Option B (Exact Envelope in SolidCraft):**
   - **Motor Body (`Motor_Case`):** **`SOLID > CREATE > Box`** `Length: 42`, `Width: 42.3`, `Height: 42.3`, `Corner: [-42, -42.15, 56.85]`, `Body Name: NEMA17_Body`. Chamfer (`4` horizontal X-edges) by `3.5 mm`.
   - **Locating Pilot Boss (`Motor_Pilot`):** **`Cylinder`** (`Join` to `NEMA17_Body`) `Base: [0, -21, 78]`, `Axis: [1, 0, 0]`, `Diameter: 22.0 mm`, `Height: 2.0 mm`.
   - **Output Shaft (`Motor_Shaft`):** **`Cylinder`** (`New Body`: `Motor_Shaft`) `Base: [0, -21, 78]`, `Axis: [1, 0, 0]`, `Diameter: 5.0 mm`, `Height: 32.0 mm`.
4. Right-click **`NEMA17_Motor:1`** → **`Ground`**, then return to **`root`**.

### Check Your Result
The matte-black NEMA-17 motor hovers at `Y = -21, Z = 78` with its `Ø22 mm` pilot boss and `Ø5 mm` silver shaft pointing cleanly `+X`:

![Step 6 — NEMA-17 Stepper Motor Staged](images/day2/step_06_nema17_motor_staged.png)

---

## STEP 7 — Generate the `16T` Input Pinion (`GEAR GENERATOR`)

**Active Component:** `Pinion_16T`  
**Goal:** Generate an exact `20°` involute `16`-tooth spur pinion directly on the NEMA-17 shaft—zero manual tooth sketching!

1. Create & activate **`New Component`** named **`Pinion_16T`**.
2. Click **`SOLID > INSERT > Insert Gear`** (`gear.insert`):
   - **Module (`m`):** `m_gear` (`1.5 mm`)
   - **Teeth (`z`):** `16` *(Pitch diameter $d_1 = 24.0\text{ mm}$)*
   - **Pressure Angle:** `20 deg` | **Face Width:** `b_gear` (`10.0 mm`)
   - **Backlash:** `0.15 mm` | **Bore Diameter:** `5.05 mm` *(slip fit onto `Ø5 mm` motor shaft)*
   - **Plane / Origin:** `YZ` plane at **`X = 20 mm, Y = -21 mm, Z = 78 mm`** (extrudes `+X` across `X = 20..30 mm`).
3. Click **OK** → SolidCraft builds the exact involute tooth profile sketch (`Sketch1`) and extrudes the 3D `16T` pinion!

### Check Your Result
Watch the exact 16-tooth involute sketch generate around the motor shaft and extrude cleanly into the `10 mm` wide steel pinion:

| Live `16T` Involute Tooth Sketch | Completed `16T` Input Pinion on Motor Shaft |
|---|---|
| ![Step 7a — 16T Pinion Sketch](images/day2/step_07a_pinion_16t_sketch.png) | ![Step 7 — 16T Pinion 3D](images/day2/step_07_pinion_16t_3d.png) |

---

## STEP 8 — Generate & Phase the `40T` Output Gear (`C = 42.000 mm`)

**Active Component:** `Output_Gear_40T`  
**Goal:** Generate the mating `40`-tooth spur gear at exact center distance $C = 42.000\text{ mm}$ and phase its teeth by **`+4.5°`** so the teeth mesh cleanly with zero overlap!

1. Activate **`root`**, then create & activate **`New Component`** named **`Output_Gear_40T`**.
2. Click **`SOLID > INSERT > Insert Gear`**:
   - **Module (`m`):** `m_gear` (`1.5 mm`)
   - **Teeth (`z`):** `40` *(Pitch diameter $d_2 = 60.0\text{ mm}$)*
   - **Pressure Angle:** `20 deg` | **Face Width:** `b_gear` (`10.0 mm`)
   - **Backlash:** `0.15 mm` | **Bore Diameter:** `8.05 mm` *(fits `Ø8 mm` output shaft)*
   - **Origin:** **`X = 20 mm, Y = +21 mm, Z = 78 mm`** *(exact distance from `Y = -21` is `42.000 mm`!)*
   - **Tooth Phase Rotation:** **`+4.5 deg`** *(half of one 40T pitch $360^\circ / 40 / 2 = 4.5^\circ$ so a tooth space faces the pinion tooth!)*
3. Click **OK**.

### Check Your Result
The `40T` involute sketch aligns tooth-to-valley with the `16T` pinion, producing a clean **`2.5 : 1`** reduction stage:

| Live `40T` Involute Sketch (`C = 42 mm`) | Meshed `16T : 40T` (`2.5 : 1`) Spur Gears |
|---|---|
| ![Step 8a — 40T Gear Sketch](images/day2/step_08a_gear_40t_sketch.png) | ![Step 8 — Meshed 16T and 40T Gears](images/day2/step_08_meshed_spur_gears.png) |

---

## STEP 9 — Insert Dual ISO 15 `608ZZ` Ball Bearings (`STANDARD PARTS`)

**Active Component:** `root`  
**Goal:** Straddle-mount the `40T` output gear between two real `608` (`Ø8 × Ø22 × 7 mm`) deep-groove ball bearings so shaft bending loads never deflect the gear mesh!

1. Click **`SOLID > INSERT > Insert Fastener`** (`parts.insert`) → select **Category: `Bearings` → `ISO 15 Deep Groove Ball Bearing` → Size: `608` (`8 × 22 × 7 mm`)**.
2. Place **Front Bearing (`Bearing_608_Front`)**:
   - **Axis:** `+X` along `(Y = +21, Z = 78)` | **Span:** **`X = 4.0 to 11.0 mm`**.
3. Place **Rear Bearing (`Bearing_608_Rear`)**:
   - **Axis:** `+X` along `(Y = +21, Z = 78)` | **Span:** **`X = 39.0 to 46.0 mm`**.

### Check Your Result
Both `608ZZ` ball bearings flank the `40T` gear symmetrically (`9 mm` gap on each side for our brass inner-race spacers!):

![Step 9 — Dual 608ZZ Ball Bearings Flanking 40T Gear](images/day2/step_09_608zz_bearings.png)

---

## STEP 10 — Build `Ø8 mm` Output Shaft & Inner-Race Brass Spacers (`RACE ISOLATION`)

**Active Component:** `Output_Shaft_Assembly`  
**Goal:** Add the `Ø8 mm` steel output shaft and **two golden brass inner-race spacers (`OD 12 mm`)** that clamp the `40T` gear axially while contacting **ONLY the rotating inner race** of both 608ZZ bearings (`Rule #4`).

1. Create & activate **`New Component`** named **`Output_Shaft_Assembly`**.
2. **Output Shaft (`Output_Shaft`):** **`SOLID > CREATE > Cylinder`** → `Base: [4, 21, 78]`, `Axis: [1, 0, 0]`, `Diameter: 7.98 mm` (`g6` slip fit), `Height: 66.0 mm` *(extends out to `X = 70 mm` for the output hub!)*.
3. **Front Inner-Race Spacer (`Inner_Spacer_F`):**
   - **`Cylinder`** (`New Body`) `Base: [11.02, 21, 78]`, `Axis: [1, 0, 0]`, `Diameter: 12.0 mm`, `Height: 8.96 mm` *(spans cleanly between Front Bearing `X = 11` and Gear `X = 20`)*.
   - **`Cylinder`** (`Cut` from `Inner_Spacer_F`) `Diameter: 8.05 mm` through bore. Color golden brass (`#d97706`).
4. **Rear Inner-Race Spacer (`Inner_Spacer_R`):**
   - Identical `OD 12.0 mm / ID 8.05 mm` brass sleeve spanning **`X = 30.02 to 38.98 mm`** *(between Gear `X = 30` and Rear Bearing `X = 39`)*.

> **Why `OD = 12.0 mm`?** On a `608ZZ` bearing, the inner race ends at `Ø12.2 mm` and the rubber/metal shield sits at `Ø12.5–18.0 mm`. A `Ø12.0 mm` spacer touches **ONLY the inner race** and can NEVER rub the stationary shield or outer race!

### Check Your Result
The `Ø8 mm` shaft passes cleanly through both bearings, the `40T` gear, and both golden brass inner-race spacers:

![Step 10 — Output Shaft and Brass Inner-Race Spacers](images/day2/step_10_shaft_and_brass_spacers.png)

---

## STEP 11 — Design the Split-Collar Clamping Output Hub (`TORQUE COUPLING`)

**Active Component:** `Output_Shaft_Assembly` → then `root`  
**Goal:** Build a cobalt-blue split-collar clamping hub (`360°` uniform radial grip—far stronger and gentler on steel shafts than a point-contact set screw!).

1. Keep **`Output_Shaft_Assembly`** active.
2. **Hub Body (`Split_Clamping_Hub`):** **`Cylinder`** (`New Body`) `Base: [52, 21, 78]`, `Axis: [1, 0, 0]`, `Diameter: 24.0 mm`, `Height: 16.0 mm` *(spans `X = 52..68 mm`)*.
3. **Clamping Ear (`Hub_Clamp_Ear`):** **`Box`** (`Join` to `Split_Clamping_Hub`) `Length: 16.0`, `Width: 14.0`, `Height: 18.0`, `Corner: [52, 14, 78]`.
4. **Shaft Bore (`Hub_Bore`):** **`Cylinder`** (`Cut`) `Base: [51, 21, 78]`, `Axis: [1, 0, 0]`, `Diameter: 8.04 mm`, `Height: 18.0 mm`.
5. **Radial Flex Split Slot (`Hub_Split_Slot`):** **`Box`** (`Cut`) `Length: 18.0`, `Width: 1.6`, `Height: 19.0`, `Corner: [51, 20.2, 78]` *(cuts upward through the clamping ear so tightening the bolt squeezes the bore shut!)*.
6. **Tangential Clamp Hole (`Hub_Clamp_Hole`):** **`Cylinder`** (`Cut`) `Base: [60, 13, 91]`, `Axis: [0, 1, 0]`, `Diameter: 3.4 mm`, `Height: 16.0 mm`. Color cobalt blue (`A` → `#1d4ed8`).
7. Return to **`root`** and insert **`ISO 4762 M3×16 SHCS`** (`Hub_Clamp_Bolt`) through the clamping ear at `[60, 14, 91]` along `+Y`.

### Check Your Result
Your complete rotating drivetrain is finished—from NEMA-17 shaft to split-collar clamping hub:

![Step 11 — Cobalt-Blue Split-Collar Clamping Hub](images/day2/step_11_split_clamping_hub.png)

---

## STEP 12 — Start `Gearbox_Lower` with Locating Shear Shoulders (`LOAD PATHS`)

**Active Component:** `Gearbox_Lower`  
**Goal:** Start the split lower gearbox housing directly on top of the `2020` rails (`Z = 40 mm`) with **integral `3.0 mm` locating shear shoulders** hugging both rails (`Rule #3: Screws Clamp; Geometry Locates`).

1. Activate **`root`**, then create & activate **`New Component`** named **`Gearbox_Lower`**.
2. **Base Mounting Plate (`GB_Base_Plate`):** **`SOLID > CREATE > Box`** `Length: 50`, `Width: 88`, `Height: 7`, `Corner: [0, -44, 40]`, `Body Name: Gearbox_Lower_Body` *(spans across both `2020` rails from `Y = -44` to `+44`!)*.
3. **Front Shear Shoulder (`Shear_Shoulder_NegY`):** **`Box`** (`Join`) `Length: 50`, `Width: 4.0`, `Height: 3.0`, `Corner: [0, -26, 37]` *(drops `3 mm` down against the inner face `Y = -26` of the front `2020` rail!)*.
4. **Rear Shear Shoulder (`Shear_Shoulder_PosY`):** **`Box`** (`Join`) `Length: 50`, `Width: 4.0`, `Height: 3.0`, `Corner: [0, +22, 37]` *(drops `3 mm` down against the inner face `Y = +26` of the rear `2020` rail!)*.
5. Color deep industrial teal (`A` → `#0f5c54`).

### Check Your Result
Look closely underneath the teal base plate: both integral shear shoulders lock positively between the two silver `2020` rails so sideways gear forces never shear the M5 bolts:

![Step 12 — Gearbox Base Plate and 2020 Shear Shoulders](images/day2/step_12_gearbox_base_shear_shoulders.png)

---

## STEP 13 — Build `Gearbox_Lower` Cavity, Pilot Bore & Stepped Bearing Pockets

**Active Component:** `Gearbox_Lower`  
**Goal:** Extrude the lower housing up to the horizontal split plane (`Z = 78 mm`), carve the gear cavity, register the NEMA-17 `Ø22.1 mm` pilot bore, and cut the **stepped `Ø18 / Ø22.05 mm` outer-race bearing seats**.

1. **Lower Block (`GB_Lower_Block`):** **`Box`** (`Join`) `Length: 50`, `Width: 102`, `Height: 31`, `Corner: [0, -45, 47]` *(top sits cleanly at `Z = Z_shaft = 78 mm`!)*.
2. **Split-Case Clamping Flanges (`GB_Lower_Flange_NegY` & `PosY`):** Two **`Box`** (`Join`) `Length: 50`, `Width: 11`, `Height: 10` at `Corner: [0, -56, 68]` and `[0, +57, 68]` *(underside at `Z = 68 mm` for backside inserts!)*.
3. **Internal Gear Cavity (`GB_Lower_Cavity`):** **`Box`** (`Cut`) `Length: 28`, `Width: 92`, `Height: 33`, `Corner: [11, -41, 45]` *(gives generous clearance around both `16T` & `40T` gears!)*.
4. **NEMA-17 Pilot & Shaft Bores:**
   - **`GB_Lower_Pilot_Bore`:** **`Cylinder`** (`Cut`) `Base: [-1, -21, 78]`, `Axis: [1, 0, 0]`, `Diameter: 22.10 mm`, `Height: 3.2 mm`.
   - **`GB_Lower_MotorShaft_Bore`:** **`Cylinder`** (`Cut`) `Base: [-1, -21, 78]`, `Axis: [1, 0, 0]`, `Diameter: 10.0 mm`, `Height: 14.0 mm`.
5. **Stepped Bearing Pockets (`Rule #4: Outer-Race Contact Only!`):**
   - **Through Outer-Race Shoulder (`GB_Lower_Bearing_Shoulder_Bore`):** **`Cylinder`** (`Cut`) `Base: [-1, +21, 78]`, `Axis: [1, 0, 0]`, `Diameter: 18.0 mm`, `Height: 52.0 mm` *(clears `608ZZ` shields & inner race completely!)*.
   - **Front Bearing Pocket (`GB_Lower_Bearing_Pocket_F`):** **`Cylinder`** (`Cut`) `Base: [3.9, +21, 78]`, `Axis: [1, 0, 0]`, `Diameter: 22.05 mm`, `Height: 7.2 mm` *(`H7/k6` outer-race seat at `X = 4..11`)*.
   - **Rear Bearing Pocket (`GB_Lower_Bearing_Pocket_R`):** **`Cylinder`** (`Cut`) `Base: [38.9, +21, 78]`, `Axis: [1, 0, 0]`, `Diameter: 22.05 mm`, `Height: 7.2 mm` *(`X = 39..46`)*.

### Check Your Result
Both gears sit centered inside the teal cavity and both `608ZZ` bearings nestle snugly into the half-round stepped outer-race saddles:

![Step 13 — Gearbox Lower Cavity and Stepped Bearing Pockets](images/day2/step_13_gearbox_lower_bearing_pockets.png)

---

## STEP 14 — Drill Backside Insert Bores & Seat Compression-Loaded Brass Inserts

**Active Component:** `Gearbox_Lower` → then `Backside_Inserts`  
**Goal:** Apply **Golden Rule #5 (*Load Metal Inserts in Compression*)** by installing all 4× M3 brass heat-set inserts from the **UNDERSIDE (`Z = 68 mm`)** of the split-case flanges!

1. With **`Gearbox_Lower`** active, drill the **4× M5 Rail Mounting Holes** (`Ø5.4 mm`, `Z = 39..49`) at `(12, -36)`, `(38, -36)`, `(12, +36)`, `(38, +36)`.
2. At the 4 flange clamp coordinates **`(10, -51)`, `(40, -51)`, `(10, +63)`, `(40, +63)`**, drill two stepped bores per corner:
   - **Top Clearance Through-Hole (`GB_Lower_ClampThru_1..4`):** `Ø3.4 mm`, `Z = 67..79` *(M3 bolt shank passes freely through upper flange wall)*.
   - **Underside Heat-Set Bore (`GB_Backside_Insert_Bore_1..4`):** `Ø4.6 mm`, **`Z = 67.5..74.0 mm`** *(enters from the BOTTOM face `Z = 68 mm`, leaving `4.0 mm` of solid teal wall above it!)*
3. Create & activate **`New Component`** named **`Backside_Inserts`**, and model/insert 4× golden M3 brass heat-set inserts (`OD 4.56 mm`, `ID 2.6 mm`, `Z = 68.0..73.7 mm`) at those 4 underside pockets.
4. Right-click **`Gearbox_Lower:1`** and **`Backside_Inserts:1`** → **`Ground`**.

> **Engineering Why (Compression vs. Tension):** When the top M3×16 bolt tightens, it pulls the brass insert **UPWARD** into the `4.0 mm` solid teal wall shoulder above it—putting the housing in pure **compression** so the insert can NEVER pull out!

### Check Your Result
Orbit underneath the teal flange: you should see the golden brass inserts seated cleanly from below!

![Step 14 — Backside Compression-Loaded Brass Inserts](images/day2/step_14_backside_compression_inserts.png)

---

## STEP 15 — Model the Mating `Gearbox_Upper` Cap

**Active Component:** `Gearbox_Upper`  
**Goal:** Cap the split gearbox from `Z = 78 mm` to `Z = 114 mm`, completing the upper half of both `Ø22.05 mm` bearing pockets and the `Ø22.10 mm` NEMA-17 pilot bore.

1. Activate **`root`**, then create & activate **`New Component`** named **`Gearbox_Upper`**.
2. **Upper Block (`GB_Upper_Block`):** **`Box`** `Length: 50`, `Width: 102`, `Height: 36`, `Corner: [0, -45, 78]`, `Body Name: Gearbox_Upper_Body`. Chamfer the 2 top long X-edges (`3.0 mm`).
3. **Mating Clamping Flanges (`GB_Upper_Flange_NegY` & `PosY`):** Two **`Box`** (`Join`) `Length: 50`, `Width: 11`, `Height: 7` at `Corner: [0, -56, 78]` and `[0, +57, 78]` *(top face at `Z = 85 mm`)*.
4. **Upper Gear Cavity (`GB_Upper_Cavity`):** **`Box`** (`Cut`) `Length: 28`, `Width: 92`, `Height: 31`, `Corner: [11, -41, 78]`.
5. **Mirror the Exact Upper Half of All Bores:**
   - `GB_Upper_Pilot_Bore` (`Ø22.10 mm`, `X = -1..2.2`), `GB_Upper_MotorShaft_Bore` (`Ø10.0 mm`)
   - `GB_Upper_Bearing_Shoulder_Bore` (`Ø18.0 mm` through), `GB_Upper_Bearing_Pocket_F/R` (`Ø22.05 mm`, `X = 4..11` & `39..46`)
6. **4× Flange Clearance Holes (`GB_Upper_ClampHole_1..4`):** `Ø3.4 mm` (`Z = 77..86`) at `(10, -51)`, `(40, -51)`, `(10, +63)`, `(40, +63)`.
7. Color cool industrial gray (`A` → `#8a95a5`), **`Ground`** `Gearbox_Upper:1`, and return to **`root`**.

### Check Your Result
The cool-gray upper cap mates flush onto `Gearbox_Lower` at `Z = 78 mm`, fully enclosing the spur gear stage while leaving the cobalt-blue clamping hub exposed outside:

![Step 15 — Mating Gearbox Upper Cap](images/day2/step_15_gearbox_upper_mating.png)

---

## STEP 16 — Insert M3 & M5 Fasteners + Add ECO-001 Hex-Key Access Channels

**Active Component:** `root` → then `Gearbox_Lower`  
**Goal:** Clamp the entire actuator together with standard ISO 4762 bolts AND cut the **`Ø6.0 mm` vertical hex-key access channels (`ECO-001`)** so a real `4 mm` Allen key can tighten all 4 M5 rail bolts!

1. **`SOLID > INSERT > Insert Fastener`** → Insert **4× `ISO 4762 M3×16 SHCS`** (`GB_Clamp_M3_1..4`) pointing `-Z` from top flange face `Z = 85 mm` at `(10, -51)`, `(40, -51)`, `(10, +63)`, `(40, +63)` into the 4 backside brass inserts.
2. Insert **4× `ISO 4762 M5×10 SHCS`** (`GB_Frame_M5_1..4`) pointing `-Z` from `Z = 47 mm` at `(12, -36)`, `(38, -36)`, `(12, +36)`, `(38, +36)` directly into the 4 MISUMI `HNTP5-5` M5 T-nuts inside the `2020` rails.
3. Activate **`Gearbox_Lower`** and cut the **4× M5 Bolt Head Pockets (`GB_Mount_HeadPocket_1..4`)** (`Ø9.5 mm`, `Z = 47..59 mm`) AND our **4× ECO-001 Vertical Hex-Key Access Channels (`GB_HexKey_Access_1..4`)**:
   - **`SOLID > CREATE > Cylinder`** (`Operation: Cut`, `Targets: Gearbox_Lower_Body`):
   - **Diameter:** `6.0 mm` | **Height:** `22.0 mm` (`Z = 57..79 mm`, exits cleanly at the open split plane `Z = 78 mm`!)
   - **4 Centers:** `[12, -36, 57]`, `[38, -36, 57]`, `[12, +36, 57]`, `[38, +36, 57]`.
4. Return to **`root`** and test **`SOLID > INSPECT > Socket Reach`**:
   - M3 Flange Bolts (`Ø6.0 × 40 mm` `+Z`): **`clear: true`**!
   - M3 Hub Clamp Bolt (`Ø6.0 × 40 mm` `-Y`): **`clear: true`**!
   - M5 Rail Bolts (`Ø5.5 × 40 mm` `+Z` & `-Z` with `Gearbox_Upper` off): **`clear: true`**!

> **CHECKPOINT 2 — Save `Day2_Gearbox_Done.sc`!** All 35 closed solid bodies and all 9 fasteners are installed and 100% tool-accessible!

### Check Your Result
All 4 M3 flange bolts sit crisp on the split case and all 4 M5 rail bolts lock the gearbox tightly to the 2020 T-slot frame:

![Step 16 — Complete Assembled Actuator](images/day2/step_16_complete_assembly_fasteners.png)

---

## STEP 17 — Wire Up Revolute Joints & Drive Live `2.5 : 1` Gear Motion!

**Active Component:** `root`  
**Goal:** Make the drivetrain actually spin in SolidCraft with exact `2.5 : 1` counter-rotating involute synchronization!

1. **Create Rigid Group for the Rotating Output Sub-Assembly:**
   - Click **`SOLID > ASSEMBLE > Rigid Group`** → select **`Output_Gear_40T:1`**, **`Output_Shaft_Assembly:1`**, and **`Hub_Clamp_Bolt:1`** → **OK** *(so gear, shaft, spacers, blue hub, and clamp bolt spin as one locked shaft!)*.
2. **Create Input Pinion Revolute (`Pinion_Rev`):**
   - Click **`SOLID > ASSEMBLE > As-Built Joint`** → **Type:** `Revolute` | **Components:** `Gearbox_Lower:1` & `Pinion_16T:1` | **Origin:** `[25, -21, 78]` | **Axis:** `+X` | **Name:** `Pinion_Rev`.
3. **Create Output Gear Revolute (`Output_Rev`):**
   - **`As-Built Joint`** → **Type:** `Revolute` | **Components:** `Gearbox_Lower:1` & `Output_Gear_40T:1` | **Origin:** `[25, +21, 78]` | **Axis:** `+X` | **Name:** `Output_Rev`.
4. **Link Them with a Gear Motion Link (`joint.gear`):**
   - Click **`SOLID > ASSEMBLE > Motion Link`** → **Joint A:** `Pinion_Rev` ($r_a = 12.0\text{ mm}$) | **Joint B:** `Output_Rev` ($r_b = 30.0\text{ mm}$) | **Reverse:** Checked (`ratio = -0.400`).
5. **Test Live Motion!** Temporarily hide `Gearbox_Upper_Body` (eye icon in Browser), right-click **`Pinion_Rev` → `Drive Joint`**, and drag from **`0°`** to **`+90°`**:
   - Watch **`Output_Rev`** automatically counter-rotate to **`-36.000°`** exact while the cobalt-blue clamping hub tilts cleanly with zero tooth collisions! Reset to `0°` and unhide `Gearbox_Upper_Body`.

### Check Your Result
Compare the cobalt-blue Split-Collar Clamping Hub at `0°` (vertical ear) vs. `+90°` input (`-36.0°` output tilt):

| Live Drivetrain Pose at `Pinion = 0°` (`Output = 0°`) | Live Drivetrain Pose at `Pinion = +90°` (`Output = -36.0°`) |
|---|---|
| ![Step 17a — Kinematics 0 deg](images/day2/step_17a_kinematics_0deg.png) | ![Step 17b — Kinematics 90 deg](images/day2/step_17b_kinematics_90deg.png) |

---

## STEP 18 — Run All Final Engineering Audits (Exploded View, 3 Sections & BOM)

**Active Component:** `root`  
**Goal:** Prove your actuator is ready for the lab or machine shop—never assume a model is clean without running all four automated audits!

1. **Interference Audit (`SOLID > INSPECT > Interference`):**
   - Run across all `35` bodies → confirm **`0` unintended overlaps** (the only 4 small `8.12 mm³` overlaps are the intentional M5 bolt threads engaging inside the 4 MISUMI `HNTP5-5` T-nuts!).
2. **Automated BOM (`SOLID > ASSEMBLE > Bill of Materials`):**
   - Verify **`13` BOM rows / `25` occurrences** with `T-slot 2020 x 160` (`Qty = 2`), `T-nut M5 post-assembly` (`Qty = 4`), `608` Bearings (`Qty = 2`), `M3×16` (`Qty = 5`), `M5×10` (`Qty = 4`).
3. **Non-Destructive Exploded View (`SOLID > ASSEMBLE > Exploded View`):**
   - Stage `Support_Frame` (`-35 Z`), `T-nuts` (`+14 Z`), `Backside_Inserts` (`+22 Z` below `Gearbox_Lower`!), `Gearbox_Lower` (`+42 Z`), `Drivetrain` (`+92 Z`), `Gearbox_Upper` (`+154 Z`), and `M3 bolts` (`+186 Z`) into **`Day2_Actuator_Exploded`**.
4. **3 Hatched Section Analyses (`SOLID > INSPECT > Section Analysis`):**
   - **Audit #1 (`XZ` at `Y = +21.0 mm`):** Verify `Ø18` outer-race shoulders and `Ø12` brass inner-race spacers isolate both `608ZZ` bearings cleanly!
   - **Audit #2 (`YZ` at `X = +10.0 mm`):** Verify backside M3 brass inserts (compression), `3 mm` locating shear shoulders on both `2020` rails, and open `Ø6 mm` ECO-001 hex-key channels!
   - **Audit #3 (`YZ` at `X = +25.0 mm`):** Verify exact `16T : 40T` involute tooth mesh (`0.15 mm` backlash) and cavity wall clearance!
5. **Save & Export:** Press `Ctrl + S` (`Day2_Geared_Actuator_Module.sc`) and **`File > Export > STEP`** (`Day2_Geared_Actuator_Module.step`).

### Final Visual Verification Check

| Audit #1: Bearing Race Isolation (`XZ · Y = +21`) | Audit #2: Backside Inserts, Shear Shoulders & Hex Channels (`YZ · X = +10`) |
|---|---|
| ![Audit 1 — Bearing Race Isolation](images/day2/day2_03_section_bearing_race_isolation.png) | ![Audit 2 — Backside Inserts & Shear Shoulders](images/day2/day2_04_section_backside_inserts_and_shear_shoulders.png) |

| Audit #3: Involute Gear Mesh Midplane (`YZ · X = +25`) |
|---|
| ![Audit 3 — Gear Mesh Midplane](images/day2/day2_06_section_gear_mesh.png) |

> **CONGRATULATIONS — DAY 2 COMPLETE!**  
> You have built and verified a **35-body, 13-BOM-row, kinematically driven `2.5 : 1` Geared Actuator Module** combining structural steel weldments, MISUMI 2020 T-slot extrusions, involute gear generation, bearing race isolation, compression-loaded backside inserts, and verified tool access!
