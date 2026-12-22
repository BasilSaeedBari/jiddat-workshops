# Day 3 CAD Timeline Tutorial Video — Requirements, Pipeline & Storyboard Specification

> **Document ID:** `J3D-HABIB-CAD-VID-003`  
> **Target Project:** Day 3 — Articulated Parallelogram Robotic Arm & Synchronized Geared Gripper ([`Day3_Parallelogram_Arm_Gripper.sc`](models/Day3_Parallelogram_Arm_Gripper.sc))  
> **Output Deliverable:** [`video/Day3_Parallelogram_Arm_Timeline_Tutorial.mp4`](video/Day3_Parallelogram_Arm_Timeline_Tutorial.mp4)  
> **Companion SEPM Report:** [`Day3_SEPM_Verification_Report.md`](Day3_SEPM_Verification_Report.md) ([PDF](Day3_SEPM_Verification_Report.pdf))  
> **Companion LEGO Guide:** [`Day3_Lego_Build_Guide.md`](Day3_Lego_Build_Guide.md) ([PDF](Day3_Lego_Build_Guide.pdf))

---

## 1. Functional & Technical Requirements List

| Req ID | Requirement | Acceptance Criterion |
|---|---|---|
| **VR3-01** | **Master-Model Top-Down Timeline** | Walks chronologically from `Master_Kinematic_Sketch` (`dof=0`) → `Base_Plate` → Counterweight `Base_Turret` → Truss-Pocketed `Primary_Arm_Link` & `Parallel_Arm_Link` → `Wrist_Gripper_Palm` → `16T:16T` Gears → ECO-301 360° Pivot-Boss Jaws → Live 4-Bar Lift & Gripper Animation → Exploded View → Hatched Sections → Vector ISO A3 2D Drawing → Final Scorecard. |
| **VR3-02** | **5 Live 2D Sketch Beats Highlighted** | Spotlights `Master_Kinematic_Sketch`, `Primary_Arm_Sketch`, `Prim_Pocket_Sk_1..4`, `Parallel_Arm_Sketch`, `16T Involute Gear Sketch`, and `Jaw_L/R_Sketch` with high-contrast amber HUD glow right before 3D features! |
| **VR3-03** | **ECO-301 Gripper Boss Spotlight** | Includes a dedicated close-up beat (`raw_15`) and hatched section (`raw_21`) highlighting the full 360° `Ø13.0 mm` cylindrical jaw eye-bosses hugging flush `Ø5.0 × 15 mm` dowel pins (`0` clashes). |
| **VR3-04** | **4-Frame Live Closed 4-Bar & Gripper Animation** | Demonstrates the closed 4-bar parallelogram keeping the wrist strictly horizontal (`0.000°` pitch error) while sweeping `0° → -15° → -30° (+80.0 mm lift) → -36°` alongside `+25°` yaw and `+14° ↔ -14°` synchronized jaw pinch! |
| **VR3-05** | **Vector 2D ISO A3 Drawing & Release Finale** | Showcases the authentic exported SolidCraft Third-Angle ISO A3 Engineering Drawing (`Scale 1:3`, `0.49 kg`, `outside_sheet = 0`) and `Release_v1.0/` manifest. |
| **TR3-01** | **Broadcast Encoding** | `1920 × 1080`, `30 fps`, H.264 `High@L4.1`, `yuv420p`, CRF `18`, `+faststart`, zero HUD overlap, smooth `0.45 s` cross-dissolves (`0.25 s` during live 4-bar animation!). |

---

## 2. Complete 24-Beat Shot-by-Shot Storyboard (Day 3 Timeline)

