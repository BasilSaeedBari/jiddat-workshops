# Day 1 LEGO-Style Step-by-Step Build Manual
## 3-Part Industrial Handheld Field Sensor Enclosure (Zero Plugins Required)

> **Software:** SolidCraft (Base Installation — **No Plugins Needed**)  
> **Units:** Millimeters (`mm`) | **Up Axis:** `+Z`  
> **Target Audience:** Complete Beginners & EE/CE Students (Zero Prior CAD Experience Assumed)  
> **Goal:** Follow every single click, number, and image in this booklet from start to finish to build a **production-grade, 0-interference, fully parametric 3-part electronics enclosure** around a real `50 × 30 mm` PCB, USB-C port, tactile switch, OLED display, LiPo battery, M3 brass heat-set inserts, and ISO M3×16 socket head cap screws.  
> **Completed Reference File:** [`models/Day1_Field_Sensor_Enclosure.sc`](models/Day1_Field_Sensor_Enclosure.sc)

---

## Page 1 — What Is Inside the Box (Your Finished Build)

Before clicking a single button, look at the finished 3-part enclosure you are about to build and every part inside it:

| Finished Assembled Enclosure | Exploded Assembly (All 16 Bodies) |
|---|---|
| ![Finished Enclosure](images/day1/step_14_fasteners_and_complete_assembly.png) | ![Exploded View](images/day1/step_15_exploded_view.png) |

### Parts Inventory ("Bricks in the Box")
| Callout | Part Name | Type | Qty | What It Does |
|---|---|---|---:|---|
| **`Lower_Chassis`** | Lower Chassis Tray (Dark Slate) | Custom Part 1 | 1 | Cradles PCB & LiPo battery; carries stepped lip, 4 brass insert bosses, 2 alignment pins, and 2 tapered snap-fit latches |
| **`Upper_Shell`** | Snap-Locking Upper Shell (Cool Gray) | Custom Part 2 | 1 | Mating stepped groove, exact-constraint round hole + elongated slot, 2 side snap catch windows, 4 M3 counterbores |
| **`Service_Bezel`** | Recessed Service Bezel (Safety Orange) | Custom Part 3 | 1 | Sits flush in top pocket (`0.25 mm` reveal) with beveled OLED display window & tactile switch access hole |
| **`[1]`** | `LiPo_Battery` (`24 × 32 × 6.5 mm`) | COTS Internal | 1 | Power pack isolated in `+X` bay behind divider wall |
| **`[2]`** | `PCB_50x30` (`50 × 30 × 1.6 mm`) | COTS Internal | 1 | Main microcontroller/sensor board with 4× `Ø3.2 mm` mounting holes |
| **`[3]`** | `USB_C_Port` (`9.3 × 9.0 × 3.2 mm`) | COTS Internal | 1 | Edge-mounted USB-C programming/charging port |
| **`[4]`** | `Tactile_Switch` (`6 × 6 mm`) | COTS Internal | 1 | Reset/user button aligned directly under top bezel hole |
| **`[5–6]`** | `M3_Brass_Insert` (`Ø4.6 × 5.7 mm`) | COTS Hardware | 4 | Heat-set threaded brass inserts in the 4 corner bosses |
| **`[7]`** | `OLED_Display` (`27 × 14 × 2.5 mm`) | COTS Internal | 1 | `0.96"` telemetry screen framed under bezel window |
| **`M3x16_SHCS`** | `ISO 4762 M3×16` Socket Head Cap Screw | Standard Library | 4 | Clamps `Upper_Shell` down into the 4 brass inserts |

---

## Page 2 — Controls, Screen Layout & Coordinate Cheat Card

