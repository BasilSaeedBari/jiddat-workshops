# Day 2 CAD Timeline Tutorial Video — Requirements, Pipeline & Storyboard Specification

> **Document ID:** `J3D-HABIB-CAD-VID-002`  
> **Target Project:** Day 2 — Frame-Mounted Geared Drive / Actuator Module ([`Day2_Geared_Actuator_Module.sc`](models/Day2_Geared_Actuator_Module.sc))  
> **Output Deliverable:** [`video/Day2_Geared_Actuator_Timeline_Tutorial.mp4`](video/Day2_Geared_Actuator_Timeline_Tutorial.mp4)  
> **Companion SEPM Report:** [`Day2_SEPM_Verification_Report.md`](Day2_SEPM_Verification_Report.md) ([PDF](Day2_SEPM_Verification_Report.pdf))  
> **Companion LEGO Guide:** [`Day2_Lego_Build_Guide.md`](Day2_Lego_Build_Guide.md) ([PDF](Day2_Lego_Build_Guide.pdf))

---

## 1. Functional & Technical Requirements List

| Req ID | Requirement | Acceptance Criterion |
|---|---|---|
| **VR2-01** | **Full Parametric Timeline Progression** | Walks chronologically through all 137 timeline features: `WELDMENTS` Steel Frame → `techsquid-extrusions` 2020 Rails & M5 T-Nuts → COTS NEMA-17 → `16T:40T` Involute Gears → `608ZZ` Bearings & Brass Spacers → Split-Collar Hub → Split Gearbox + Backside Inserts + ECO-001 Hex Channels → Live Gear Motion → Exploded View & 3 Hatched Section Audits. |
| **VR2-02** | **Live 2D Sketch Previews** | Spotlights **5 dedicated live `2D SKETCH` beats** in 3D space with high-contrast amber HUD glow: `Frame_Skeleton_Sketch`, `T-slot 2020 Section`, `TNut_Positions`, `16T Involute Tooth Sketch`, and `40T Involute Tooth Sketch`. |
| **VR2-03** | **Plugin & Built-In Generator Clarity** | Clearly distinguishes native SolidCraft tools (`WELDMENTS`, `GEAR GEN`, `STD PARTS`, `KINEMATICS`) from the installed **`EXTRUSIONS PLUGIN`** (`techsquid-extrusions v0.1.0`) via color-coded mode pills and exact command paths. |
| **VR2-04** | **Live Animated Gear Rotation Sequence** | Demonstrates the verified `2.5 : 1` `joint.gear` coupling (`ra=12, rb=30`) live across 4 synchronized poses (`Pinion 0° → +30° → +60° → +90°`, `Output 0° → -12° → -24° → -36°`) with `Gearbox_Upper` hidden so the teeth and cobalt-blue Split Clamping Hub visibly rotate! |
| **VR2-05** | **SEPM Audit & ECO-001 Finale** | Concludes with the 35-body labelled Exploded View (`Day2_Actuator_Exploded`), all 3 centered hatched Section Audits (Bearing Race Isolation, Backside Inserts + ECO-001 Hex-Key Channels, Gear Mesh Midplane), and the Quantitative Pass Scorecard (`35/35 Solids · 0 Unintended Clashes · 9/9 Bolts Clear`). |
| **TR2-01** | **Broadcast Encoding & Readability** | `1920 × 1080` (16:9 Full HD), `30 fps`, H.264 `High@L4.1`, `yuv420p`, CRF `18`, `+faststart`, zero HUD overlap on CAD geometry (`492 px` Left HUD + `64 px` Bottom Timeline Bar), `0.45 s` `xfade` cross-dissolves (fast `0.25 s` transitions during the 4-frame live gear rotation!). |

---

## 2. Complete 29-Beat Shot-by-Shot Storyboard (Day 2 Timeline)