| Beat | Phase | Mode | Raw Capture / View | Tools, Kinematics & Formulas Displayed | Hold (s) |
|---:|---|---|---|---|---:|
| **00** | Intro | `TITLE CARD` | Hero + Elevated Pose | Master Sketch · Closed 4-Bar · 1:1 Gripper · ISO A3 Drawing | 4.0 |
| **01** | 1 · Master | `2D SKETCH` | `raw_01` (`Master_Kinematic_Sketch`) | `Change Parameters` (`L_arm=160, h_para=28, Z_sh=70`) · `dof=0` | 3.6 |
| **02** | 1 · Base | `3D FEATURE` | `raw_02` (`Base_Mount_4`) | Grounded `Ø110×20` `Base_Plate` + `Ø26` yaw boss + 4× M5 holes | 3.4 |
| **03** | 1 · Base | `COUNTERWEIGHT` | `raw_03` (`Turret_PivotB_Bore`) | Cobalt-blue `Base_Turret` + rear servo housing (`69.1%` base mass!) | 3.6 |
| **04** | 2 · Arm | `2D SKETCH` | `raw_04` (`Primary_Arm_Sketch`) | `Center to Center Slot` (`160 mm`) derived directly on `A → C` | 3.5 |
| **05** | 2 · Arm | `3D FEATURE` | `raw_05` (`Primary_Arm_Extrude`) | `Extrude` `t_link = 8 mm` (`Y = -12..-4`) inside lower clevis cheek | 3.2 |
| **06** | 2 · Arm | `2D SKETCH` | `raw_06` (`Prim_Pocket_Sk_1..4`) | 4× Neutral-axis rounded truss pockets preserving bending flanges | 3.5 |
| **07** | 2 · Arm | `LIGHTWEIGHT` | `raw_07` (`Prim_Bore_C`) | `Extrude Cut` + `Ø6.0 H7` bores (`~38%` mass saved → `30.6 g`!) | 3.4 |
| **08** | 2 · Arm | `2D SKETCH` | `raw_08` (`Parallel_Arm_Sketch`) | Upper link (`B → D`) offset `+8 mm` laterally (`Y = +4..+12`) | 3.4 |
| **09** | 2 · Arm | `4-BAR LINKS` | `raw_09` (`Para_Bore_D`) | Zero-collision layered twin truss-pocketed parallelogram links | 3.4 |
| **10** | 3 · Wrist | `3D FEATURE` | `raw_10` (`Grip_Pin_R`) | `Wrist_Gripper_Palm` clevis + twin `Ø5 × 15 mm` ECO-301 pins | 3.5 |
| **11** | 3 · Grip | `2D SKETCH` | `raw_11` (`Sketch3` — 16T Gear) | `Insert Gear` `m=1.5, z=16, C=24.0 mm`, phased `+11.25°` | 3.6 |
| **12** | 3 · Grip | `1:1 GEARS` | `raw_12` (`Extrude4`) | Meshed `16T : 16T` synchronized gripper gears (`0.15 mm` backlash) | 3.4 |
| **13** | 3 · Grip | `2D SKETCH` | `raw_13` (`Jaw_L/R_Sketch`) | Symmetric parallel gripper jaw profiles on `Z = 94.6 mm` | 3.4 |
| **14** | 3 · Grip | `ECO-301 FIX` | `raw_14` (Nominal `0°` Complete) | Safety-orange jaws + `Ø13 mm` 360° pivot bosses (`0` clashes!) | 3.5 |
| **15** | 3 · Grip | `ECO-301 ZOOM` | `raw_15` (Close-Up Gripper) | Close-up: 360° eye-bosses hugging flush `Ø5 × 15 mm` dowel pins! | 3.8 |
| **16** | 4 · Motion | `4-BAR LIFT` | `raw_16` (`Shoulder -15°, Grip +5°`) | Wrist rises `+40.0 mm` at `0.000°` pitch error! | 1.6 |
| **17** | 4 · Motion | `LIVE MOTION` | `raw_17` (`Yaw +15°, Sh -30°, Grip +10°`) | Exact `+80.000 mm` lift (`160·sin 30°`) + synchronized yaw & grip | 1.6 |
| **18** | 4 · Motion | `LIVE MOTION` | `raw_18` (`Yaw +25°, Sh -36°, Grip +14°`) | Full elevated gripping pose · `0` conflicts · `0` interferences! | 2.6 |
| **19** | 4 · Audit | `EXPLODED VIEW` | `raw_19` (`Day3_Exploded`) | Non-destructive 9-component exploded assembly (`0.49 kg`) | 3.8 |
| **20** | 4 · Audit | `AUDIT #1` | `raw_20` (Section `XZ · Y = -8`) | Yaw journal, rear counterweight housing & truss-link cutaway | 4.0 |
| **21** | 4 · Audit | `AUDIT #2` | `raw_21` (Section `YZ · X = 198`) | ECO-301 Proof: flush `Ø5` pins through `16T` gears & `Ø13` bosses | 4.0 |
| **22** | 4 · Release | `2D DRAWING` | `raw_22` (Vector ISO A3 Sheet) | Authentic SolidCraft Third-Angle Drawing (`Scale 1:3`, `Release_v1.0/`) | 4.4 |
| **23** | Finale | `SCORECARD` | Complete Verified Summary | `9/9 Solids · 0 Clashes · 80.000 mm Level Lift · ECO-301 & Release PASS` | 4.8 |