### 3-Button Mouse Controls (Mandatory!)
| Action | Mouse / Keys |
|---|---|
| **Orbit (Rotate 3D View)** | Hold **Middle Mouse Button (Scroll Wheel)** and drag |
| **Pan (Slide Camera)** | Hold **Shift + Middle Mouse Button** and drag |
| **Zoom In / Out** | Roll **Scroll Wheel** up / down |
| **Fit Whole Model on Screen** | Click **View Cube → Home** or `View > Fit` |
| **Undo / Redo** | `Ctrl + Z` / `Ctrl + Y` *(Don't panic if you misclick—just press `Ctrl+Z`!)* |

### Key Keyboard Shortcuts Used Today
| Key | Tool | Key | Tool |
|---|---|---|---|
| `L` | Line (in Sketch) | `E` | Extrude |
| `C` | Center Diameter Circle | `H` | Hole |
| `D` | Sketch Dimension | `F` | Fillet |
| `A` | Appearance (Color & Transparency) | `I` | Measure |

### The 3 Sketch Planes Cheat Card (Read Before Sketching!)
| Plane Name | Sketch Left/Right (`+x`) | Sketch Up/Down (`+y`) | Positive Extrude (`+distance`) |
|---|---|---|---|
| **`XY` (Ground Floor)** | World `+X` (Right) | World `+Y` (Back) | World `+Z` (Up) |
| **`XZ` (Front Wall)** | World `+X` (Right) | **World `-Z` (Down!)** | World `+Y` (Back) |
| **`YZ` (Left/Right Wall)** | World `+Y` (Back) | World `+Z` (Up) | World `+X` (Right) |

> **IMPORTANT RULE — Always Check Your Active Component!**  
> In the **Left Browser Tree**, the currently **Active Component** has a filled radio dot next to its name. Every sketch and 3D feature you create goes inside whichever component is active! Each step below tells you **exactly** which component to activate first.

---

## STEP 0 — Pen & Paper First (Laptops Closed! — 20 Minutes)

**Before opening SolidCraft:** Take a blank sheet of grid paper and a pen.
1. Draw a rough **Top View** rectangle showing the PCB (`50 × 30 mm`) on the left, the LiPo battery (`24 × 32 mm`) on the right, and a divider wall between them.
2. Mark the **USB-C port** poking out the left `-X` wall, the **4 corner M3 screws**, **2 alignment pins** (1 round hole + 1 slot), and **2 side snap-fit latches** at the middle of the front & back walls.
3. Draw a rough **Cross-Section View** slicing through the middle (`Z = 0` to `28 mm`), showing where the parting seam sits (`Z = 15 mm`), the stepped lip-and-groove, the PCB sitting on `4 mm` standoffs, the OLED screen near the top, and the recessed orange bezel sitting flush on top.

> **Engineering Why:** Changing a layout on paper takes 5 seconds. Discovering your battery collides with a corner screw boss after 45 minutes in CAD costs 30 minutes of rework!

---

## STEP 1 — Set Global Parameters & Stage COTS Internals

**Active Component:** `Root` → then `COTS_Internals`  
**Goal:** Enter the 11 master dimensions once so the entire enclosure updates automatically if sizes change, then import/stage the real internal electronics that our custom parts will wrap around.

### Part 1A — Create the Global Parameter Table
1. Start a fresh document in SolidCraft (`File > New Design`) and verify units at bottom-right say **`mm`**.
2. Click **`SOLID`** tab → **`MODIFY`** panel → **`Change Parameters`**.
3. Click **`+ User Parameter`** and add **all 11 rows** exactly as written below (names are case-sensitive!):

| Parameter Name | Expression | What It Controls |
|---|---|---|
| `L` | `100 mm` | Outer enclosure length (along X) |
| `W` | `60 mm` | Outer enclosure width (along Y) |
| `H_bot` | `15 mm` | Lower Chassis height (`Z = 0` to `15`) |
| `H_top` | `13 mm` | Upper Shell height (`Z = 15` to `28`) |
| `wall` | `2.5 mm` | Nominal enclosure wall thickness |
| `corner_r` | `6 mm` | Outer vertical corner fillet radius |
| `clearance` | `0.25 mm` | Mating clearance for groove, USB-C, pins & bezel |
| `reveal` | `0.6 mm` | 45° shadow-line parting chamfer size |
| `lip_h` | `2.0 mm` | Stepped lip-and-groove vertical height |
| `standoff_h` | `4.0 mm` | PCB standoff height above inner floor |
| `insert_bore` | `4.6 mm` | M3 brass heat-set insert pilot hole diameter |

4. Click **OK** to close Parameters.

### Part 1B — Stage & Ground the COTS Internals
1. Click **`SOLID > ASSEMBLE > New Component`**.
   - **Name:** `COTS_Internals` | **Parent:** `root` | Check **Activate** → Click **OK**.
2. **Option A (Classroom Starter Pack):** Click **`SOLID > INSERT > Insert STEP`** and insert `PCB_50x30mm.step`, `USB_C_Port.step`, `Tactile_Switch.step`, `OLED_096.step`, and `LiPo_Battery.step` from `01_Day1_COTS/`, positioned at the exact coordinates below.
3. **Option B (Building the COTS Envelope Directly in SolidCraft — Zero External Files Needed!):**
   - **PCB (`PCB_50x30`):** Click **`SOLID > CREATE > Box`** → `Length: 50`, `Width: 30`, `Height: 1.6`, `Corner: [-40, -15, wall + standoff_h]`, `Body Name: PCB_50x30`. Cut 4 mounting holes (`SOLID > CREATE > Cylinder`, `Operation: Cut`, `Targets: PCB_50x30`, `Axis: [0, 0, 1]`, `Diameter: 3.2`, `Height: 2.0`) at bases `[-36, 11, 6.3]`, `[-36, -11, 6.3]`, `[6, 11, 6.3]`, `[6, -11, 6.3]`. Color it green (`A` → `#1d6f42`).
   - **USB-C Port (`USB_C_Port`):** **`SOLID > CREATE > Box`** → `Length: 9.3`, `Width: 9.0`, `Height: 3.2`, `Corner: [-47.3, -4.5, wall + standoff_h + 1.6]`. Fillet (`F`) its 4 long horizontal edges with `Radius: 1.2 mm`. Color metallic silver (`#b8c0c8`).
   - **Tactile Switch (`Tactile_Switch`):** **`Box`** `6 × 6 × 3.5 mm` at `Corner: [1, -3, wall + standoff_h + 1.6]`, plus **`Cylinder`** (`Operation: Join`) `Diameter: 3.2`, `Height: 2.0` at `Base: [4, 0, 11.6]`. Color matte black (`#2b2d30`).
   - **OLED Display (`OLED_Display`):** **`Box`** `27 × 14 × 2.5 mm` at `Corner: [-31.5, -7, 21.5]`. Color dark navy glass (`#0f172a`).
   - **LiPo Battery (`LiPo_Battery`):** **`Box`** `24 × 32 × 6.5 mm` at `Corner: [14, -16, wall]`. Color brushed foil (`#cfd6de`).
4. In the Left Browser Tree, **Right-click `COTS_Internals:1` → `Ground`** (a pushpin icon appears so the electronics never shift accidentally).
5. Click the radio dot next to **`root`** to return to the top level.

### Check Your Result
You should see all 5 electronics components floating cleanly in space in exact real-world alignment (`[1]` PCB, `[2]` LiPo Battery, `[3]` OLED Display, `[4]` USB-C Port, `[5]` Tactile Switch), with **`0` interferences** when checked via `SOLID > INSPECT > Interference`:

![Step 1 — COTS Internals Staged](images/day1/step_01_parameters_and_cots.png)

> **Engineering Why:** **Golden Rule #1 — Never Model Around Air.** Staging real COTS hardware FIRST turns invisible electronics into hard spatial boundaries that your enclosure wraps around.

---

## STEP 2 — Sketch & Extrude the Lower Chassis Base Block

**Active Component:** `Lower_Chassis` (new!)  
**Goal:** Create Component 1 (`Lower_Chassis`), assign our ABS plastic design rule, sketch the `L × W` outer footprint centered on `[0, 0]`, and extrude it up to `H_bot = 15 mm`.

### Click-by-Click Actions
1. Click **`SOLID > ASSEMBLE > New Component`**:
   - **Name:** `Lower_Chassis` | **Parent:** `root` | Check **Activate** → **OK**.
2. Set the Plastic Rule (optional best practice): Click **`PLASTIC > SETUP > Manage Plastic Rules`**:
   - Create rule **`Field_Enclosure_ABS`** (`Material: ABS`, `Thickness: wall`, `Clearance: clearance`, `Reveal Height: reveal`, `Draft: 0 deg`, check **Active**) → **OK**.
3. Click **`SOLID > CREATE > Create Sketch`** and click the **`XY`** ground plane. Name it `Lower_Base_Sketch`.
4. Click **`SKETCH > CREATE > Center Rectangle`**:
   - Click the **Origin `[0, 0]`** as the center, drag outward, and click to place the corner.
5. Press **`D`** (`Sketch Dimension`):
   - Click the bottom horizontal edge → type **`L`** → press **Enter**. *(It snaps to `100 mm`!)*
   - Click the right vertical edge → type **`W`** → press **Enter**. *(It snaps to `60 mm`!)*
6. **DOF Check:** Look at the sketch status indicator—all 4 rectangle lines must be **fully constrained (`dof = 0`)**.
7. Click **`SKETCH > FINISH SKETCH > Finish Sketch`**.
8. Press **`E`** (`SOLID > CREATE > Extrude`):
   - **Profile:** Click inside the `100 × 60` rectangle.
   - **Distance:** Type **`H_bot`** (`15 mm`).
   - **Operation:** `New Body` | **Body Name:** `Lower_Chassis_Body` | **Feature Name:** `Lower_Base_Extrude` → Click **OK**.
9. Press **`A`** (`Appearance`): Select `Lower_Chassis_Body`, pick blue `#3b82f6`, and temporarily set **Opacity = `0.42`** so you can see through the solid block and confirm the PCB, USB-C port, and battery sit safely inside!

### Check Your Result
A crisp translucent `100 × 60 × 15 mm` block (`volume = 90,000 mm³`) surrounds the PCB, USB-C, tactile switch, and LiPo battery with generous wall margin all around (only the elevated OLED sits above `Z = 15 mm`, where the Upper Shell will go!):

![Step 2 — Base Sketch Extruded Around COTS Internals](images/day1/step_02_base_sketch_extrude.png)

> **Quick Fix:** If your rectangle looks off-center from the electronics, double-click `Lower_Base_Sketch` in the timeline, apply `SKETCH > CONSTRAINTS > Coincident` between the rectangle's diagonal center point and the Origin `[0, 0]`, then click Finish Sketch.

---

## STEP 3 — Fillet Outer Corners & Bottom Edge (BEFORE Shelling!)

**Active Component:** `Lower_Chassis`  
**Goal:** Round the 4 outer vertical corners (`R = corner_r = 6 mm`) and the entire bottom perimeter (`R = 2.0 mm`) while the block is still solid.

### Click-by-Click Actions
1. Press **`F`** (`SOLID > MODIFY > Fillet`):
   - Select the **4 outer vertical corner edges** of `Lower_Chassis_Body` (midpoints `[±50, ±30, 7.5]`).
   - **Radius:** Type **`corner_r`** (`6 mm`).
   - **Feature Name:** `Lower_Corner_Fillets` → Click **OK**.
2. Press **`F`** (`SOLID > MODIFY > Fillet`) a second time:
   - Click **one** straight edge along the **bottom perimeter** (`Z = 0`, e.g., `[0, -30, 0]`). Because the 4 vertical corners are already rounded, SolidCraft automatically selects the entire **tangent chain** around the bottom!
   - **Radius:** Type **`2.0 mm`**.
   - **Feature Name:** `Lower_Bottom_Fillet` → Click **OK**.
3. Press **`A`** (`Appearance`): Set `Lower_Chassis_Body` back to opaque matte slate-blue (`Color: #3d5266`, `Opacity: 1.0`, `Metallic: 0.05`, `Roughness: 0.55`) so all crisp edges are easy to read.

### Check Your Result
`Lower_Chassis_Body` now has **18 smooth faces** (`volume = 89,273 mm³`), sleek `R6` vertical corners, and a comfortable `R2` palm-friendly bottom edge:

![Step 3 — Outer Vertical & Bottom Fillets Applied Before Shelling](images/day1/step_03_outer_fillets.png)

> **Engineering Why — The Fillet-Before-Shell Rule:** When you fillet outer edges *before* calling `Shell`, the shell command automatically offsets those rounds inward (`R_inner = 6.0 - 2.5 = 3.5 mm`), keeping wall thickness perfectly uniform (`2.5 mm`) everywhere. If you shell first and fillet afterward, the outside fillet cuts into a sharp inner corner and creates dangerously thin corners or blows through the wall!

---

## STEP 4 — Shell the Lower Chassis (`thickness = wall`)

**Active Component:** `Lower_Chassis`  
**Goal:** Hollow out the solid block into a `2.5 mm`-walled enclosure tray open at the top (`Z = 15 mm`).

### Click-by-Click Actions
1. Click **`SOLID > MODIFY > Shell`**.
2. **Faces to Remove:** Click the **flat top face** of `Lower_Chassis_Body` at `Z = 15 mm`.
3. **Inside Thickness:** Type **`wall`** (`2.5 mm`).
4. **Feature Name:** `Lower_Shell` → Click **OK**.
5. **Quick Sanity Check:** Click **`SOLID > INSPECT > Interference`** → Click **Compute**. Confirm **`0 interferences`**!

### Check Your Result
`Lower_Chassis_Body` instantly becomes a clean hollow tray (`27 faces`, `volume = 24,092 mm³`). The green PCB, silver USB-C shell, black switch, and silver LiPo battery all sit comfortably inside the `95 × 55 mm` cavity without touching a single wall!

![Step 4 — Shelled Lower Chassis Cradling COTS Internals](images/day1/step_04_shell_lower.png)

> **Quick Fix:** If the shell looks completely closed from the outside, you forgot to click the top face in *Faces to Remove*! Right-click `Lower_Shell` in the bottom timeline → **Edit Feature** → click the top flat face → **OK**.

---

## STEP 5 — Stepped Inner Lip & 0.6 mm Shadow-Line Parting Chamfer

**Active Component:** `Lower_Chassis`  
**Goal:** Add a continuous stepped inner perimeter lip (blocks dust & aligns the upper/lower shells) and a `0.6 mm × 45°` exterior shadow-line parting chamfer so the seam looks intentional and refined.

### Click-by-Click Actions
1. Switch to the **`PLASTIC`** ribbon tab → **`CREATE`** panel → click **`Lip`**.
2. Configure the dialog box:
   - **Rim Face:** Click the flat `2.5 mm`-wide top rim face of `Lower_Chassis_Body` (at `Z = 15 mm`).
   - **Type:** **`Lip`** (raised upward).
   - **Side:** **`Inside`** (steps up along the inner half of the rim wall).
   - **Width:** Type **`wall / 2`** (`1.25 mm`).
   - **Height:** Type **`lip_h`** (`2.0 mm` → lip top reaches `Z = 17.0 mm`).
   - **Feature Name:** `Lower_Stepped_Lip` → Click **OK**.
3. Switch back to **`SOLID`** tab → **`MODIFY`** panel → click **`Chamfer`**.
   - **Edges:** Click **one** edge along the **outer top rim** at `Z = 15 mm` (tangent chain grabs the entire outer loop automatically!).
   - **Distance:** Type **`reveal`** (`0.6 mm`, equal 45° chamfer).
   - **Feature Name:** `Lower_Shadow_Chamfer` → Click **OK**.

### Check Your Result
Look at the full tray and the corner close-up below: you have a razor-clean `1.25 × 2.0 mm` stepped inner alignment lip (`max Z = 17.0 mm`) framed by a crisp `0.6 mm` 45° exterior shadow-line chamfer (`44 faces`, `0 interferences`)!

| Full Tray With Stepped Lip & Chamfer | Close-Up Corner Detail (Lip + Shadow Chamfer) |
|---|---|
| ![Step 5 Full View](images/day1/step_05_stepped_lip_and_shadow_chamfer.png) | ![Step 5b Close-Up](images/day1/step_05b_lip_closeup.png) |

> **Engineering Why:** Two flat flush-mated plastic shells always look slightly crooked in real life because 0.15 mm of mismatch catches overhead light. Putting a `0.6 mm × 45°` chamfer on *both* mating rims turns that seam into an intentional `1.2 mm` shadow-line V-groove that hides real-world tolerances effortlessly!

---

## STEP 6 — Add 4 PCB Standoff Bosses & Battery Divider Wall

**Active Component:** `Lower_Chassis`  
**Goal:** Support the PCB cleanly `4.0 mm` above the enclosure floor using `PLASTIC > Boss` (with automatic root fillets & M2.5 pilot holes!) and add an internal divider wall separating the LiPo battery from the PCB.

### Click-by-Click Actions
1. **Create the 4 PCB Standoff Bosses:** Switch to **`PLASTIC > CREATE > Boss`**.
   - Run **`Boss`** at the **4 exact PCB hole centers** on the inner floor face (`Z = 2.5 mm`):
     1. `Position: [-36, 11, 2.5]` (`Name: PCB_Standoff_FL`)
     2. `Position: [-36, -11, 2.5]` (`Name: PCB_Standoff_RL`)
     3. `Position: [6, 11, 2.5]` (`Name: PCB_Standoff_FR`)
     4. `Position: [6, -11, 2.5]` (`Name: PCB_Standoff_RR`)
   - For **each** of the 4 bosses, enter:
     - **Diameter:** `6.0 mm`
     - **Height:** **`standoff_h`** (`4.0 mm` → top lands right under PCB at `Z = 6.5 mm`!)
     - **Hole Diameter:** `2.6 mm` (M2.5 / self-tapping pilot)
     - **Hole Depth:** **`standoff_h`** (`4.0 mm`)
     - **Root Fillet:** `0.6 mm`
     - Click **OK**.
2. **Create the Battery Divider Retention Wall:**
   - Click **`SOLID > CREATE > Create Sketch`**, select **`XY`** plane with **`Offset: wall`** (`2.5 mm`). Name it `Battery_Divider_Sketch`.
   - Click **`SKETCH > CREATE > Center Rectangle`** → click approximately `[12, 0]`, drag to create a thin vertical bar.
   - Press **`D`** (`Sketch Dimension`):
     - Width (X) = **`1.6 mm`**
     - Height (Y) = **`32 mm`**
     - Horizontal distance from `Origin` to center point `p5` = **`12 mm`**
   - Click **`SKETCH > CONSTRAINTS > Horizontal`** between `Origin` and center point `p5`. Verify **`dof = 0`**!
   - Click **`Finish Sketch`**.
   - Press **`E`** (`Extrude`): Select the rectangle, **Distance:** **`6.0 mm`**, **Operation:** **`Join`** (target: `Lower_Chassis_Body`), **Name:** `Battery_Divider_Wall` → **OK**.
3. **Hide COTS Temporarily** so you can inspect the clean interior! In the Left Browser Tree, click the **Eye icon** next to `PCB_50x30`, `USB_C_Port`, `Tactile_Switch`, `OLED_Display`, and `LiPo_Battery` to hide them.

### Check Your Result
With COTS visible, the green PCB rests squarely on all 4 standoffs and the silver battery sits snugly behind the divider wall (`0` interferences). With COTS hidden, you can see the 4 filleted `PLASTIC > Boss` standoffs and divider wall crystal clearly:

| COTS Visible (PCB Seated on Standoffs) | COTS Hidden (Clean Interior View) |
|---|---|
| ![Step 6 With COTS](images/day1/step_06_pcb_standoffs_with_cots.png) | ![Step 6 Interior Only](images/day1/step_06_pcb_standoffs_and_battery_rib.png) |

---

## STEP 7 — Cut the Parametric USB-C Port Slot & Cable Boot Recess

**Active Component:** `Lower_Chassis`  
**Goal:** Cut a rounded USB-C port window through the left `-X` wall with `+0.25 mm` clearance all around, plus a sleek `0.7 mm` deep exterior cable-boot recess so thick USB-C plugs seat reliably.

### Click-by-Click Actions
1. **Through-Cut for the USB-C Metal Shell:**
   - Click **`SOLID > CREATE > Create Sketch`**, pick **`YZ` plane** with **`Offset: -L/2`** (`X = -50 mm`, right on the outer left wall!). Name it `USBC_Cutout_Sketch`.
   - *(Remember our Plane Cheat Card: on `YZ`, sketch `x = +Y` and sketch `y = +Z`!)*
   - Click **`SKETCH > CREATE > Overall Slot`**: click left end `[-4.75, 9.7]`, click right end `[4.75, 9.7]`, drag height to `3.7`.
   - Press **`D`** (`Sketch Dimension`):
     - Overall slot length = **`9 mm + 2 * clearance`** (`9.5 mm`)
     - Slot height (width) = **`3.2 mm + 2 * clearance`** (`3.7 mm`)
     - Horizontal distance from `Origin` to right arc center (`a1.center`) = **`2.9 mm`** *(Why `2.9 mm`? Center-to-center distance of an overall slot is `Length - Width = 9.5 - 3.7 = 5.8 mm`, so half is `2.9 mm`!)*
     - Vertical distance from `Origin` to `a1.center` = **`wall + standoff_h + 3.2 mm`** (`9.7 mm`)
     - Vertical distance from `Origin` to `a2.center` = **`wall + standoff_h + 3.2 mm`** (`9.7 mm`) *(Dimensioning BOTH arc centers vertically locks the slot completely horizontal so it can't tilt!)*
     - Verify **`dof = 0`** → Click **`Finish Sketch`**.
   - Press **`E`** (`Extrude`): Select the slot, **Direction:** `Positive` (goes `+X` INTO the left wall!), **Distance:** **`wall + 1 mm`**, **Operation:** **`Cut`** (Target: `Lower_Chassis_Body`), **Name:** `USBC_Through_Cut` → **OK**.
2. **External Cable-Boot Recess (`0.7 mm` deep):**
   - Create a second sketch on **`YZ` plane, `Offset: -L/2`**, named `USBC_Recess_Sketch`.
   - Draw **`SKETCH > CREATE > Overall Slot`** centered at the exact same `(0, 9.7)`:
     - Overall length = **`12.5 mm`**, height = **`6.4 mm`**.
     - Dimension `Origin` to `a1.center` horizontal = **`3.05 mm`** *(half of `12.5 - 6.4 = 6.1 mm`)*, and both arc centers vertical = **`wall + standoff_h + 3.2 mm`** (`9.7 mm`). Verify **`dof = 0`** → **`Finish Sketch`**.
   - Press **`E`** (`Extrude`): **Direction:** `Positive`, **Distance:** **`0.7 mm`**, **Operation:** **`Cut`** (Target: `Lower_Chassis_Body`), **Name:** `USBC_Boot_Recess` → **OK**.
3. Turn the Eye icon **ON** for `USB_C_Port` and `PCB_50x30` and orbit to the left (`-X`) side to inspect!

### Check Your Result
Look straight at the left `-X` wall: the silver USB-C receptacle sits dead-center inside the rounded cutout with a crisp uniform `0.25 mm` gap all around, framed by the stepped `0.7 mm` exterior cable-boot recess (`0` interferences)!

![Step 7 — USB-C Port Cutout & Cable Boot Recess](images/day1/step_07_usbc_port_cutout.png)

> **Quick Fix:** If your cut didn't poke through the wall, check **Direction** inside `USBC_Through_Cut`—on `YZ` at `X = -50`, **`Positive`** cuts inward (`+X` into the wall), whereas `Negative` cuts outward into thin air!

---

## STEP 8 — Corner M3 Brass Heat-Set Insert Bosses (2×2 Pattern) & Inserts

**Active Component:** `Lower_Chassis` (then `COTS_Internals` for brass inserts)  
**Goal:** Build one fully parametric corner boss (`OD = 9.0 mm`, `Ø4.6 × 6.5 mm` blind bore, `0.5 mm` lead-in chamfer) using spec-sheet dimensions, pattern it `2×2` across all 4 corners driven by `L` and `W`, and seat the 4 M3 brass inserts.

### Click-by-Click Actions
1. Hide `USB_C_Port` and `PCB_50x30` again so the interior is uncluttered.
2. **Create Master Boss Sketch:**
   - Click **`SOLID > CREATE > Create Sketch`** → **`XY` plane**, **`Offset: wall`** (`Z = 2.5 mm`). Name it `Insert_Boss_Sketch`.
   - Press **`C`** (`Center Diameter Circle`): draw two concentric circles near `[41.5, 21.5]`.
   - Click **`SKETCH > CONSTRAINTS > Concentric`** on both circles.
   - Press **`D`** (`Dimension`):
     - Outer circle diameter = **`9.0 mm`** *(Rule: `1.96×` the `4.6 mm` bore for hoop-stress strength!)*
     - Inner circle diameter = **`insert_bore`** (`4.6 mm`)
     - Horizontal from `Origin` to center = **`L/2 - wall - 6.0 mm`** (`41.5 mm`)
     - Vertical from `Origin` to center = **`W/2 - wall - 6.0 mm`** (`21.5 mm`)
     - Verify **`dof = 0`** → **`Finish Sketch`**.
3. **Extrude Solid Boss Pillar:**
   - Press **`E`** (`Extrude`), select **both** the inner disk AND outer ring (making a solid cylinder so we can drill a blind hole cleanly from the top!), **Distance:** **`H_bot - wall - 1.0 mm`** (`11.5 mm` → top at `Z = 14.0 mm`), **Operation:** **`Join`**, **Name:** `Corner_Boss_Master` → **OK**.
4. **Drill Blind Heat-Set Insert Bore:**
   - Press **`H`** (`SOLID > CREATE > Hole`):
     - **Position:** `["L/2 - wall - 6.0 mm", "W/2 - wall - 6.0 mm", "H_bot - 1.0 mm"]` (top center of the boss at `Z = 14.0 mm`, **Direction:** `-Z`).
     - **Type:** `Simple` | **Diameter:** **`insert_bore`** (`4.6 mm`) | **Depth:** **`6.5 mm`** *(0.8 mm deeper than the 5.7 mm brass insert so melted plastic has a relief reservoir!)*
     - **Name:** `Insert_Bore_Master` → **OK**.
5. **Add Lead-In Chamfer:**
   - Click **`SOLID > MODIFY > Chamfer`** → pick the circular top inner edge of the `Ø4.6 mm` hole (at `Z = 14.0 mm`) → **Distance:** **`0.5 mm`** → **Name:** `Insert_Leadin_Chamfer` → **OK**.
6. **2×2 Rectangular Pattern Across All 4 Corners:**
   - Click **`SOLID > CREATE > Rectangular Pattern`**:
     - **Type:** `Features` → select **`Corner_Boss_Master`**, **`Insert_Bore_Master`**, and **`Insert_Leadin_Chamfer`** from the timeline!
     - **Direction 1 (`-X`):** `Count = 2`, **Spacing 1:** **`L - 2*wall - 12.0 mm`** (`83.0 mm`).
     - **Direction 2 (`-Y`):** `Count = 2`, **Spacing 2:** **`W - 2*wall - 12.0 mm`** (`43.0 mm`).
     - **Watch the Preview Arrows!** Because our master boss sits in the **`+X, +Y`** corner (`[+41.5, +21.5]`), both pattern arrows MUST point **inward** (`-X` left and `-Y` toward you) so all 4 bosses land cleanly inside the 4 corners! If any ghost preview sticks outside the enclosure, flip that direction arrow (or prepend a minus sign to the direction vector).
     - **Name:** `Insert_Boss_Pattern` → **OK**.
7. **Seat the 4 M3 Brass Heat-Set Inserts:**
   - Activate **`COTS_Internals`**.
   - **Option A (Starter Pack):** Insert `M3_Brass_Insert.step` 4 times at `[+41.5, +21.5, 8.3]`, `[-41.5, +21.5, 8.3]`, `[+41.5, -21.5, 8.3]`, `[-41.5, -21.5, 8.3]`.
   - **Option B (Direct in SolidCraft — Zero External Files):** At each of those 4 coordinates `[±41.5, ±21.5, 8.3]`, create a **`SOLID > CREATE > Cylinder`** (`Operation: New Body`, `Diameter: 4.56 mm`, `Height: 5.7 mm`, `Body Name: M3_Brass_Insert_1..4`), then cut its inner bore (`Operation: Cut`, `Diameter: 3.0 mm`, `Height: 6.0 mm`, `Base: [±41.5, ±21.5, 8.15]`), and color all 4 brass gold (`A` → `#d4a72c`, `Metallic: 0.90`, `Roughness: 0.28`).
   - Re-activate **`Lower_Chassis`** before moving to Step 9!

### Check Your Result
All 4 corners now have identical `Ø9.0 mm` chamfered bosses driven parametrically by `L` and `W`, with golden M3 brass heat-set inserts seated flush at `Z = 14.0 mm` (`0` interferences)!

![Step 8 — 4 Corner M3 Brass Heat-Set Insert Bosses & Inserts](images/day1/step_08_insert_bosses.png)

> **Engineering Why:** Never make a heat-set insert hole the exact height of the insert—always add `+0.8 to 1.5 mm` extra blind depth for displaced plastic melt, keep boss wall `OD ≈ 1.8–2.0×` insert OD, and add a `0.5 mm` lead-in chamfer so the hot insert self-centers automatically!

---

## STEP 9 — Add 2 Exact-Constraint Alignment Pins (Lower Chassis)

**Active Component:** `Lower_Chassis`  
**Goal:** Place two diagonal `Ø4.0 mm` chamfered locating pins rising above the parting plane (`Z = 15 → 19 mm`) that will mate with **one Round Hole** and **one Elongated Slot** in the Upper Shell.

### Click-by-Click Actions
1. **Pin A (Back-Left, `[-22, +21.5]` — will mate with Round Hole):**
   - Click **`SOLID > CREATE > Cylinder`**: `Base: [-22, 21.5, wall]`, `Diameter: 7.0`, `Height: H_bot - wall` (`12.5 mm`), `Operation: Join`, `Name: Align_Pedestal_A` → **OK**.
   - Click **`SOLID > CREATE > Cylinder`**: `Base: [-22, 21.5, H_bot]`, `Diameter: 4.0`, `Height: 4.0 mm` (reaches `Z = 19.0 mm`), `Operation: Join`, `Name: Align_Pin_A` → **OK**.
   - Click **`SOLID > MODIFY > Chamfer`**: pick the top circular rim of `Align_Pin_A` (`Z = 19.0`), `Distance: 0.5 mm`, `Name: Align_Pin_Chamfer_A` → **OK**.
2. **Pin B (Front-Right, `[+22, -21.5]` — will mate with Elongated Slot):**
   - Repeat the exact same 3 features at **`[+22, -21.5]`**:
     - `Align_Pedestal_B` (`Ø7.0`, `Base: [22, -21.5, wall]`, `Height: H_bot - wall`)
     - `Align_Pin_B` (`Ø4.0`, `Base: [22, -21.5, H_bot]`, `Height: 4.0 mm`)
     - `Align_Pin_Chamfer_B` (`0.5 mm` top rim chamfer at `Z = 19.0`).

### Check Your Result
Two crisp diagonal stepped locating pins with `0.5 mm` lead-in chamfers rise cleanly `4.0 mm` above the parting plane—completely clear of the PCB, battery, and divider wall (`0` interferences):

![Step 9 — Exact-Constraint Alignment Pins on Lower Chassis](images/day1/step_09_alignment_pins.png)

---

## STEP 10 — Calculator-Driven Tapered Cantilever Snap-Fit Latches (Mirrored)

**Active Component:** `Lower_Chassis`  
**Goal:** Model a constant-stress **50%-tapered cantilever snap-fit latch** sized by the BASF snap-fit strain equation ($\varepsilon_{\max} = 1.38\% < 2.0\%$), add `R0.8 mm` root stress-relief fillets, and mirror it symmetrically across the `XZ` plane!

### Engineering Calculator Inputs (Why Every Number Matters)
| Variable | Value | Role |
|---|---|---|
| Active Beam Length $L$ | `15.5 mm` (`Z = 2.5 → 18.0`) | Longer beam dramatically cuts bending strain ($\varepsilon \propto 1/L^2$) |
| Root Thickness $h_0$ | `2.0 mm` | Thickest at the base where bending moment is highest |
| Tip Thickness $h_1$ | `1.0 mm` (`0.5 × h_0`) | 50% linear taper spreads stress evenly ($K = 1.09$) |
| Undercut Catch Depth $y$ | `1.2 mm` | Positive locking engagement inside Upper Shell window |
| Entry / Return Angles | `30°` entry / `75°` return | Smooth thumb-click assembly; releasable with spudger |
| Root Relief Fillet $r$ | `0.8 mm` ($r/h_0 = 0.40$) | Cuts root stress concentration factor $K_t$ by >50% |
| **Computed Peak Strain** | **$\varepsilon_{\max} = 1.38\%$** | **Safe for ABS (2.0%), PETG (2.5%), and PLA (1.5%)!** |

### Click-by-Click Actions
1. Click **`SOLID > CREATE > Create Sketch`**, select the **`YZ` origin plane** (`X = 0`, sketch `x = +Y`, sketch `y = +Z`). Name it `SnapFit_Profile_Sketch`.
2. Press **`L`** (`Line`) and draw the **7-vertex closed snap-fit cross-section** on the `+Y` side using these exact parametric coordinates (enter them or dimension each point so `dof = 0`!):
   1. Inner root (at floor): `["W/2 - wall - 3.0 mm", "wall"]` → `(24.5, 2.5)`
   2. Outer root (`h0 = 2.0 mm`, `1.0 mm` deflection gap from wall `27.5`): `["W/2 - wall - 1.0 mm", "wall"]` → `(26.5, 2.5)`
   3. Catch base (`L = 15.5 mm`): `["W/2 - wall - 1.0 mm", "H_bot + 3.0 mm"]` → `(26.5, 18.0)`
   4. `75°` releasable return ramp (`+1.2 mm` undercut): `["W/2 - wall + 0.2 mm", "H_bot + 3.32 mm"]` → `(27.7, 18.32)`
   5. `0.5 mm` tip flat land: `["W/2 - wall + 0.2 mm", "H_bot + 3.82 mm"]` → `(27.7, 18.82)`
   6. `30°` lead-in ramp top: `["W/2 - wall - 1.0 mm", "H_bot + 5.90 mm"]` → `(26.5, 20.90)`
   7. `1.0 mm` tapered tip (`50%` of root): `["W/2 - wall - 2.0 mm", "H_bot + 5.90 mm"]` → `(25.5, 20.90)`
   - Close back to Vertex 1 `(24.5, 2.5)` → Verify **`dof = 0`** → Click **`Finish Sketch`**.
3. Press **`E`** (`Extrude`):
   - **Profile:** Click inside the closed snap-fit profile.
   - **Direction:** **`Symmetric`** | **Total Distance:** **`4.0 mm`** (`±2.0 mm` across X).
   - **Operation:** **`Join`** (Target: `Lower_Chassis_Body`) | **Name:** `SnapFit_Latch_PosY` → **OK**.
4. **Add Root Stress-Relief Fillets:**
   - Press **`F`** (`Fillet`): select BOTH straight horizontal edges where the snap-fit base meets the inner floor (`[0, 24.5, 2.5]` and `[0, 26.5, 2.5]`).
   - **Radius:** **`0.8 mm`** | **Name:** `SnapFit_Root_Fillet` → **OK**.
5. **Mirror to the Opposite (`-Y`) Wall:**
   - Click **`SOLID > CREATE > Mirror`**:
     - **Type:** `Features` → select **`SnapFit_Latch_PosY`** AND **`SnapFit_Root_Fillet`** from the timeline.
     - **Mirror Plane:** **`XZ`** origin plane (`Y = 0` — because our latch was drawn on **`YZ`** on the `+Y` side, mirroring across **`XZ`** creates its exact twin on the `-Y` side!).
     - Check **Combine** (`true`) | **Name:** `SnapFit_Latch_Mirror` → **OK**.

### Check Your Result
**Lower Chassis (`Part 1`) is now 100% COMPLETE!** (`volume = 29,139.6 mm³`, `max Z = 20.9 mm`, `0` interferences). Inspect both the full tray and the close-up of the tapered cantilever beam + `R0.8` root fillets:

| Completed Lower Chassis (Both Mirrored Latches) | Close-Up: Constant-Stress Taper + R0.8 Root Relief |
|---|---|
| ![Step 10 Completed Lower Chassis](images/day1/step_10_snap_fit_latches.png) | ![Step 10b Snap-Fit Close-Up](images/day1/step_10b_snap_fit_closeup.png) |

> **Checkpoint Save:** Press `Ctrl+S` and save a backup copy as `Day1_Chassis_Done.sc`!

---

## STEP 11 — Build the Upper Shell Base, Fillets, Shell, Mating Groove & Shadow Chamfer

**Active Component:** `Upper_Shell` (new!)  
**Goal:** Model Component 2 (`Upper_Shell`) top-down directly above `Lower_Chassis` (`Z = 15 → 28 mm`), following the exact same Fillet-Before-Shell sequence, then add the mating **Groove** (`PLASTIC > Lip`) and matching `0.6 mm` shadow-line chamfer.

### Click-by-Click Actions
1. Click **`SOLID > ASSEMBLE > New Component`**:
   - **Name:** `Upper_Shell` | **Parent:** `root` | Check **Activate** → **OK**.
2. Click **`SOLID > CREATE > Create Sketch`** → **`XY` plane**, **`Offset: H_bot`** (`Z = 15.0 mm`). Name it `Upper_Base_Sketch`.
3. Draw **`Center Rectangle`** at `[0, 0]`, dimension width **`L`** and height **`W`** (`dof = 0`) → **`Finish Sketch`**.
4. Press **`E`** (`Extrude`): **Distance:** **`H_top`** (`13.0 mm`, `Z = 15 → 28`), **Operation:** **`New Body`**, **Body Name:** `Upper_Shell_Body`, **Name:** `Upper_Base_Extrude` → **OK**.
5. **Fillet-Before-Shell:**
   - Press **`F`** (`Fillet`): pick the 4 vertical outer corners (`Z = 21.5`) → **Radius:** **`corner_r`** (`6 mm`) → **Name:** `Upper_Corner_Fillets` → **OK**.
   - Press **`F`** (`Fillet`): pick one edge of the **top perimeter** (`Z = 28`, tangent chain grabs all 8 edges) → **Radius:** **`2.0 mm`** → **Name:** `Upper_Top_Fillet` → **OK**.
6. **Shell From Underneath:**
   - Click **`SOLID > MODIFY > Shell`**: orbit slightly under the enclosure (or hide `Lower_Chassis_Body` for 2 seconds!), click the **bottom flat face** of `Upper_Shell_Body` at `Z = 15 mm`, **Thickness:** **`wall`** (`2.5 mm`), **Name:** `Upper_Shell_Hollow` → **OK**.
7. **Cut the Mating Stepped Groove (`PLASTIC > Lip`):**
   - Click **`PLASTIC > CREATE > Lip`**:
     - **Rim Face:** Click the bottom `2.5 mm`-wide rim face of `Upper_Shell_Body` (`Z = 15 mm`).
     - **Type:** **`Groove`** (cuts upward into the rim!)
     - **Side:** **`Inside`**
     - **Width:** **`wall / 2`** (`1.25 mm`) | **Height:** **`lip_h`** (`2.0 mm`) | **Gap (Clearance):** **`clearance`** (`0.25 mm` → cuts a `1.50 × 2.25 mm` clearance groove!)
     - **Name:** `Upper_Mating_Groove` → **OK**.
8. **Matching Shadow-Line Parting Chamfer:**
   - Click **`SOLID > MODIFY > Chamfer`**: pick one edge of the **bottom outer rim** (`Z = 15 mm`) → **Distance:** **`reveal`** (`0.6 mm`) → **Name:** `Upper_Shadow_Chamfer` → **OK**.
9. Press **`A`** (`Appearance`): give `Upper_Shell_Body` a clean cool-gray industrial finish (`Color: #cbd5e1`, `Opacity: 1.0`, `Metallic: 0.05`, `Roughness: 0.45`).

### Check Your Result
Unhide `Lower_Chassis_Body` and look at the sleek two-tone enclosure shell—notice the razor-sharp `1.2 mm` V-groove shadow line running cleanly around the entire perimeter (`44 faces`)!

![Step 11 — Mated Two-Tone Lower Chassis & Upper Shell](images/day1/step_11_upper_shell_block_fillet_shell.png)

---

## STEP 12 — Upper Shell Screw Bosses, Hole-and-Slot Mates & Snap-Fit Catch Windows

**Active Component:** `Upper_Shell`  
**Goal:** Add the 4 top-down counterbored M3 screw bosses (`2×2` pattern), the **Round Locating Hole** (Pin A) + **Elongated Alignment Slot** (Pin B), and the 2 side snap-fit release/catch windows.

### Click-by-Click Actions
1. **4 Counterbored M3 Screw Bosses (`2×2` Pattern):**
   - Create sketch on **`XY` plane**, **`Offset: H_bot + H_top - wall`** (`Z = 25.5 mm`, inner ceiling), named `Upper_ScrewBoss_Sketch`.
   - Draw a **`Circle`** (`C`) at `[41.5, 21.5]`, **Diameter:** `8.2 mm`, dimensioned horizontally **`L/2 - wall - 6.0 mm`** and vertically **`W/2 - wall - 6.0 mm`** (`dof = 0`) → **`Finish Sketch`**.
   - Press **`E`** (`Extrude`): **Direction:** **`Negative`** (downward toward Lower Chassis!), **Distance:** **`H_top - wall + 1.0 mm`** (`11.5 mm` → bottoms out right onto the Lower Chassis boss at `Z = 14.0 mm`!), **Operation:** **`Join`** (Target: `Upper_Shell_Body`), **Name:** `Upper_ScrewBoss_Master` → **OK**.
   - Press **`H`** (`Hole`):
     - **Position:** `["L/2 - wall - 6.0 mm", "W/2 - wall - 6.0 mm", "H_bot + H_top"]` (top outer face `Z = 28 mm`, Direction: `-Z`).
     - **Type:** **`Counterbore`** | **Hole Diameter:** `3.4 mm` (M3 clearance) | **Depth:** **`H_top + 1.5 mm`** (`14.5 mm`) | **C'Bore Diameter:** `6.2 mm` | **C'Bore Depth:** `3.4 mm` *(recesses M3 SHCS head 0.4 mm below top surface!)*
     - **Name:** `Upper_M3_Cbore_Master` → **OK**.
   - Click **`SOLID > CREATE > Rectangular Pattern`**:
     - **Features:** `Upper_ScrewBoss_Master` + `Upper_M3_Cbore_Master`
     - `Dir 1 (-X)`: `Count 2`, Spacing **`L - 2*wall - 12.0 mm`** | `Dir 2 (-Y)`: `Count 2`, Spacing **`W - 2*wall - 12.0 mm`** | **Name:** `Upper_ScrewBoss_Pattern` → **OK**.

2. **Exact Constraint Mate A — Round Locating Hole (at `[-22, +21.5]`):**
   - **`SOLID > CREATE > Cylinder`**: `Base: [-22, 21.5, H_bot + 0.5 mm]`, `Diameter: 8.0 mm`, `Height: H_top - wall - 0.5 mm` (`10.0 mm` up to ceiling `Z = 25.5`), `Operation: Join`, `Name: Align_Round_Boss` → **OK**.
   - **`SOLID > CREATE > Hole`** (`H`): `Position: [-22, 21.5, H_bot + 0.5 mm]`, `Direction: [0, 0, +1]` (upward into boss!), `Diameter: 4.0 mm + clearance` (`4.25 mm`), `Depth: 5.0 mm`, `Name: Align_Round_Hole` → **OK**.

3. **Exact Constraint Mate B — Elongated Alignment Slot (at `[+22, -21.5]`):**
   - Create sketch on **`XY` plane**, **`Offset: H_bot + H_top - wall`** (`Z = 25.5`), named `Align_SlotBoss_Sketch`.
   - Draw **`Overall Slot`** (`Length: 11.0 mm`, `Width: 8.0 mm`, drawn on the `-Y` side centered at `[+22, -21.5]`: dimension `Origin` to right arc center `a1.center` horizontal = **`23.5 mm`** *(`22 + (11-8)/2 = 23.5`)*, and both arc centers vertical = **`21.5 mm`** below Origin, `dof = 0`) → **`Finish Sketch`**.
   - Extrude (`E`) **`Negative`** `H_top - wall - 0.5 mm` (`10.0 mm` down to `Z = 15.5`), **`Join`**, `Name: Align_Slot_Boss` → **OK**.
   - Create sketch on **`XY` plane**, **`Offset: H_bot + 0.5 mm`** (`Z = 15.5`), named `Align_SlotCut_Sketch`.
   - Draw **`Overall Slot`** (`Length: 6.5 mm`, `Width: 4.0 mm + clearance` = `4.25 mm`, centered at `[+22, -21.5]`: dimension `Origin` to `a1.center` horizontal = **`23.125 mm`** *(`22 + (6.5-4.25)/2 = 23.125`)*, and both arc centers vertical = **`21.5 mm`** below Origin, `dof = 0`) → **`Finish Sketch`**.
   - Extrude (`E`) **`Positive`** `5.0 mm` (upward into boss), **`Cut`** (Target: `Upper_Shell_Body`), `Name: Align_Slot_Cut` → **OK**.

4. **Cut Both Side Snap-Fit Catch Windows:**
   - Create sketch on **`XZ` origin plane** (`Y = 0`, sketch `x = +X`, sketch `y = -Z`!), named `Snap_Window_Sketch`.
   - Draw **`Center Rectangle`** centered at `[0, -19.55]` (`Z = 19.55 mm`), **Width:** `5.0 mm`, **Height:** `3.4 mm` (`Z = 17.85..21.25`). Constrain center vertical to Origin and vertical distance **`H_bot + 4.55 mm`** (`dof = 0`) → **`Finish Sketch`**.
   - Press **`E`** (`Extrude`): **Direction:** **`Symmetric`**, **Total Distance:** **`W + 4 mm`** (`64 mm` → cuts cleanly all the way through BOTH `+Y` and `-Y` walls!), **Operation:** **`Cut`** (Target: **`Upper_Shell_Body` ONLY!**), **Name:** `Snap_Catch_Windows` → **OK**.

### Check Your Result
Run **`SOLID > INSPECT > Interference`** → **`0 interferences`**! Hide `Lower_Chassis_Body` momentarily and orbit underneath `Upper_Shell_Body` to verify your Round Hole, Elongated Slot, 4 Screw Bosses, Stepped Groove, and 2 Catch Windows—then unhide `Lower_Chassis_Body` to see the dark-slate snap hook locked cleanly inside the window!

| Underside of Upper Shell (Hole vs. Slot Visible!) | Close-Up: Snap Hook Engaged Inside Side Catch Window |
|---|---|
| ![Step 12 Upper Underside](images/day1/step_12_upper_underside_hole_and_slot.png) | ![Step 12b Snap Hook Engaged](images/day1/step_12b_snap_window_engaged.png) |

> **Quick Fix (Real Classroom Trap!):** Remember that in SolidCraft, `Symmetric` Extrude takes the **TOTAL distance** across both sides (`±distance/2`). If you accidentally typed `W/2 + 2 mm` (`32 mm`), the cut stops inside the hollow air cavity at `Y = ±16 mm` and never cuts the walls—leaving an interference with the snap hooks! Always enter **`W + 4 mm`** (`64 mm`) for symmetric through-cuts across `W`!

---

## STEP 13 — Cut the Recessed Service Pocket & Model Part 3 (`Service_Bezel`)

**Active Component:** `Upper_Shell` (pocket cut) → then **`Service_Bezel`** (new!)  
**Goal:** Cut a `1.2 mm`-deep stepped bezel pocket + inner electronics window in `Upper_Shell`, then design Component 3 (`Service_Bezel`) sitting flush with a `0.25 mm` perimeter clearance, beveled OLED viewing window, and chamfered tactile button opening.

### Click-by-Click Actions
1. **Cut the Stepped Service Pocket in `Upper_Shell`:**
   - Ensure **`Upper_Shell`** is active. *(All four bezel rounded rectangles below share the exact center **`[-8, 0]`**—offset slightly left to sit right over the PCB, OLED, and tactile switch while leaving room for the battery bay on the right!)*
   - Sketch on **`XY` plane, `Offset: H_bot + H_top`** (`Z = 28.0 mm`), named `Bezel_Pocket_Sketch`.
   - Click **`SKETCH > CREATE > Rounded Rectangle`**: bottom-left corner `p0 = [-36, -15]`, top-right corner `p1 = [20, 15]`, `Radius = 3.5 mm` (`56 × 30 mm` centered at `[-8, 0]`). Dimension width `56 mm`, height `30 mm`, and anchor `p0` relative to Origin (`dof = 0`). Finish Sketch.
   - Press **`E`** (`Extrude`): **Direction:** `Negative`, **Distance:** **`1.2 mm`**, **Operation:** **`Cut`** (Target: `Upper_Shell_Body`), **Name:** `Upper_Bezel_Pocket` → **OK**.
   - Sketch on **`XY` plane, `Offset: H_bot + H_top - 1.2 mm`** (`Z = 26.8 mm`), named `Bezel_Opening_Sketch`.
   - Draw **`Rounded Rectangle`**: `p0 = [-32, -11]`, `p1 = [16, 11]`, `Radius = 2.5 mm` (`48 × 22 mm` centered at `[-8, 0]`, leaving a solid `4.0 mm`-wide mounting shelf all around!). Finish Sketch.
   - Press **`E`** (`Extrude`): **Direction:** `Negative`, **Distance:** **`wall`**, **Operation:** **`Cut`** (Target: `Upper_Shell_Body`), **Name:** `Upper_Bezel_ThroughCut` → **OK**.

2. **Create Part 3 (`Service_Bezel`):**
   - Click **`SOLID > ASSEMBLE > New Component`** → **Name:** `Service_Bezel`, **Parent:** `root`, check **Activate** → **OK**.
   - **Outer Flush Flange:** Sketch on **`XY`, `Offset: H_bot + H_top - 1.2 mm`** (`Z = 26.8 mm`), draw **`Rounded Rectangle`** `p0 = [-35.75, -14.75]`, `p1 = [19.75, 14.75]`, `Radius = 3.25 mm` (`56 - 2*clearance` × `30 - 2*clearance`, centered at `[-8, 0]`). Extrude **`Positive`** `1.2 mm` (`Z = 26.8 → 28.0`), **New Body:** `Service_Bezel_Body` → **OK**.
   - **Inner Locating Rim:** Sketch on **`XY`, `Offset: H_bot + H_top - 1.2 mm`**, draw **`Rounded Rectangle`** `p0 = [-31.75, -10.75]`, `p1 = [15.75, 10.75]`, `Radius = 2.25 mm` (centered at `[-8, 0]`). Extrude **`Negative`** `1.3 mm` (`Z = 26.8 → 25.5`), **`Join`** (Target: `Service_Bezel_Body`) → **OK**.
   - **OLED Display Viewing Window:** Sketch on **`XY`, `Offset: H_bot + H_top`** (`Z = 28.0`), draw **`Rounded Rectangle`** `p0 = [-31, -6.5]`, `p1 = [-5, 6.5]`, `Radius = 1.2 mm` (`26 × 13 mm` centered at `[-18, 0]`—directly over `OLED_Display`!). Extrude **`Negative`** `3.0 mm`, **`Cut`** (Target: `Service_Bezel_Body`) → **OK**.
   - **Bevel the OLED Window:** Click **`SOLID > MODIFY > Chamfer`** → pick one top edge of the OLED window (`[-18, -6.5, 28]`) → **Distance:** **`0.5 mm`** → **OK**.
   - **Tactile Switch Access Opening:** Press **`H`** (`Hole`) → `Position: [4, 0, H_bot + H_top]`, `Direction: -Z`, `Diameter: 5.2 mm`, `Depth: 3.0 mm` → **OK**. Chamfer its top rim (`[6.6, 0, 28]`) by **`0.4 mm`** for comfortable finger/stylus feel!
   - Press **`A`** (`Appearance`): color `Service_Bezel_Body` field-instrument safety orange (`#ea580c`, `Metallic: 0.05`, `Roughness: 0.40`).
   - Activate **`root`**.

### Check Your Result
The vibrant safety-orange Service Bezel sits dead-flush with the top of `Upper_Shell` with a crisp `0.25 mm` perimeter reveal—framing the dark OLED screen through its beveled window and centering the circular button opening directly over the tactile switch (`0` interferences)!

![Step 13 — Recessed Service Bezel Seated Flush in Upper Shell](images/day1/step_13_service_bezel_recess_and_part.png)

---

## STEP 14 — Insert 4 ISO 4762 M3×16 Fasteners (Standard Parts Library)

**Active Component:** `root`  
**Goal:** Drop 4 real standardized `ISO 4762 M3×16` Socket Head Cap Screws directly into the 4 counterbored corner seats—zero manual screw modeling!

### Click-by-Click Actions
1. Click **`SOLID > INSERT > Insert Fastener`**.
2. Set the fastener properties:
   - **Family:** `Socket Head Cap Screw (ISO 4762)`
   - **Size:** `M3` | **Length:** `16 mm`
3. Place **4 screws** seated squarely on the 4 counterbore floors (`Z = 24.6 mm`, head pointing `+Z` upward):
   - **`Direction = [0, 0, +1]` Tip:** In SolidCraft `Insert Fastener`, `Direction` points from the threaded shank tip **toward the screw head**! Entering `[0, 0, +1]` seats the cap head cleanly inside the top counterbore (`Z = 24.6 → 27.6 mm`) and drops the `16 mm` shank downward (`Z = 24.6 → 8.6 mm`) straight into the brass insert! *(If your screws point up into the air like antennas, you entered `[0, 0, -1]`—just flip `Direction` to `[0, 0, +1]`!)*
   - `M3x16_SHCS_1`: `[+41.5, +21.5, 24.6]`, Direction `[0, 0, 1]`
   - `M3x16_SHCS_2`: `[-41.5, +21.5, 24.6]`, Direction `[0, 0, 1]`
   - `M3x16_SHCS_3`: `[+41.5, -21.5, 24.6]`, Direction `[0, 0, 1]`
   - `M3x16_SHCS_4`: `[-41.5, -21.5, 24.6]`, Direction `[0, 0, 1]`

### Check Your Result
All 4 steel socket-head cap screws sit `0.4 mm` recessed inside the corner counterbores, clamping `Upper_Shell` down onto the `Lower_Chassis` brass insert bosses with `5.4 mm` (`1.8×D`) thread engagement and **`0` interferences**!

![Step 14 — Complete Assembled 3-Part Field Sensor Enclosure With Fasteners](images/day1/step_14_fasteners_and_complete_assembly.png)

---

## STEP 15 — Create a Non-Destructive Exploded View (Assembly Documentation)

**Active Component:** `root`  
**Goal:** Separate every layer cleanly along `+Z` to create a visual assembly diagram (without permanently moving a single assembled part!).

### Click-by-Click Actions
1. Click **`SOLID > ASSEMBLE > Exploded View`**.
2. Name it **`LEGO_Assembly_Exploded`** and assign vertical `+Z` explode offsets:
   - `Lower_Chassis:1` → `[0, 0, 0]` (stays anchored at bottom)
   - `COTS_Internals:1` → `[0, 0, +26 mm]`
   - `Upper_Shell:1` → `[0, 0, +56 mm]`
   - `Service_Bezel:1` → `[0, 0, +82 mm]`
   - `M3x16_SHCS_1..4` → `[0, 0, +96 mm]`
3. Toggle the exploded view ON to inspect every layer and confirm realistic vertical drop-in assembly order, then toggle it OFF to return to the assembled state!

> **Never Use `Move/Copy (M)` to Explode!** `Move/Copy` permanently shifts your 3D geometry and breaks mating alignment. `SOLID > ASSEMBLE > Exploded View` is 100% non-destructive—your real assembled coordinates never change!

### Check Your Result
Every single layer stacks cleanly along one vertical assembly axis—zero trapped hardware, zero impossible assembly steps!

![Step 15 — Exploded Assembly View](images/day1/step_15_exploded_view.png)

---

## STEP 16 — Engineering Audit #1: Longitudinal Section Analysis (`Y = 0`)

**Active Component:** `root`  
**Goal:** Slice the entire assembled enclosure right down its centerline (`XZ` plane at `Y = 0`) and compare it directly against your **Step 0 Pen & Paper Sketch**!

### Click-by-Click Actions
1. Click **`SOLID > INSPECT > Section Analysis`**.
2. **Plane:** Select **`XZ`** | **At:** `0 mm` | Check **`Flip`** (so the front half hides and you look straight into the back half) | Check **`Hatch: ON`** | **Save As:** `Longitudinal_Y0` → **OK**.
3. Click **`Front`** on the View Cube to look dead-on at the cross-section.

### Audit Checklist (Verify Every Point in the Image!)
- [x] USB-C metal shell sits centered inside the left wall cutout + external cable-boot recess.
- [x] Green PCB rests squarely on top of the filleted PCB standoff bosses (`Z = 6.5 mm`).
- [x] Tactile switch plunger lines up dead-center under the chamfered circular button hole in the orange Service Bezel.
- [x] Dark OLED display sits centered underneath the beveled rectangular bezel viewing window with `1.5 mm` protective air gap.
- [x] Battery Divider Wall completely isolates the LiPo battery from the PCB components.

![Step 16 — Longitudinal Cross-Section Audit (Y = 0)](images/day1/step_16_section_analysis_longitudinal.png)

---

## STEP 17 — Engineering Audit #2: Transverse Snap-Fit & Lip Section (`X = 0`)

**Active Component:** `root`  
**Goal:** Slice across the width (`YZ` plane at `X = 0`) to inspect the tapered cantilever snap-fit engagement, root relief fillets, stepped lip-and-groove clearance, and shadow-line V-groove!

### Click-by-Click Actions
1. Click **`SOLID > INSPECT > Section Analysis`**.
2. **Plane:** Select **`YZ`** | **At:** `0 mm` | **Hatch:** `ON` | **Save As:** `Transverse_SnapFit_X0` → **OK**.
3. Click **`Right`** on the View Cube.

### Audit Checklist (Verify Every Point in the Image!)
- [x] `1.0 mm` vertical clearance gap between the cantilever snap beam and the outer wall allows clean inward deflection.
- [x] `R0.8 mm` root stress-relief fillets smoothly transition the cantilever base into the `2.5 mm` floor.
- [x] Constant-stress taper (`2.0 mm` root → `1.0 mm` tip) is clearly visible.
- [x] Hook rests cleanly inside the Upper Shell catch window with `0.15 mm` vertical clearance on the catch ledge and zero wall collision.
- [x] Stepped lip-and-groove + `0.6 mm` 45° shadow-line V-groove mate cleanly with `0.25 mm` clearance!

![Step 17 — Transverse Snap-Fit & Stepped Lip Cross-Section (X = 0)](images/day1/step_17_section_analysis_transverse_snap.png)

---

## STEP 18 — Engineering Audit #3: Fastener Stack, Brass Inserts, Tool Access & Parametric Stress Test

**Active Component:** `root`  
**Goal:** Slice through the corner fasteners & Alignment Pin A (`XZ` plane at `Y = +21.5 mm`), then run all four automated engineering checks (**Interference**, **Socket Reach**, **BOM**, and **Parametric Rebuild Test**) before saving your final release files!

### Click-by-Click Actions
1. **Corner Fastener & Pin Cross-Section:**
   - Click **`SOLID > INSPECT > Section Analysis`** → **Plane:** `XZ`, **At:** `21.5 mm`, **Flip:** `ON`, **Hatch:** `ON`, **Save As:** `Corner_Insert_Pin_Y21_5` → Click **`Front`** on the View Cube.
   - Verify BOTH `M3×16 SHCS` screws sit below the top surface, pass cleanly through `Ø3.4 mm` clearance bores, and engage `5.4 mm` into the golden **M3 Brass Heat-Set Inserts**—with the `0.8 mm` blind melt-flow pocket clearly visible underneath!
   - Verify **Alignment Pin A** (`Ø4.0 mm` with `0.5 mm` chamfer) sits squarely inside the `Ø4.25 mm` Round Locating Hole with `1.5 mm` head clearance!

![Step 18 — Corner M3 Fastener, Brass Insert Melt Pocket & Alignment Pin Cross-Section (Y = 21.5 mm)](images/day1/step_18_section_corner_insert_screw.png)

2. **Turn Off Section Analysis:** Click **`SOLID > INSPECT > Section Analysis` → `Clear`**.
3. **Run Full Interference Detection (Mandatory Release Gate):**
   - Click **`SOLID > INSPECT > Interference`** → **Compute**.
   - **Required Result:** **`0 interferences`** across all 16 bodies! *(If any overlap appears, SolidCraft highlights the exact red intersecting volume—fix the offending sketch/feature and re-run until `0`!)*
4. **Run Tool Access Audit (`Socket Reach`):**
   - Click **`SOLID > INSPECT > Socket Reach`** → pick the top rim of any M3 screw counterbore (`[44.25, 21.5, 27.6]`), `Diameter: 6.0 mm` (hex-key clearance), `Length: 40 mm` → Confirm **`Clear: true`**!
5. **Run Automated Bill of Materials (`BOM`):**
   - Click **`SOLID > INSPECT > Bill of Materials`** → confirm all 5 top-level rows (`4× ISO 4762 M3×16`, `Lower_Chassis`, `Upper_Shell`, `Service_Bezel`, `COTS_Internals`) appear cleanly!
6. **Parametric Rebuild Stress Test (Proving Your CAD Skills!):**
   - Open **`SOLID > MODIFY > Change Parameters`**:
     - Change `L` from `100 mm` → **`112 mm`** and `W` from `60 mm` → **`66 mm`** → press **Enter**.
     - Watch the Lower Chassis, Upper Shell, stepped lip & groove, shadow-line chamfer, all 4 corner insert bosses, all 4 counterbored screw bosses, USB-C cutout, and both mirrored snap-fit latches **automatically resize with `0` timeline errors**!
     - Now set `L` back to **`100 mm`** and `W` back to **`60 mm`**!
7. **Save & Export Final Deliverables:**
   - Save native parametric file: `File > Save` → **`Day1_Field_Sensor_Enclosure.sc`**.
   - Export universal CAD exchange file: `File > Export` → **`Day1_Field_Sensor_Enclosure.step`**.

---

## Final Self-Check Summary (Did Everything Match?)

| Verification Item | Expected Result | Your Check |
|---|---|---|
| Total Bodies in Assembly | `16` (`Lower_Chassis_Body`, `Upper_Shell_Body`, `Service_Bezel_Body`, `5` COTS electronics, `4` brass inserts, `4` M3×16 SHCS) | [ ] |
| `Lower_Chassis_Body` Volume | `≈ 29,139.6 mm³` (`Closed: true`) | [ ] |
| `Upper_Shell_Body` Volume | `≈ 20,754.2 mm³` (`Closed: true`) | [ ] |
| `Service_Bezel_Body` Volume | `≈ 2,369.8 mm³` (`Closed: true`) | [ ] |
| `SOLID > INSPECT > Interference` | **`0 interferences`** | [ ] |
| `SOLID > INSPECT > Socket Reach` (`Ø6 × 40 mm`) | **`Clear: true`** | [ ] |
| Parametric Rebuild (`L = 112 mm`, `W = 66 mm`) | Rebuilds with **`0` timeline errors**, then restored to `100 × 60 mm` | [ ] |

## Congratulations — Day 1 Competency Unlocked!

You just engineered, assembled, and audited a complete **3-Part Industrial Handheld Field Sensor Enclosure** with **16 bodies**, **11 global parameters**, **0 interferences**, verified **1.38% snap-fit bending strain**, verified **hole-and-slot exact constraint**, verified **tool reach**, and **zero third-party plugins**—a direct reusable template for every EE/CE embedded hardware project you will ever build!