| Beat | Phase | Mode | Raw Capture / Timeline Marker | Tools, Plugins & Key Formulas Displayed | Hold (s) |
|---:|---|---|---|---|---:|
| **00** | Intro | `TITLE CARD` | Hero + Exploded Preview | SolidCraft + `WELDMENTS` + `techsquid-extrusions` · 18 Steps | 4.0 |
| **01** | 1 · Frame | `2D SKETCH` | `raw_01` (`Frame_Skeleton_Sketch` visible!) | `Create Sketch (XY +10)` · `140 × 110 mm` centerline loop | 3.5 |
| **02** | 1 · Frame | `WELDMENTS` | `raw_02` (`Steel_Base_Weldment`) | `WELDMENTS › Frame Member` · `20×20×2.0 mm` SHS · `Corner: Mitre` | 3.5 |
| **03** | 1 · Frame | `2D SKETCH` | `raw_03` (`TSlot_Rail_Centers` + `2020 Section`!) | `YZ (-70)` points `Y=±36, Z=30` · MISUMI `2020` T-slot profile | 3.6 |
| **04** | 1 · Frame | `EXTRUSIONS PLUGIN` | `raw_04` (`T-slot 2020 x 160: Rail`) | `techsquid-extrusions.make-extrusion` · `2× 2020 × 160 mm` (BOM `Qty=2`) | 3.6 |
| **05** | 1 · Frame | `2D SKETCH` | `raw_05` (`TNut_Positions` + `T-nut Section`!) | `XY (+40)` · 4× points `(12,±36)` & `(38,±36)` | 3.4 |
| **06** | 1 · Frame | `EXTRUSIONS PLUGIN` | `raw_06` (`T-nut M5 post-assembly`) | `techsquid-extrusions.make-t-nut` · 4× MISUMI `HNTP5-5` M5 T-nuts | 3.5 |
| **07** | 2 · Drive | `COTS-FIRST` | `raw_07` (`Motor_Shaft_Cyl`) | Grounded NEMA-17 (`42.3×42.3×42`, `Ø22` pilot, `Ø5` shaft at `Y=-21, Z=78`) | 3.5 |
| **08** | 2 · Drive | `2D SKETCH` | `raw_08` (`Sketch1` — 16T Involute!) | `SOLID › INSERT › Insert Gear` · `m=1.5, z1=16, α=20°, d1=24 mm` | 3.6 |
| **09** | 2 · Drive | `GEAR GEN` | `raw_09` (`Extrude2` — 16T Pinion) | `16T` Pinion (`b=10 mm`, `Ø5.05` bore, `0.15 mm` backlash) | 3.2 |
| **10** | 2 · Drive | `2D SKETCH` | `raw_10` (`Sketch3` — 40T Involute!) | `m=1.5, z2=40, d2=60 mm` · Exact `C = 42.000 mm` · Phased `+4.5°` | 3.8 |
| **11** | 2 · Drive | `GEAR GEN` | `raw_11` (`Extrude4` — Meshed Stage) | `16T : 40T` `2.5 : 1` reduction (`T_out ≈ 1.035 N·m`) | 3.4 |
| **12** | 2 · Drive | `STD PARTS` | `raw_12` (`Revolve2` — Dual 608ZZ) | `Insert Fastener` · 2× ISO 15 `608` (`8×22×7 mm`) straddle-mounted | 3.5 |
| **13** | 2 · Drive | `RACE ISOLATION` | `raw_13` (`Spacer_Rear_ID`) | `Ø7.98` Output Shaft + 2× `Ø12.0 / Ø8.05` Brass Inner-Race Spacers | 3.6 |
| **14** | 2 · Drive | `CLAMPING HUB` | `raw_14` (`Thread1` — Split Hub) | Cobalt-Blue Split-Collar Hub (`OD 24`, `1.6 mm` slot) + `M3×16` clamp | 3.6 |
| **15** | 3 · Case | `LOAD PATHS` | `raw_15` (`Shear_Shoulder_PosY`) | `Gearbox_Lower` base + `3.0 mm` locating shear shoulders (`Y = ±26`) | 3.6 |
| **16** | 3 · Case | `RACE ISOLATION` | `raw_16` (`GB_Lower_Bearing_Pocket_R`) | Split cavity (`Z=78`), `Ø22.1` motor pilot, `Ø18` outer shoulder & `Ø22.05` `H7/k6` seats | 3.8 |
| **17** | 3 · Case | `COMPRESSION` | `raw_17` (`BIns_ID_4`, underside cam!) | 4× Golden Backside Brass Inserts (`Z = 68 mm`) loaded IN COMPRESSION! | 3.8 |
| **18** | 3 · Case | `SPLIT HOUSING` | `raw_18` (`GB_Upper_ClampHole_4`) | Cool-Gray `Gearbox_Upper` mating cap (`Z = 78..114 mm`) | 3.4 |
| **19** | 3 · Hardware | `ECO-001 PASS` | `raw_19` (`GB_HexKey_Access_4` `137/137`) | 4× `M3×16` + 4× `M5×10` SHCS + 4× `Ø6.0 mm` vertical hex-key channels (`9/9 CLEAR`) | 3.8 |
| **20** | 4 · Motion | `KINEMATICS 0°` | `raw_20` (Open Drivetrain `0°`) | `Rigid Group` + `Pinion_Rev` / `Output_Rev` + `joint.gear (12, 30)` | 2.0 |
| **21** | 4 · Motion | `LIVE MOTION` | `raw_21` (`Pinion +30° → Output -12°`) | Synchronized counter-rotation (`ratio = -0.400`, `0` conflicts) | 1.3 |
| **22** | 4 · Motion | `LIVE MOTION` | `raw_22` (`Pinion +60° → Output -24°`) | Smooth involute tooth mesh with `0.15 mm` radial backlash | 1.3 |
| **23** | 4 · Motion | `LIVE MOTION` | `raw_23` (`Pinion +90° → Output -36°`) | Cobalt-blue Split Clamping Hub rotated `-36.000°` exact! | 2.4 |
| **24** | 4 · Audit | `EXPLODED VIEW` | `raw_24` (`Day2_Actuator_Exploded`) | Non-destructive 35-body exploded assembly (`13` BOM rows) | 4.0 |
| **25** | 4 · Audit | `AUDIT #1` | `raw_25` (Section `XZ · Y = +21.0`) | Bearing Race Isolation: `Ø18` outer shoulder vs. `Ø12` brass inner spacers | 4.2 |
| **26** | 4 · Audit | `AUDIT #2` | `raw_26` (Section `YZ · X = +10.0`) | Backside Compression Inserts + Shear Shoulders + ECO-001 Hex Channels | 4.2 |
| **27** | 4 · Audit | `AUDIT #3` | `raw_27` (Section `YZ · X = +25.0`) | Involute `16T : 40T` Gear Mesh Midplane (`C = 42.000 mm`, `0` clashes) | 4.2 |
| **28** | Finale | `SCORECARD` | Complete Verified Summary | `35/35 Solids · 13 BOM · 0 Unintended Clashes · 9/9 Reach Clear · 2.5:1 Verified` | 4.8 |
