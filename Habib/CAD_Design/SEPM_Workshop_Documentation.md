# Systems Engineering & Project Management (SEPM) Master Documentation
## CAD & Mechanical Design Workshop — Habib University (EE & CE Competency-First Track)

> **Document ID:** `J3D-HABIB-CAD-SEPM-001`  
> **Version:** `1.0 (Production Release — CAD-Verified)`  
> **Organization:** Jiddat3D × Habib University (Electrical Engineering & Computer Engineering Track)  
> **Total Duration:** 9 Contact Hours (3 Days × 3 Hours/Day)  
> **Primary CAD Platform:** SolidCraft (Free & Open-Source Parametric 3D CAD — Windows, macOS & Linux)  
> **Companion Artifacts:**  
> - Day 1 LEGO-Style Illustrated Student Manual: [`Day1_Lego_Build_Guide.md`](Day1_Lego_Build_Guide.md)  
> - Verified 3D Master Models (`.sc` & `.step`): [`models/`](models/)  
> - Verified GPU Renders & Audit Captures: [`images/day1/`](images/day1/), [`images/day2/`](images/day2/), [`images/day3/`](images/day3/)

---

## Table of Contents

1. [Executive Charter & Competency-First Philosophy](#1-executive-charter--competency-first-philosophy)
2. [Software Ecosystem, Plugin Architecture & Environment Specification](#2-software-ecosystem-plugin-architecture--environment-specification)
3. [What We Will Be Making — Full Engineering Specifications (Days 1–3)](#3-what-we-will-be-making--full-engineering-specifications-days-13)
   - [3.1 Day 1 Artifact: 3-Part Industrial Handheld Field Sensor / IoT Telemetry Enclosure](#31-day-1-artifact-3-part-industrial-handheld-field-sensor--iot-telemetry-enclosure)
   - [3.2 Day 2 Artifact: Frame-Mounted Geared Drive / Actuator Module](#32-day-2-artifact-frame-mounted-geared-drive--actuator-module)
   - [3.3 Day 3 Artifact: Articulated Parallelogram Robotic Arm & Synchronized Geared Gripper](#33-day-3-artifact-articulated-parallelogram-robotic-arm--synchronized-geared-gripper)
4. [What We Will Be Teaching — Pedagogical Design, Learning Outcomes & WBS](#4-what-we-will-be-teaching--pedagogical-design-learning-outcomes--wbs)
5. [Exhaustive SolidCraft Tools, Commands, Menus, Options & Features Reference](#5-exhaustive-solidcraft-tools-commands-menus-options--features-reference)
   - [5.1 Workspace Architecture, Navigation, Timeline & Global Parameters](#51-workspace-architecture-navigation-timeline--global-parameters)
   - [5.2 2D Sketching, Geometric Constraints & Parametric Dimensions (`SKETCH`)](#52-2d-sketching-geometric-constraints--parametric-dimensions-sketch)
   - [5.3 3D Solid Modeling, Modifiers & Construction Geometry (`SOLID`)](#53-3d-solid-modeling-modifiers--construction-geometry-solid)
   - [5.4 Plastic Enclosure Feature Suite (`PLASTIC`)](#54-plastic-enclosure-feature-suite-plastic)
   - [5.5 Built-In Generators, Standard Parts, Weldments & Installed Plugins](#55-built-in-generators-standard-parts-weldments--installed-plugins)
   - [5.6 Top-Down Assemblies, Joints, Closed Loops & Motion Simulation (`SOLID > ASSEMBLE`)](#56-top-down-assemblies-joints-closed-loops--motion-simulation-solid--assemble)
   - [5.7 Automated Engineering Audits & Physical Validation (`SOLID > INSPECT`)](#57-automated-engineering-audits--physical-validation-solid--inspect)
   - [5.8 2D Engineering Drawings & Technical Release Packages (`DRAWING`)](#58-2d-engineering-drawings--technical-release-packages-drawing)
6. [Project Management Controls: Pre-Workshop Provisioning, Risk Register & Acceptance Criteria](#6-project-management-controls-pre-workshop-provisioning-risk-register--acceptance-criteria)
7. [Follow-Up Workshop Bridge & Roadmap](#7-follow-up-workshop-bridge--roadmap)

---

## 1. Executive Charter & Competency-First Philosophy

### 1.1 Strategic Purpose & Target Audience
Electrical Engineering (EE) and Computer Engineering (CE) undergraduates routinely design working PCBs, embedded firmware, motor controllers, and autonomous robots—only to stall during capstone, lab demos, or field testing because their electronics end up hot-glued to cardboard, zip-tied to misaligned brackets, or trapped in 3D-printed boxes whose ports and screw holes do not line up.

This 9-hour workshop is explicitly architected around **CAD for Competency First**:
- **Breadth Before Narrow Specialization:** Rather than spending 9 hours teaching 40 esoteric surfacing commands or hyper-narrow 3D-printing slicer quirks, students learn the **complete modern mechanical engineering workflow** end-to-end: *Pen & Paper Concept Sketching → COTS-First Constraints → Parametric Master Tables → Exact-Constraint Enclosures → Built-in Generators & Structural Frame Plugins → Kinematics & Motion Audits → 2D Engineering Drawings & Release Packages*.
- **Authentic EE/CE Functional Parts:** Every single day produces a **real, multi-component electro-mechanical assembly** that EE/CE students immediately recognize and reuse in senior capstones, IoT deployments, robotics competitions, and instrumentation labs:
  1. **Day 1:** A **3-Part Industrial Field Sensor / IoT Telemetry Enclosure** built around an actual PCB, USB-C receptacle, OLED display, tactile switch, LiPo battery, brass heat-set inserts, and ISO socket-head fasteners.
  2. **Day 2:** A **Frame-Mounted Geared Drive / Actuator Module** combining a NEMA-17 stepper motor, generated involute spur gear reduction stage, ISO 608ZZ ball bearings with race isolation, a split gearbox housing with backside compression-loaded inserts, a split-collar clamping hub, and a hybrid 2020 T-slot aluminum + mitered steel support frame.
  3. **Day 3:** An **Articulated Parallelogram Robotic Arm & Synchronized Geared Parallel-Jaw Gripper** driven by a single Master Kinematic Layout Sketch, closed 4-bar parallelogram joints, 1:1 meshed gripper gears, Center-of-Mass torque analysis, exploded views, automated BOMs, and production-ready 2D engineering drawings.
- **Process-Neutral Engineering Foundations:** Process-specific Design for Manufacturing (DFM) rules (e.g., FDM overhang compensation, sheet-metal bend K-factors) are introduced conceptually through tolerance awareness and bridged cleanly into dedicated follow-up workshops (*CAD for 3D Printing* and *CAD for Sheet Metal*).

### 1.2 The Five Non-Negotiable Engineering Rules (Classroom Anchor)
Posted physically and on every slide deck across all 3 days:

| # | Golden Engineering Rule | Engineering Rationale | Where Reinforced |
|---|---|---|---|
| **1** | **Never Model COTS Hardware** | If a bolt, bearing, motor, PCB, or T-nut exists in a catalog or standard library, insert its STEP/library geometry and design custom parts *around* it. | Day 1 (PCB/USB-C/SHCS), Day 2 (NEMA-17/608ZZ/T-Nuts), Day 3 (Gears) |
| **2** | **Exact Constraint (Hole-and-Slot)** | Two round locating pins over-constrain an assembly and bind under real tolerances. Use **one round hole** (constrains X & Y) + **one elongated slot** (constrains rotation $\theta_Z$ while absorbing center-distance error). | Day 1 (Lower Chassis ↔ Upper Shell) |
| **3** | **Screws Clamp; Geometry Locates** | Fasteners provide axial clamping preload; stepped lips, pilot bores, and locating shoulders absorb transverse shear loads so joints never shift under vibration. | Day 1 (Stepped Lip), Day 2 (2020 Rail Shear Shoulders & NEMA-17 Pilot Bore) |
| **4** | **Isolate Bearing Races** | Housing shoulders must contact **only the stationary outer race**; shaft spacers must contact **only the rotating inner race**. Bridging both races locks the bearing and destroys it. | Day 2 (Dual 608ZZ Bearing Pockets + Ø18 Housing Shoulders + Ø12 Brass Spacers) |
| **5** | **Load Metal Inserts in Compression** | Whenever geometry permits, seat threaded brass inserts from the **backside** so bolt tension pulls the insert *into* the solid boss shoulder rather than attempting to rip it out. | Day 1 (Boss sizing 1.96× OD + melt pocket), Day 2 (Backside Split-Flange Inserts) |

---

## 2. Software Ecosystem, Plugin Architecture & Environment Specification

### 2.1 Primary CAD Software: SolidCraft
**SolidCraft** is selected as the primary workshop CAD platform because it is **free, open-source, cross-platform (Windows, macOS, Linux)**, runs natively on student laptops without cloud lock-in or paid academic licensing hurdles, and provides full industrial parametric solid modeling, plastic features, weldments, gear/fastener generators, closed-loop kinematic assembly simulation, automated interference/thickness/mass audits, and 2D engineering drawings in a single unified environment.

#### SolidCraft Workspace Ribbon Architecture Used in This Workshop
| Ribbon Tab | Core Panels Covered | Primary Workshop Role |
|---|---|---|
| **`SKETCH`** | `CREATE`, `CONSTRAINTS`, `MODIFY`, `PATTERN`, `REFERENCE`, `FINISH SKETCH` | Parametric 2D profiles (`dof = 0`), slots, rounded rectangles, center rectangles, projections, master kinematic skeletons. |
| **`SOLID`** | `CREATE`, `MODIFY`, `CONSTRUCT`, `INSERT`, `ASSEMBLE`, `INSPECT` | Extrude, Hole, Fillet, Chamfer, Shell, Rectangular/Circular Pattern, Mirror, Components, Joints, Gear Links, Section Analysis, Interference, BOM, Exploded Views. |
| **`PLASTIC`** | `SETUP`, `CREATE` | Plastic Design Rules (`ABS`), Stepped `Lip` / `Groove`, Ribbed/Filleted `Boss`, `Snap Fit`, `Rest`. |
| **`WELDMENTS`** | `CREATE`, `MODIFY` | Wireframe-driven structural steel `Frame Member` (SHS/RHS/Channel/I-Beam/Angle), automatic miter/butt `Trim/Extend`, `Gusset`, `End Cap`. |
| **`DRAWING LAYOUT`** | `VIEWS`, `ARRANGE`, `INSERT` | Base View, Projected Orthographic Views, Section Views, Detail Views, Pictorial/Exploded Views. |
| **`DRAWING ANNOTATE`** | `MEASURE`, `GD&T`, `NOTES`, `SYMBOLS` | Datum/Baseline/Chain dimensions, Fit/Tolerance callouts, Hole Callouts, GD&T Feature Control Frames, Center Marks/Lines. |
| **`DRAWING PARTS`** | `ASSEMBLY`, `TABLES` | Automated Parts List (BOM), Item Balloons / Auto-Balloon, Revision Table. |
| **`DRAWING REVIEW`** | `CHANGES`, `OUTPUT`, `REVISION` | `Check Drawing`, vector `Export Sheet` (PDF), `Print Drawing`. |

### 2.2 Built-In Standard Libraries & Generators (Zero External Setup)
Students are explicitly trained to stop hand-drawing standard machine elements and instead use SolidCraft's native generators:
1. **Spur & Helical Gear Generator (`SOLID > INSERT > Insert Gear` — `gear.insert`)**: Exact involute flank geometry from `module`, `teeth`, `pressure_angle`, `face_width`, `backlash`, `profile_shift`, `bore_diameter`, and `internal` ring mode.
2. **ISO Standard Parts & Fastener Library (`SOLID > INSERT > Insert Fastener` — `parts.insert` / `parts.fastener`)**:
   - Fasteners: ISO 4762 Socket Head Cap Screws (SHCS), ISO 7380-1 Button Head, ISO 10642 Countersunk, ISO 4032 Hex Nuts, Washers, Dowel Pins, Shoulder Screws.
   - Bearings: ISO 15 Deep-Groove Ball Bearings (600 / 6000 / 6200 / 6800 series — including **608** `8×22×7 mm` and **625** `5×16×5 mm`).
3. **COTS & ECAD Importers (`SOLID > INSERT`)**: `Insert STEP` (`file.insert_step` with live external link) and `Insert PCB` (`file.insert_gerber` for direct EE KiCad/Altium board import!).
4. **Structural Steel Weldment Library (`WELDMENTS > CREATE > Frame Member` — `frame.member`)**: Parametric `bar`, `round_bar`, `rect_tube` (SHS/RHS), `round_tube` (CHS), `angle` (RSA), `channel` (RSC/PFC), and `i_beam`, with automated miter/butt/coped corner trimming.

### 2.3 Installed SolidCraft Plugins (Days 2 & 3)
| Plugin ID | Display Name | Commands Exposed | Workshop Capability |
|---|---|---|---|
| `techsquid-extrusions` | **Extrusions** (`v0.1.0`) | `make-extrusion`, `make-t-nut` | Generates exact MISUMI 5-series T-slot & OpenBuilds V-slot aluminum extrusion rails (`2020`, `2040`, `2060`, `2080`, `4040`) with optional M5 end-taps & cross-access holes, plus MISUMI `HNTT5` (pre-assembly) and `HNTP5` (post-assembly) M5 T-nuts with automatic component reuse for cut-list BOMs. |
| `techsquid-nuts` | **Hex nuts** (`v0.1.0`) | `make-nut` | Generates ISO 4032 metric hex nuts (`M1.6`–`M24`) and optionally cuts matching hexagonal captive nut pockets with tunable 3D-print clearance (`pocket_adjust`, default `0.2 mm`). |

> **Scope Note for LEGO Build Guides:** Because **Day 1** relies strictly on core SolidCraft tools (`SKETCH`, `SOLID`, `PLASTIC`, `Insert Fastener`, `INSPECT`) with zero third-party plugins required, the hyper-detailed LEGO-style image-by-image manual ([`Day1_Lego_Build_Guide.md`](Day1_Lego_Build_Guide.md)) is produced first for Day 1 so any student with a fresh base install of SolidCraft can complete it independently.

### 2.4 Companion Free Engineering Toolkit ("Work Smarter" Stack)
| Category | Free Tools / Sources | Exact Classroom Role |
|---|---|---|
| **COTS STEP Catalogs** | McMaster-Carr, TraceParts, GrabCAD | Downloading verified STEP envelopes for PCBs, USB-C ports, tactile switches, LiPo packs, NEMA-17 motors, brass heat-set inserts, gussets. |
| **Snap-Fit Calculator** | BASF / Bayer Cantilever Snap-Fit Formula & Web Calculators | Calculating allowable bending strain $\varepsilon$, root thickness $h_0$, 50% constant-stress taper factor $K = 1.09$, undercut $y$, and beam length $L$ instead of guessing. |
| **ISO Fit / Tolerance Calculator** | ISO 286 Hole-Basis Shaft/Hole Calculator | Selecting real engineering fits: Clearance (`H7/g6`), Transition (`H7/k6` for 608ZZ bearings), and Press (`H7/p6`) mapped to CNC vs. 3D printing vs. sheet metal. |
| **2D Kinematic Simulator** | Browser 4-Bar Linkage Simulators (e.g., MotionGen / Linkage) | Rapidly verifying reach, coupler curves, and transmission angles ($40^\circ$–$140^\circ$) before building 3D links on Day 3. |

### 2.5 Workstation Hardware & Classroom Software Requirements
- **OS:** Windows 10/11 (64-bit), macOS 13+, or Linux (Ubuntu 22.04+) with OpenGL/Vulkan GPU driver.
- **Input Hardware (Mandatory):** **3-Button Scroll-Wheel Mouse** at every seat (trackpads degrade 3D orbit/pan/zoom speed by 3× and cause classroom bottlenecks).
- **Physical Supplies (Mandatory):** Blank A4 grid/dot sketching sheets + pens/pencils pre-staged on desks for every day's *Pen & Paper First* block.
- **SolidCraft Pre-Flight Configuration:** Identical SolidCraft version across all lab machines; default document units set to **millimeters (`mm`)**; Day 1–3 Pre-Workshop Digital Starter Pack ZIP extracted locally to avoid campus Wi-Fi bottlenecks.

---

## 3. What We Will Be Making — Full Engineering Specifications (Days 1–3)

Every single 3D CAD assembly below has been **fully designed, parameterized, kinematically tested, and interference-audited inside SolidCraft via MCP**, with verified `.sc` native files, `.step` interchange exports, and GPU-rendered visual verification stored in this repository.

---

### 3.1 Day 1 Artifact: 3-Part Industrial Handheld Field Sensor / IoT Telemetry Enclosure

- **Native CAD File:** [`models/Day1_Field_Sensor_Enclosure.sc`](models/Day1_Field_Sensor_Enclosure.sc)
- **STEP Export:** [`models/Day1_Field_Sensor_Enclosure.step`](models/Day1_Field_Sensor_Enclosure.step)
- **EE/CE Real-World Context:** Houses a real ESP32/STM32-class `50 × 30 mm` sensor PCB with edge-mounted USB-C programming/charging port, onboard tactile reset/mode switch, top-facing `0.96"` OLED telemetry display, and isolated LiPo battery pack—a direct template for EE/CE embedded systems labs and IoT capstone projects.

#### Assembled, Exploded & Engineering Section Verification

| Complete Assembled 3-Part Enclosure | LEGO-Style Exploded Assembly |
|---|---|
| ![Day 1 Assembled Enclosure](images/day1/step_14_fasteners_and_complete_assembly.png) | ![Day 1 Exploded View](images/day1/step_15_exploded_view.png) |

| Longitudinal Cross-Section (`Y = 0`) | Transverse Snap-Fit & Lip Section (`X = 0`) |
|---|---|
| ![Day 1 Longitudinal Section](images/day1/step_16_section_analysis_longitudinal.png) | ![Day 1 Transverse Snap-Fit Section](images/day1/step_17_section_analysis_transverse_snap.png) |

#### Global Parametric Table (Verified Rebuild: `L = 100 → 112 mm`, `W = 60 → 66 mm` Passed)
| Parameter | Nominal Expression | Engineering Function |
|---|---|---|
| `L` | `100 mm` | Overall enclosure outer length (`X ∈ [-50, +50]`) |
| `W` | `60 mm` | Overall enclosure outer width (`Y ∈ [-30, +30]`) |
| `H_bot` | `15 mm` | Lower Chassis height from base to parting plane (`Z ∈ [0, 15]`) |
| `H_top` | `13 mm` | Upper Shell height above parting plane (`Z ∈ [15, 28]`; total height `28 mm`) |
| `wall` | `2.5 mm` | Uniform shell wall thickness (ABS/PETG plastic rule) |
| `corner_r` | `6 mm` | Outer vertical corner fillet radius (applied *before* shelling!) |
| `clearance` | `0.25 mm` | Mating clearance for stepped groove, USB-C cutout, alignment hole/slot, and Service Bezel reveal |
| `reveal` | `0.6 mm` | 45° shadow-line parting chamfer along both outer mating rims (`1.2 mm` total V-groove) |
| `lip_h` | `2.0 mm` | Stepped lip-and-groove vertical engagement depth |
| `standoff_h` | `4.0 mm` | Internal PCB standoff boss height above inner floor (`PCB bottom Z = 6.5 mm`) |
| `insert_bore` | `4.6 mm` | M3 brass heat-set insert pilot bore diameter (`OD 9.0 mm` boss = `1.96×` insert OD) |

#### Verified Engineering Calculations & Design Features
1. **Tapered Constant-Stress Cantilever Snap-Fit Latches (2× Mirrored at `X = 0, Y = ±25.5 mm`):**
   - Active beam length $L = 15.5\text{ mm}$ (`Z = 2.5 → 18.0 mm`), root thickness $h_0 = 2.0\text{ mm}$, tip thickness $h_1 = 1.0\text{ mm}$ (50% linear thickness taper, constant-stress factor $K = 1.09$), beam width $b = 4.0\text{ mm}$, catch undercut $y = 1.2\text{ mm}$, entry ramp $30^\circ$, releasable retention angle $75^\circ$, dual root stress-relief fillets $R = 0.8\text{ mm}$ ($r/h_0 = 0.40$, cutting stress concentration factor $K_t$ by >50%).
   - Peak assembly bending strain:
     $$\varepsilon_{\max} = \frac{1.5 \cdot h_0 \cdot y}{L^2 \cdot K} = \frac{1.5 \times 2.0 \times 1.2}{15.5^2 \times 1.09} = 0.01375 = \mathbf{1.38\%} < 2.0\% \text{ (Safe for ABS, PETG, and PLA)}$$
2. **Exact-Constraint Hole-and-Slot Alignment:**
   - **Pin A** (`Ø4.0 × 4.0 mm` with `0.5 mm` chamfer at `(-22, +21.5)`) engages a **Round Hole** (`Ø4.25 mm`, `Z = 15.5..20.5`) in `Upper_Shell` → constrains X & Y.
   - **Pin B** (`Ø4.0 × 4.0 mm` at `(+22, -21.5)`) engages an **Elongated Slot** (`4.25 × 6.5 mm` along X) in `Upper_Shell` → constrains rotation $\theta_Z$ while absorbing up to $\pm 1.1\text{ mm}$ thermal/print center-distance error without binding.
3. **Threaded Brass Heat-Set Insert Bosses (4× Rectangular Pattern at `(±41.5, ±21.5)`):**
   - Boss `OD = 9.0 mm` (`1.96×` the `Ø4.6 mm` bore), blind depth `6.5 mm` (`0.8 mm` extra melt-flow reservoir below the `5.7 mm` brass insert), `0.5 mm × 45°` lead-in chamfer for coaxial soldering-iron entry.
   - Clamped top-down by **4× ISO 4762 M3×16 SHCS** recessed `0.4 mm` inside `Ø6.2 × 3.4 mm` counterbores, achieving `5.4 mm` (`1.8×D`) thread engagement inside the brass inserts.

#### Day 1 Verified Component & Audit Summary
| Component / Body | Qty | Verified Volume ($\text{mm}^3$) | Engineering Audit Status |
|---|---:|---:|---|
| `Lower_Chassis_Body` | 1 | `29,139.6` | Closed solid; `0` interferences; rebuilds cleanly on `L`/`W` edit |
| `Upper_Shell_Body` | 1 | `20,754.2` | Closed solid; `0` interferences; stepped groove + hole-and-slot + catch windows |
| `Service_Bezel_Body` | 1 | `2,369.8` | Closed solid; `0.25 mm` perimeter reveal; beveled OLED & button windows |
| `COTS_Internals` (PCB, USB-C, Switch, OLED, LiPo, 4× Brass Inserts) | 9 bodies | `8,895.1` | Exact spatial constraints; `0` wall or boss collisions |
| `ISO 4762 M3×16 SHCS` (`parts.insert`) | 4 | `706.4` total | `inspect.socket_reach` (`Ø6.0 × 40 mm` hex-key clearance): **`clear: true`** |
| **Total Assembly Audit** | **16 bodies** | **`61,865.2`** | **`inspect.interference`: `0` overlaps (PASS)** |

---

### 3.2 Day 2 Artifact: Frame-Mounted Geared Drive / Actuator Module

- **Native CAD File:** [`models/Day2_Geared_Actuator_Module.sc`](models/Day2_Geared_Actuator_Module.sc)
- **STEP Export:** [`models/Day2_Geared_Actuator_Module.step`](models/Day2_Geared_Actuator_Module.step)
- **EE/CE Real-World Context:** Mirrors real motorized test rigs, conveyor drives, rover wheel-pods, and automated pan-tilt actuators built by EE/CE robotics & mechatronics teams using off-the-shelf NEMA-17 steppers, 608 skateboard bearings, and 2020 aluminum extrusion frames.

#### Showcase Renders & Internal Engineering Sections

| Complete Assembled Actuator on Hybrid Frame | Open Split-Gearbox Drivetrain & Involute Mesh |
|---|---|
| ![Day 2 Assembled Actuator](images/day2/day2_01_assembled_iso.png) | ![Day 2 Open Gearbox Drivetrain](images/day2/day2_02_open_gearbox_drivetrain.png) |

| Section: Bearing Race Isolation (`Y = +21 mm`) | Section: Backside Inserts & Shear Shoulders (`X = +10 mm`) |
|---|---|
| ![Day 2 Bearing Race Isolation](images/day2/day2_03_section_bearing_race_isolation.png) | ![Day 2 Backside Inserts & Shear Shoulders](images/day2/day2_04_section_backside_inserts_and_shear_shoulders.png) |

#### Day 2 Verified Mechanical Architecture & Specifications
1. **Hybrid Structural Support Frame (Built-In Weldments + Extrusions Plugin):**
   - **Steel Perimeter Weldment (`WELDMENTS > Frame Member`):** Mitered `20 × 20 × 2.0 mm` rectangular steel tubing (`X ∈ [-70, +90]`, `Y ∈ [-65, +65]`, `Z ∈ [0, 20]`).
   - **2020 T-Slot Mounting Rails (`techsquid-extrusions.make-extrusion`):** 2× MISUMI 5-series `2020 × 160 mm` T-slot aluminum extrusions at `Y = ±36 mm, Z ∈ [20, 40]` with automatic BOM component reuse.
   - **Slot Hardware (`techsquid-extrusions.make-t-nut`):** 4× MISUMI `HNTP5-5` post-assembly M5 T-nuts seated inside the top T-slots (`X = 12, 38; Y = ±36`), clamped by 4× M5×10 SHCS bolts with internal hex-key access pockets.
2. **Spur Gear Reduction Stage (`SOLID > INSERT > Insert Gear`):**
   - Module $m = 1.5\text{ mm}$, pressure angle $\alpha = 20^\circ$, face width $b = 10.0\text{ mm}$, radial backlash $0.15\text{ mm}$.
   - **Input Pinion:** $z_1 = 16\text{ teeth}$ ($d_1 = 24.0\text{ mm}$, `Ø5.05 mm` bore on NEMA-17 shaft at `Y = -21, Z = 78`).
   - **Output Gear:** $z_2 = 40\text{ teeth}$ ($d_2 = 60.0\text{ mm}$, `Ø8.05 mm` bore on `Ø8 mm` steel output shaft at `Y = +21, Z = 78`, phased $+4.5^\circ$ = half tooth pitch).
   - **Exact Center Distance & Ratio:**
     $$C = \frac{m(z_1 + z_2)}{2} = \frac{1.5(16 + 40)}{2} = \mathbf{42.000\text{ mm}}, \qquad i = \frac{z_2}{z_1} = \mathbf{2.5 : 1}$$
3. **Bearing Race Isolation & ISO 286 Fits:**
   - **Dual ISO 15 `608` Deep-Groove Ball Bearings (`parts.insert`):** `Ø8 mm` bore, `Ø22 mm` OD, `7 mm` width at `X = 4..11 mm` and `X = 39..46 mm`.
   - **Stepped Housing Outer-Race Shoulders:** `Ø22.05 mm` bearing pockets transitioning to `Ø18.0 mm` axial stop shoulders — contacts **only the stationary outer race**.
   - **Brass Inner-Race Shaft Spacers:** `ID = 8.05 mm, OD = 12.0 mm` spanning `X = 11..20 mm` and `X = 30..39 mm` — contacts **only the rotating inner race**, leaving the bearing shields and outer races completely clear.
4. **Load Paths, Backside Compression Inserts & Split-Collar Clamping Hub:**
   - **Locating Shear Shoulders:** Integral `3.0 mm` deep ribs on `Gearbox_Lower` hugging the inner edges (`Y = ±26 mm`) of both 2020 T-slot rails so lateral gear loads transfer directly into the aluminum extrusions.
   - **Backside M3 Brass Inserts:** Installed from the **underside** (`Z = 68 mm`) of the split-case flanges so the 4× top-down M3×16 clamping bolts pull the brass inserts **in compression** against solid wall material.
   - **Split-Collar Clamping Output Hub:** `OD = 24 mm`, `ID = 8.04 mm`, `1.6 mm` radial split slot with tangential M3×16 SHCS clamp bolt — transmits high torque evenly around the `Ø8 mm` shaft without marring it like a point-contact set screw.
5. **Kinematic & Audit Verification:**
   - **`joint.gear` (`Pinion_Rev` → `Output_Rev`, $r_a = 12, r_b = 30$):** Verified by driving `Pinion_Rev` to `+90.0°` → `Output_Rev` rotated to **`-36.000°`** exact.
   - **Full Assembly Interference Audit:** **`0` unintended overlaps** across all 13 BOM rows (4 intended M5 bolt-in-T-nut thread engagements explicitly declared via `exclude_pairs`).

---

### 3.3 Day 3 Artifact: Articulated Parallelogram Robotic Arm & Synchronized Geared Gripper

- **Native CAD File:** [`models/Day3_Parallelogram_Arm_Gripper.sc`](models/Day3_Parallelogram_Arm_Gripper.sc)
- **STEP Export:** [`models/Day3_Parallelogram_Arm_Gripper.step`](models/Day3_Parallelogram_Arm_Gripper.step)
- **EE/CE Real-World Context:** Integrates Day 2's gear & pivot principles into a complete multi-DOF pick-and-place robotic manipulator where a closed 4-bar parallelogram keeps the gripper level automatically—a classic robotics / control-systems / embedded capstone mechanism.

#### Showcase Renders, Dynamic Motion Pose & Exploded Assembly

| Nominal Horizontal Pose (`0°`) | Elevated & Pinched Pose (`Yaw +25°, Shoulder -32°, Grip +16°`) |
|---|---|
| ![Day 3 Nominal Arm](images/day3/day3_01_assembled_nominal_iso.png) | ![Day 3 Elevated Gripping Pose](images/day3/day3_02_elevated_gripping_pose.png) |

| Synchronized 1:1 Meshed Geared Gripper | Exploded Assembly View (9-Row Automated BOM) |
|---|---|
| ![Day 3 Gripper Close-Up](images/day3/day3_03_gripper_closeup_top.png) | ![Day 3 Exploded View](images/day3/day3_04_exploded_view.png) |

#### Day 3 Verified Kinematic & Engineering Specifications
1. **Master-Model Kinematic Skeleton (`Master_Kinematic_Sketch` on `XZ` plane):**
   - Defines all four parallelogram pivot centers $A(0,70)$, $B(0,98)$, $C(160,70)$, $D(160,98)$ from global parameters (`L_arm = 160 mm`, `h_para = 28 mm`, `Z_sh = 70 mm`) before creating a single 3D solid.
   - Transmission angle at nominal pose = $90^\circ$; across full shoulder limits (`-40°` to `+45°`), transmission angle stays strictly within **$45^\circ$–$130^\circ$** (safely inside the $40^\circ$–$140^\circ$ no-dead-point band!).
2. **Top-Down Lightweighted Truss Links & Zero-Collision Layering:**
   - `Primary_Arm_Link` (`Y ∈ [-12, -4]`) and `Parallel_Arm_Link` (`Y ∈ [+4, +12]`) are laterally separated by `8.0 mm` inside matching clevis cheeks so links can never self-collide across the full workspace.
   - Four neutral-axis rounded truss pockets per link cut structural mass by ~35–40% while preserving top/bottom bending flanges.
   - **Base-Mounted Servo Counterweight (`Base_Turret`):** Keeps actuator mass right behind the yaw/shoulder axis (`X = -46..-22 mm`), directly demonstrating Center-of-Mass moment-arm torque reduction.
3. **Closed 4-Bar Parallelogram Loop & Synchronized 1:1 Gripper Motion Verification:**
   - **7 Chained Revolute Joints + 2 Rigid Groups + 1 Gear Link (`ra = 12, rb = 12`):** `joint.list` reports **`0` conflicts**, **`0` floating chains**.
   - **Closed-Loop Lift Verification:** Driving `Shoulder_Rev` to `-30.0°` lifts `Wrist_Gripper_Palm` by **`80.000 mm`** exact ($160 \cdot \sin 30^\circ = 80.000\text{ mm}$) with **`0.000 mm` height change** (`wrist_pitch_preserved: true` → wrist remains strictly horizontal!).
   - **Synchronized Gripper Verification:** Driving `Grip_Gear_L_Rev` to `+15.0°` automatically drives `Grip_Gear_R_Rev` to **`-15.000°`** via the meshed 16T:16T (`m = 1.5 mm`, `C = 24.0 mm`, `11.25°` tooth phase) involute spur gears.
   - **Full Interference Audit:** **`0` interferences** across all 9 BOM components.
4. **2D Engineering Drawing & Release Package Deliverables:**
   - Orthographic views (Third-Angle projection: Front, Top, Right + Isometric), Section View through clevis/gear pins, Detail View of gear tooth/pivot bore fit, datum-based dimensioning, critical fit tolerances (e.g., `Ø6.00 H7` pivot bore vs. `±0.2 mm` general title-block tolerance), exploded sheet with numbered balloons linked to automated BOM, and clean `Release_v1.0/` folder containing `.STEP` + vector `.PDF` drawings + `.CSV` BOM.

---

## 4. What We Will Be Teaching — Pedagogical Design, Learning Outcomes & WBS

### 4.1 Measurable Learning Outcomes (Bloom's Taxonomy)
By the end of the 9-hour workshop, every EE/CE student will be able to:
1. **Plan (`Create`):** Translate an electro-mechanical packaging or mechanism problem into a pen-and-paper orthographic/cross-section or kinematic stick-figure sketch *before* opening CAD.
2. **Parameterize (`Apply`):** Construct fully constrained (`dof = 0`) sketches and global parameter tables (`L`, `W`, `wall`, `clearance`, `reveal`) that rebuild without errors when dimensions change.
3. **Design Around COTS (`Apply`):** Import STEP/PCB models and standard library components (`Insert Fastener`, `Insert Gear`, `608ZZ Bearings`, `T-Slot Extrusions`) and derive custom housings and brackets top-down around them.
4. **Engineer Real Interfaces (`Analyze`):** Apply exact-constraint hole-and-slot alignment, stepped lip-and-groove rims, shadow-line chamfers, calculator-sized tapered cantilever snap-fits, heat-set insert bosses (normal & backside compression), bearing race isolation, locating shear shoulders, and split-collar clamping hubs.
5. **Simulate & Audit (`Evaluate`):** Assemble multi-body components with chained/closed-loop joints and gear motion links, then verify designs quantitatively using Section Analysis, Interference Detection, Socket Reach (tool access), Thickness Analysis, Center of Mass, and automated BOMs.
6. **Document for Manufacture (`Create`):** Produce readable 2D engineering drawings with orthographic/section/exploded views, datum-based dimensions, critical fit tolerances, numbered balloons, and a clean STEP + PDF release package.

### 4.2 Work Breakdown Structure (WBS) & Time-Boxed 9-Hour Pacing Schedule

| WBS | Day / Time | Module Title | Format | Key Tangible Deliverable / Checkpoint |
|---|---|---|---|---|
| **0.0** | Pre-Day 1 | Environment & Starter Pack Staging | Prep | SolidCraft installed (mm), 3-button mouse verified, Starter Pack ZIP & paper staged |
| **1.1** | Day 1 `0:00–0:20` | Pen & Paper First: Concept Sketching | Offline | Orthographic + cross-section paper sketch of enclosure splits, ports, latches |
| **1.2** | Day 1 `0:20–0:50` | COTS-First Setup, Parameters & Tolerances | Guided | 11 global parameters + COTS electronics envelope staged; process tolerance table |
| **1.3** | Day 1 `0:50–1:35` | Exact Constraint, Shelling & Fit/Finish | Hands-On | `Lower_Chassis`: Fillet-before-Shell, Stepped Lip, 0.6 mm Shadow Chamfer, PCB Standoffs, USB-C cutout, Alignment Pins (**Checkpoint: `Day1_Chassis_Done.sc`**) |
| **—** | Day 1 `1:35–1:50` | *Break + Parameter Table Peer Review* | Break | Rescue checkpoint distributed to anyone behind |
| **1.4** | Day 1 `1:50–2:35` | Calculator-Driven Snap-Fits, Inserts & Upper Shell | Hands-On | Tapered cantilever latches ($\varepsilon = 1.38\%$), 4× M3 brass insert bosses, `Upper_Shell` (Groove, Hole-and-Slot, Catch Windows), `Service_Bezel`, 4× M3×16 SHCS |
| **1.5** | Day 1 `2:35–3:00` | Automated Assembly Audit & Paper Comparison | Audit | Exploded View, 3× Section Analyses, `0` Interference proof, Parametric rebuild test |
| **2.1** | Day 2 `0:00–0:15` | Pen & Paper First: Drive Layout & Load Paths | Offline | Motor → Gear → Bearing → Frame block diagram + shaft centerlines + force arrows |
| **2.2** | Day 2 `0:15–0:50` | Generators & Standard Parts (Gears + Bearings) | Guided | `Insert Gear` (16T & 40T, $m=1.5$, $C=42\text{ mm}$), `Insert Fastener` (608ZZ bearings & SHCS), NEMA-17 STEP |
| **2.3** | Day 2 `0:50–1:25` | Bearing Race Isolation & ISO 286 Fits | Hands-On | Stepped Ø18 outer-race housing shoulders + Ø12 brass inner-race spacers + ISO fit selection |
| **—** | Day 2 `1:25–1:40` | *Break + Center-Distance & Stack-Up Check* | Break | Verify $C = 42.0\text{ mm}$ and axial bearing stackup |
| **2.4** | Day 2 `1:40–2:20` | Structural Frames (Weldments + T-Slot Plugins) | Hands-On | Mitered 20×20×2 steel base frame (`WELDMENTS`), 2× 2020 T-slot rails + 4× M5 T-nuts (`techsquid-extrusions`), cut-list BOM |
| **2.5** | Day 2 `2:20–2:45` | Load Paths, Backside Inserts & Clamping Hub | Hands-On | Split Gearbox mounted top-down with locating shear shoulders, compression-loaded backside M3 inserts, Split-Collar Clamping Hub (**Checkpoint: `Day2_Gearbox_Done.sc`**) |
| **2.6** | Day 2 `2:45–3:00` | Sub-Assemblies, Gear Motion & Tool Access | Audit | Revolute joints + `joint.gear` (`90° → -36°`), interference audit, hex-key reach check |
| **3.1** | Day 3 `0:00–0:15` | Pen & Paper First: Kinematic Stick-Figure | Offline | Stick lines, pivot circles, dashed sweep arcs for reach & jaw travel |
| **3.2** | Day 3 `0:15–0:45` | Master-Model Skeleton & Transmission Angles | Guided | Parametric `Master_Kinematic_Sketch` ($L=160, h=28$); verify $40^\circ$–$140^\circ$ transmission angles (**Checkpoint: `Day3_MasterSketch_Done.sc`**) |
| **3.3** | Day 3 `0:45–1:25` | Top-Down Arm Links, Lightweighting & Gripper | Hands-On | Base Turret (with base-mounted servo counterweight), truss-pocketed parallel links, Wrist Palm, 1:1 meshed 16T gripper jaws |
| **—** | Day 3 `1:25–1:40` | *Break + Parametric Rebuild Stability Check* | Break | Verify link geometry & clearances |
| **3.4** | Day 3 `1:40–2:10` | Closed-Loop Joints, Synchronized Motion & COM | Hands-On | 7 Revolutes + closed 4-bar loop + 1:1 `joint.gear`; verify level lift (`80.0 mm`) & Center-of-Mass moment arm |
| **3.5** | Day 3 `2:10–2:45` | 2D Engineering Drawings & Technical Docs | Hands-On | Third-angle ortho + section + detail views, datum dimensions, H7 tolerances, exploded sheet + balloons + title block |
| **3.6** | Day 3 `2:45–3:00` | Release Package & Follow-Up Workshop Bridge | Release | Automated BOM (`.csv`), clean `Release_v1.0/` (`.step` + `.pdf`), bridge to 3D Printing & Sheet Metal workshops |

### 4.3 EE & CE Real-Life Project Competency Mapping
| Real EE/CE Student Project Scenario | Direct Workshop Skill Transfer |
|---|---|
| ESP32 / Raspberry Pi / LoRa Field Sensor Box | Day 1: COTS PCB envelope, USB-C cutout, standoffs, stepped lip, snap-fits, brass inserts, OLED bezel |
| Rover / Autonomous Robot Drivetrain & Wheel Pod | Day 2: NEMA/DC motor pilot mount, involute spur gears, 608ZZ bearing race isolation, split clamping hub |
| Senior Capstone Test Bench / Sensor Rig / CNC Frame | Day 2: 2020/4040 T-slot extrusion plugin, M5 T-nuts, mitered steel weldments, shear locating shoulders, cut lists |
| Pick-and-Place Arm / Automated Lab Pipetter / Gimbal | Day 3: Master kinematic skeleton, closed-loop 4-bar linkage, lightweighted truss links, COM torque audit |
| Sending Parts to Local Machine Shop / Vendor / Grader | Day 3: Third-angle 2D drawings, datum dimensioning, ISO fit callouts, exploded BOM, STEP + PDF release pack |

---

## 5. Exhaustive SolidCraft Tools, Commands, Menus, Options & Features Reference

This section serves as the **complete verbose technical reference** for instructors, TAs, and students—listing every SolidCraft UI ribbon path, keyboard shortcut, internal command ID, dialog option/parameter, engineering purpose, and common student trap across all three days.

### 5.1 Workspace Architecture, Navigation, Timeline & Global Parameters

| UI Tool Name | Ribbon Path | Shortcut | Command ID | Key Options & Fields | Engineering Purpose & Classroom Notes | Days |
|---|---|---|---|---|---|---|
| **3D Viewport Orbit / Pan / Zoom** | Viewport Mouse | MMB Drag / Shift+MMB / Scroll | `view.*` | Standard views: `iso`, `home`, `front`, `back`, `top`, `bottom`, `left`, `right`, `fit` | Fast 3-button mouse navigation; Z-axis is always UP; units default to `mm`. | 1–3 |
| **Change Parameters** | `SOLID > MODIFY > Change Parameters` | — | `parameters.add`, `parameters.change`, `parameters.list` | `name`, `expression` (supports units & math: `"L/2 - wall - 6 mm"`, `"30 deg"`), `unit` (`""` for unitless counts) | Single source of truth driving enclosure size, clearances, gear center distances, and link lengths. Plain numbers never auto-update; expressions always do. | 1–3 |
| **Timeline Rollback / Edit Feature** | Bottom Timeline Bar | Right-click → Edit | `timeline.edit`, `timeline.roll_to`, `timeline.compute_all`, `timeline.delete` | `feature` (name or ID), `set: {...}` | Parametric history-based editing: roll back before a shell to add an outer fillet, or edit any earlier feature in place without rebuilding. Name every feature clearly! | 1–3 |
| **Browser Show/Hide & Isolate** | Left Browser Tree | Eye icon | `browser.visibility`, `browser.find` | `items`, `visible: true/false`, `isolate`, `folder` (`bodies`, `sketches`, `joints`, `origin`) | Essential for toggling COTS internals on/off while working inside shells and inspecting mating features. | 1–3 |
| **Appearance** | `SOLID > MODIFY > Appearance` | `A` | `appearance.assign` | `bodies` or `faces`, `color` (hex), `opacity` (`0.0–1.0`; <1 makes parts see-through to inspect internal fit!), `pbr` (`metallic`, `roughness`, `dielectric_ior`) | Distinguishes custom parts visually (`Lower_Chassis` vs. `Upper_Shell` vs. `Service_Bezel`) and lets students make shells ghosted (`opacity: 0.4`) around COTS electronics. | 1–3 |
| **Physical Material** | `SOLID > MODIFY > Physical Material` | — | `material.assign` | `bodies`, material preset (ABS, Aluminum 6061, Steel, Brass) | Drives accurate density for Day 3's **Center of Mass** and **Mass Properties** shoulder-torque audit. | 1–3 |
| **Save / Export** | `File` menu / `INSERT > FILES` | `Ctrl+S` | `file.save`, `file.export`, `file.save_mesh` | `.sc` (native parametric), `.step` (universal CAD interchange), `.3mf`/`.stl` (3D print with `lay_on_print_faces`), `.urdf` (robot simulators!) | Always save `.sc` for editing; export `.step` for vendor/instructor release packages. | 1–3 |

---

### 5.2 2D Sketching, Geometric Constraints & Parametric Dimensions (`SKETCH`)

> **Critical Plane Coordinate Reference Taught on Day 1:**  
> - **`XY` Plane:** Sketch `+x = World +X`, Sketch `+y = World +Y`, Normal (`+distance`) = `+Z`.  
> - **`XZ` Plane:** Sketch `+x = World +X`, Sketch `+y = World -Z`, Normal (`+distance`) = `+Y`. *(Teach students explicitly that moving UP in `+Z` on an `XZ` sketch uses negative sketch `y`!)*  
> - **`YZ` Plane:** Sketch `+x = World +Y`, Sketch `+y = World +Z`, Normal (`+distance`) = `+X`.

| UI Tool Name | Ribbon Path | Shortcut | Command ID | Key Options & Fields | Engineering Purpose & Student Traps | Days |
|---|---|---|---|---|---|---|
| **Create Sketch** | `SOLID > CREATE > Create Sketch` | — | `sketch.create` | `plane` (`XY`/`XZ`/`YZ`, planar face, or construction plane), `offset` (expression), `flip`, `name` | Always prefer origin/offset planes over volatile body faces when building robust parametric models. | 1–3 |
| **Finish / Cancel Sketch** | `SKETCH > FINISH SKETCH` | — | `sketch.finish`, `sketch.cancel`, `sketch.solve` | Checks `dof` (degrees of freedom) and closed profile count | **Workshop Rule:** Never click Finish Sketch until `dof = 0` (fully constrained black geometry) on every functional feature! | 1–3 |
| **Line** | `SKETCH > CREATE > Line` | `L` | `sketch.line` | `points`, `closed: true/false`, `construction: true/false`, `infer: true` | Used for tapered cantilever snap-fit profile (Day 1), structural frame skeletons (Day 2), Master Kinematic Sketch & gripper jaws (Day 3). | 1–3 |
| **Center Rectangle** | `SKETCH > CREATE > Center Rectangle` | — | `sketch.rectangle.center` | `center`, `corner`, `equal` (square), `rotatable` | Always center symmetrical enclosures on `[0, 0]` so `XZ`/`YZ` origin planes work directly for Mirror and Pattern features. | 1, 2 |
| **2-Point Rectangle** | `SKETCH > CREATE > 2-Point Rectangle` | `R` | `sketch.rectangle.two_point` | `p0`, `p1`, `equal` | Quick pocket/flange profiles when anchored to an existing corner. | 1–3 |
| **Rounded Rectangle** | `SKETCH > CREATE > Rounded Rectangle` | — | `sketch.rectangle.rounded` | `p0`, `p1`, `radius` | Used for `Service_Bezel` recessed pocket, bezel outer/inner flanges, and OLED display viewing window (Day 1). | 1 |
| **Center Diameter Circle** | `SKETCH > CREATE > Center Diameter Circle` | `C` | `sketch.circle.center` | `center`, `diameter` or `radius` | Used for brass insert bosses, screw bosses, bearing pockets, and pivot holes. Concentric circles automatically form a ring profile when extruded! | 1–3 |
| **Overall Slot** | `SKETCH > CREATE > Overall Slot` | — | `sketch.slot.overall` | `p0`, `p1` (overall ends), `width` | Used for Day 1's **USB-C port cutout**, **cable-boot recess**, and **Exact-Constraint Alignment Slot** (`4.25 × 6.5 mm`). Remember to lock 3 remaining DOF (`a1.center` X/Y and `a2.center` Y)! | 1 |
| **Center to Center Slot** | `SKETCH > CREATE > Center to Center Slot` | — | `sketch.slot.center_to_center` | `p0`, `p1` (arc centers), `width` | Used for Day 3's **Parallelogram Arm Links** (`160 mm` center-to-center exact!) and rounded neutral-axis **lightweighting truss pockets**. | 3 |
| **Point** | `SKETCH > CREATE > Point` | — | `sketch.point` | `point: [x, y]` | Drives `solid.hole` patterns, `techsquid-extrusions` 2020 rail centers, and M5 T-nut placement points. | 1, 2 |
| **Normal / Construction** | `SKETCH > CREATE > Normal/Construction` | `X` | `sketch.construction` | Toggles selected curves between solid profile and dashed reference | Used for `Master_Kinematic_Sketch` (Day 3) and symmetry centerlines so reference geometry does not split extrude regions. | 1–3 |
| **Sketch Dimension** | `SKETCH > CREATE > Sketch Dimension` | `D` | `sketch.dimension` | `entities`, `type` (`horizontal`, `vertical`, `aligned`, `diameter`, `radius`, `angle`), `value` (expression) | Distances are unsigned—draw geometry on the right side first, then dimension using global parameters (`"L/2 - wall - 6 mm"`). | 1–3 |
| **Geometric Constraints** | `SKETCH > CONSTRAINTS` | — | `sketch.constraint.*` | `horizontal`, `vertical`, `coincident`, `concentric`, `equal`, `parallel`, `perpendicular`, `tangent`, `midpoint`, `collinear`, `symmetry`, `fix` | **Rule:** Apply geometric constraints *before* numeric dimensions to avoid over-constraining conflicts (`neither entity can move to satisfy it`). | 1–3 |
| **Project / Intersect** | `SKETCH > REFERENCE > Project` | `P` | `sketch.project`, `sketch.intersect` | Projects edges/faces of COTS STEP parts or parent components into active sketch | Core **Top-Down Design** tool: project USB-C port silhouette or Master Sketch pivot points so child parts update automatically. | 1–3 |
| **Offset / Trim / Sketch Fillet** | `SKETCH > MODIFY` | `O` / `T` | `sketch.offset`, `sketch.trim`, `sketch.fillet`, `sketch.mirror` | `distance`, `radius`, `point` | Clean 2D profile cleanup; prefer 3D `solid.fillet` over `sketch.fillet` for structural body corners so features stay editable in the timeline. | 1–3 |

---

### 5.3 3D Solid Modeling, Modifiers & Construction Geometry (`SOLID`)

| UI Tool Name | Ribbon Path | Shortcut | Command ID | Key Options & Fields | Engineering Purpose & Critical Order Rules | Days |
|---|---|---|---|---|---|---|
| **Extrude** | `SOLID > CREATE > Extrude` | `E` | `solid.extrude` | `sketch`, `profiles`, `distance` (expression), `direction` (`positive`, `negative`, `symmetric` — **note: `symmetric` distance is TOTAL span across both sides!**), `operation` (`new`, `join`, `cut`, `intersect`), `through_all`, `to`/`from`, `targets`, `body_name`, `name` | Primary 2D→3D feature across all 3 days. Always specify `targets` on cuts inside multi-body assemblies so a cut never accidentally slices COTS electronics! | 1–3 |
| **Box / Cylinder** | `SOLID > CREATE > Box` / `Cylinder` | — | `solid.box`, `solid.cylinder` | Box: `length`, `width`, `height`, `corner` or `center`. Cylinder: `diameter`/`radius`, `height`, `base` (bottom center), `axis`, `operation`, `targets` | Fast parametric primitives for COTS envelopes, locating pins, bearing bores, spacer sleeves, and clevis bosses without sketch overhead. | 1–3 |
| **Hole** | `SOLID > CREATE > Hole` | `H` | `solid.hole` | `position` (expression) or `sketch`, `direction`, `diameter`, `depth` (default through-all), `type` (`simple`, `drilled`, `counterbore`, `countersink`), `clearance` (`"M3"`, `"M5"`), `cb_diameter`, `cb_depth`, `cs_diameter`, `cs_angle`, `head` (`"ISO 4762"`, `"ISO 7380-1"`, `"ISO 10642"`), `references` | Creates standardized clearance, counterbored, and blind heat-set insert holes in one feature; automatically recognized by `inspect.holes` and 2D Hole Callouts! | 1–3 |
| **Thread** | `SOLID > CREATE > Thread` | — | `solid.thread` | `face`, `designation`, `class`, `modeled: true/false`, `extent` | Cosmetic threads rebuild fast and populate 2D drawing callouts; modeled threads are reserved for 3D-printed coarse threads. | 2 |
| **Fillet** | `SOLID > MODIFY > Fillet` | `F` | `solid.fillet` | `edges` (edge midpoints; 1 pick grabs entire tangent chain!), `radius` (expression), `body` | **Fillet-Before-Shell Rule:** Always apply outer vertical (`R = 6 mm`) & bottom/top ergonomic (`R = 2 mm`) fillets *before* shelling so inner walls maintain uniform thickness. Also used for **snap-fit root stress relief** (`R = 0.8 mm`). | 1–3 |
| **Chamfer** | `SOLID > MODIFY > Chamfer` | — | `solid.chamfer` | `edges`, `distance` (45° equal) or two distances / distance+angle, `body` | Used for **0.6 mm shadow-line parting seams**, **0.5 mm brass insert lead-in chamfers**, **alignment pin lead-ins**, and **beveled OLED/button service bezels**. | 1–3 |
| **Shell** | `SOLID > MODIFY > Shell` | — | `solid.shell` | `faces` (faces to open/remove), `thickness` (`"wall"`), `body` | Hollows `Lower_Chassis` (top face removed) and `Upper_Shell` (bottom face removed) to uniform `2.5 mm` wall thickness in one parametric step. | 1 |
| **Rectangular Pattern** | `SOLID > CREATE > Rectangular Pattern` | — | `solid.pattern.rectangular` | `features` or `bodies`, `dir1`/`count1`/`spacing1`, `dir2`/`count2`/`spacing2`, `skip` | Patterns Day 1's corner insert boss + blind bore + lead-in chamfer (`2×2` driven by `L - 2*wall - 12 mm`) and Upper Shell counterbored screw bosses. | 1–3 |
| **Circular Pattern** | `SOLID > CREATE > Circular Pattern` | — | `solid.pattern.circular` | `features` or `bodies`, `axis`, `count`, `angle` (default `360°`) | Used for bolt circles (`Base_Plate` 4× M5 mounting holes on `PCD 92 mm`, motor flanges, hub bolt patterns). | 2, 3 |
| **Mirror** | `SOLID > CREATE > Mirror` | — | `solid.mirror` | `features` or `bodies`, `plane` (`XY`, `XZ`, `YZ`, construction plane), `combine: true/false` | Mirrors Day 1's tapered cantilever snap-fit latch + root fillet across `XZ` (`combine: true`) and Day 3's symmetric gripper features. | 1, 3 |
| **Rib / Web** | `SOLID > CREATE > Rib` / `Web` | — | `solid.rib`, `solid.web` | `sketch`, `curves` (open curves), `thickness`, `depth`, `direction`, `symmetric` | Stiffens thin-walled plastic enclosures and lightweighted robotic arm links along bending axes with minimal mass penalty. | 1, 3 |
| **Combine / Split Body** | `SOLID > MODIFY > Combine` / `Split Body` | — | `solid.combine`, `solid.split_body` | Boolean `join`/`cut`/`intersect` or splitting one master solid along a parting plane | Classic technique for split gearboxes (Day 2) and multi-part enclosures sharing an identical outer loft. | 1, 2 |
| **Construction Planes & Axes** | `SOLID > CONSTRUCT` | — | `construct.plane.offset`, `construct.plane.midplane`, `construct.plane.at_angle`, `construct.axis.through_cylinder` | `offset`, `angle`, reference faces/planes/cylinders | Creates stable parametric datum references (`H_bot`, `Z_shaft`, midplanes) immune to topological face-renaming errors. | 1–3 |

---

### 5.4 Plastic Enclosure Feature Suite (`PLASTIC`)

| UI Tool Name | Ribbon Path | Command ID | Key Options & Fields | Engineering Purpose & Day 1 Implementation | Days |
|---|---|---|---|---|---|
| **Manage Plastic Rules** | `PLASTIC > SETUP > Manage Plastic Rules` | `plastic.manage_rules`, `plastic.assign_rule` | `name`, `material` (`ABS`), `thickness` (`wall`), `clearance` (`clearance`), `reveal_height` (`reveal`), `draft` | Centralizes enclosure design standards (`Field_Enclosure_ABS`) so all plastic features inherit consistent wall thickness and clearances automatically. | 1 |
| **Lip (Lip & Groove)** | `PLASTIC > CREATE > Lip` | `plastic.lip` | `face` (rim face of shelled body), `width` (`"wall/2"`), `height` (`"lip_h"`), `type` (`"lip"` or `"groove"`), `gap` (`"clearance"`), `side` (`"inside"` or `"outside"`), `body` | Automatically sweeps a continuous stepped perimeter **lip** on `Lower_Chassis` and a clearance-offset mating **groove** on `Upper_Shell` around all curved corners—preventing shell-to-shell shear slip and blocking dust/light ingress! | 1 |
| **Boss** | `PLASTIC > CREATE > Boss` | `plastic.boss` | `position`, `diameter`, `height`, `hole_diameter`, `hole_depth`, `draft`, `fillet` (root radius), `ribs`, `rib_thickness`, `rib_length`, `body` | Creates complete PCB standoff bosses (`OD = 6.0`, `ID = 2.6`, `H = 4.0`, `R0.6` root fillet) in a single feature instead of 4 separate sketch/extrude/hole/fillet operations. | 1 |
| **Snap Fit** | `PLASTIC > CREATE > Snap Fit` | `plastic.snap_fit` | `position`, `direction`, `hook`, `length`, `thickness`, `width`, `catch_depth`, `catch_length`, `base_height` | One-click constant-section cantilever latch; taught alongside our custom **50%-tapered constant-stress cantilever sketch-extrude** so students know both the automated tool and how to engineer custom tapered beams from a snap-fit calculator! | 1 |
| **Rest** | `PLASTIC > CREATE > Rest` | `plastic.rest` | `position`, `width`, `length`, `height`, `draft`, `thickness` | Creates flat internal landing pads/cradles on contoured or drafted enclosure floors for batteries, switches, and PCBs. | 1 |

---

### 5.5 Built-In Generators, Standard Parts, Weldments & Installed Plugins

| UI Tool / Plugin | Ribbon / Menu Path | Command ID | Key Options & Fields | Engineering Purpose | Days |
|---|---|---|---|---|---|
| **Insert STEP** | `SOLID > INSERT > Insert STEP` | `file.insert_step` | `path` (keeps live external file link by default) | Imports COTS STEP files from McMaster-Carr / TraceParts / GrabCAD without hand-modeling bought hardware. | 1, 2 |
| **Insert PCB (Gerber)** | `SOLID > INSERT > Insert PCB` | `file.insert_gerber` | Gerber folder/file import | Directly bridges EE KiCad/Altium PCB layouts into SolidCraft enclosures! | 1 (Demo) |
| **Insert Fastener / Standard Parts** | `SOLID > INSERT > Insert Fastener` | `parts.insert` / `parts.fastener`, `parts.resize` | `family` (`socket_head_cap_screw`, `button_head_cap_screw`, `countersunk_socket_screw`, `hex_nut`, `washer`, `dowel_pin`, `bearing`, `shoulder_screw`), `size` (`M3`, `M5`, `608`, `625`), `length`, `point`, `direction`, `auto_length` | Inserts exact ISO 4762 SHCS bolts (Days 1–2) and ISO 15 `608ZZ` ball bearings (Day 2) with standardized metadata for automated BOMs. | 1, 2 |
| **Insert Gear / Edit Gear** | `SOLID > INSERT > Insert Gear` | `gear.insert`, `gear.edit` | `module`, `teeth`, `pressure_angle` (`20°`), `face_width`, `backlash`, `profile_shift`, `bore_diameter`, `internal`, `helix_angle` | Generates exact involute spur gears for Day 2 (`16T` & `40T`, $m=1.5$) and Day 3 (`16T:16T` gripper gears) in seconds; editable in place without rebuilding joints! | 2, 3 |
| **Frame Member (Weldments)** | `WELDMENTS > CREATE > Frame Member` | `frame.member`, `frame.profile.list` | `sketch` (2D/3D wireframe), `profile` (`rect_tube`, `round_tube`, `channel`, `i_beam`, `angle`, `bar`, or standard steel sizes like `SHS`, `RHS`, `PFC`, `RSC`), `corner` (`mitre`, `butt`, `auto`), `coped`, `gap` | Converts a 4-line wireframe skeleton into a mitered `20×20×2 mm` steel support frame (Day 2) with automatic cut-list bodies. | 2 |
| **Trim/Extend, Gusset & End Cap** | `WELDMENTS > CREATE / MODIFY` | `frame.trim`, `frame.gusset`, `frame.end_cap`, `frame.end_plate`, `frame.rotate_member` | Target faces/members, gusset `leg1`/`leg2`/`thickness`, end-cap `thickness`/`offset` | Finishes structural steel weldment corners, stiffening gussets, and closed tube ends. | 2 |
| **Extrusions Plugin (2020–4040 T-Slot & T-Nuts)** | `Plugins > Extrusions` | `techsquid-extrusions.make-extrusion`, `techsquid-extrusions.make-t-nut` | Extrusion: `slot` (`T-slot`/`V-slot`), `size` (`2020`–`4040`), `length`, `end_taps`, `holes`. T-Nut: `type` (`Pre-assembly HNTT5` / `Post-assembly HNTP5`), `size` (`M5`), `along` | Drops exact MISUMI 2020 T-slot rails & M5 T-nuts directly onto sketch points with automatic component reuse for BOM cut lists! | 2 |
| **Hex Nuts Plugin** | `Plugins > Hex nuts` | `techsquid-nuts.make-nut` | `size` (`M1.6`–`M24`), `create` (`Nut only`, `Nut and pocket`, `Pocket only`), `pocket_adjust` (`0.2 mm` print clearance) | Generates ISO 4032 hex nuts and printable captive hex nut traps in one click. | 2 |

---

### 5.6 Top-Down Assemblies, Joints, Closed Loops & Motion Simulation (`SOLID > ASSEMBLE`)

| UI Tool Name | Ribbon Path | Shortcut | Command ID | Key Options & Fields | Engineering Purpose | Days |
|---|---|---|---|---|---|---|
| **New Component / Activate** | `SOLID > ASSEMBLE > New Component` | — | `component.create`, `component.activate`, `component.move_bodies` | `name`, `parent`, `activate: true/false` | Organizes every physical part (`Lower_Chassis`, `Upper_Shell`, `Service_Bezel`, `Gearbox_Lower`, `Primary_Arm_Link`) into its own BOM-tracked, movable component. | 1–3 |
| **Ground Occurrence** | Browser Right-Click → Ground | — | `occurrence.ground` | `occurrence` (`Name:1`), `grounded: true/false` | Locks the stationary base (`COTS_Internals:1`, `Support_Frame:1`, `Base_Plate:1`) to world space so kinematic chains have a fixed reference. | 1–3 |
| **Joint / As-Built Joint** | `SOLID > ASSEMBLE > Joint` / `As-Built Joint` | `J` | `joint.create`, `joint.as_built` | `type` (`rigid`, `revolute`, `slider`, `cylindrical`, `pin_slot`, `planar`, `ball`), `a`, `b`, `at` (`point`, `z` axis), `limits: [[min, max]]`, `flip` | `As-Built Joint` links parts modeled top-down in place without jumping! Supports **closed 4-bar parallelogram loops** (`Wrist_Parallel_Rev`) automatically. | 2, 3 |
| **Rigid Group** | `SOLID > ASSEMBLE > Rigid Group` | — | `joint.rigid_group` | `occurrences: [...]` | Locks moving sub-assemblies together (e.g., `Output_Gear_40T` + `Output_Shaft_Assembly` + `Hub_Clamp_Bolt`; `Grip_Gear_L` + `Grip_Jaw_L`). | 2, 3 |
| **Gear / Motion Link** | `SOLID > ASSEMBLE > Gear` / `Motion Link` | — | `joint.gear`, `joint.motion_link`, `joint.rack_pinion`, `joint.screw`, `joint.cam` | `a`, `b`, `ra`, `rb` (pitch radii or expression `"m*z1/2"`), `internal`, `ratio`, `offset` | Enforces exact meshing kinematics: Day 2 (`ra=12, rb=30` → `-0.4` reduction) and Day 3 (`ra=12, rb=12` → `-1.0` opposing jaws). | 2, 3 |
| **Drive Joints / Motion Study / Trace** | `SOLID > ASSEMBLE > Drive Joints` / `Motion Study` | — | `joint.drive`, `joint.list`, `joint.find_limits`, `motion.study`, `motion.interference`, `motion.trace` | `joint`, `value` (deg/mm), `steps`, `keys` | Tests full workspace motion, confirms `conflicts: []`, verifies wrist lift & parallelism, and sweeps for dynamic collisions. | 2, 3 |
| **Exploded View** | `SOLID > ASSEMBLE > Exploded View` | — | `explode.create`, `explode.show` | `name`, `scale` (auto) or explicit `moves: [{occurrence, translate}]` | Produces non-destructive exploded assembly views for LEGO instructions, assembly SOPs, and Day 3 2D ballooned assembly sheets. | 1, 3 |

---

### 5.7 Automated Engineering Audits & Physical Validation (`SOLID > INSPECT`)

| UI Tool Name | Ribbon Path | Shortcut | Command ID | Key Options & Fields | Engineering Purpose & Pass Criteria | Days |
|---|---|---|---|---|---|---|
| **Section Analysis** | `SOLID > INSPECT > Section Analysis` | — | `inspect.section`, `inspect.section.save` | `plane` (`XY`/`XZ`/`YZ`), `at` / `offset`, `flip`, `hatch: true`, `slice`, `save`, `clear: true` | Slices the assembly live with color-coded cross-hatching to visually inspect port alignment, snap engagement, brass insert melt pockets, bearing race isolation, and shear shoulders. | 1–3 |
| **Interference Detection** | `SOLID > INSPECT > Interference` | — | `inspect.interference` | `bodies`, `against`, `exclude_pairs: [[a, b, "reason"]]`, `skip_within` | **Mandatory Release Gate:** Visually inspecting screenshots never catches 0.2 mm overlaps! Pass criterion: `0` unintended overlaps (intended thread engagements explicitly declared). | 1–3 |
| **Clearance & Hole Inspection** | `SOLID > INSPECT` | — | `inspect.clearance`, `inspect.holes`, `inspect.hole_stacks` | `clearance` (minimum gap threshold, mm), `body` | Flags parts closer than real manufacturing tolerances (e.g., `< 0.2 mm`) and audits every hole's exact diameter, axis, and depth. | 1–3 |
| **Socket Reach (Tool Access)** | `SOLID > INSPECT > Socket Reach` | — | `inspect.socket_reach` | `edge` (circular fastener/hole rim), `diameter` (hex-key/socket OD), `length` | Verifies that a real human with a hex key or screwdriver can physically reach every screw head without hitting an overhanging wall or flange! | 1, 2 |
| **Thickness Analysis** | `SKETCH / SOLID > INSPECT > Thickness Analysis` | — | `inspect.thickness`, `inspect.analysis { off: true }` | `min` (e.g., `"1.0 mm"`), `max`, `method` (`ray` or `ball`) | Maps thin-wall risk areas across plastic shells and lightweighted links. Remember to clear (`inspect.analysis { off: true }`) before presentation renders! | 1, 3 |
| **Measure** | `SOLID > INSPECT > Measure` | `I` | `inspect.measure` | `bodies` or `items` (faces/edges/circles/slots) | Reads exact center-to-center gear distance (`42.000 mm`), bounding boxes, face counts, and volumes. | 1–3 |
| **Center of Mass & Mass Properties** | `SKETCH > INSPECT > Center of Mass` | — | `inspect.center_of_mass`, `assembly.mass_properties`, `assembly.stability` | Per-occurrence mass, world COM `[x, y, z]`, inertia tensor, tip-over support polygon `contacts` | Quantifies Day 3's shoulder torque savings from mounting the drive actuator at the base turret instead of out on the wrist! | 3 |
| **Bill of Materials (BOM)** | `SOLID > INSPECT > Bill of Materials` | — | `assembly.bom`, `assembly.bom.renumber` | `levels` (`flat`, `top`, `all`), `mass: true`, `path` (`.csv` or `.json`), `format` | Auto-generates itemized parts lists separating custom fabricated parts from COTS fasteners, bearings, gears, and extrusion cut lengths. | 1–3 |

---

### 5.8 2D Engineering Drawings & Technical Release Packages (`DRAWING`)

| UI Tool Name | Ribbon Path | Command ID | Key Options & Fields | Engineering Standard & Classroom Rules | Days |
|---|---|---|---|---|---|
| **Base / Projected Views** | `DRAWING LAYOUT > VIEWS > Base View` | `drawing.view.*` | Projection standard: **Third-Angle** (US/Pakistani academic standard; explain First-Angle ISO symbol contrast!), scale (`1:1`, `1:2`), minimum necessary views (Front, Top, Right + 1 Isometric) | Never clutter a sheet with redundant views; orient the Front view to show the part's primary functional silhouette. | 3 |
| **Section & Detail Views** | `DRAWING LAYOUT > VIEWS > Section View` / `Detail View` | `drawing.view.section`, `drawing.view.detail` | Cutting line (`full`, `half`, `offset`, `aligned`), scale callout (e.g., `DETAIL A (SCALE 2:1)`) | Exposes hidden internal shoulders, bearing pockets, heat-set insert depths, and stepped lips cleanly without hidden-line soup. | 3 |
| **Datum / Baseline / Chain Dimensions** | `DRAWING ANNOTATE > MEASURE` | `drawing.dimension.add` | `linear`, `radial`, `diameter`, `angle`, `baseline`, `ordinate`, `chain`, `tolerance` (`plus_minus`, `limits`, `fit: "H7"`) | **Dimension by Design Intent:** Dimension critical features from a shared **Datum** (Baseline/Ordinate) to prevent chain-dimensioning tolerance stack-up; never duplicate a dimension across two views! | 3 |
| **GD&T Datum & Feature Control Frame** | `DRAWING ANNOTATE > GD&T` | `drawing.datum`, `drawing.gdt.frame.add` | `characteristic` (`flatness`, `perpendicularity`, `position`, `concentricity`, `parallelism`), `tolerance_mm`, `datums: ["A", "B"]` | Introduces functional geometric tolerancing for bearing bores (`concentricity`) and mating gearbox split faces (`flatness`). | 3 |
| **Hole Callouts, Center Marks & Notes** | `DRAWING ANNOTATE > MEASURE / SYMBOLS / NOTES` | `drawing.centre_mark`, `drawing.centre_line`, `drawing.note`, `drawing.leader` | Standard hole syntax (e.g., `4× Ø3.4 THRU, C'BORE Ø6.2 × 3.4 DEEP`), chamfer notes | Ensures machinists & vendors can read every fastener prep unambiguously. | 3 |
| **Parts List (BOM) & Auto Balloons** | `DRAWING PARTS > ASSEMBLY` | `drawing.parts_list`, `drawing.balloon`, `drawing.balloon.auto` | Linked item numbers, part number, description, material, quantity; attached to Exploded Assembly pictorial view | Links every numbered balloon directly to the automated BOM table on the assembly sheet. | 3 |
| **Title Block, Revision Table & Check Drawing** | `DRAWING PARTS / REVIEW` | `drawing.revision`, `drawing.check`, `drawing.export`, `drawing.print` | Pre-formatted A4/A3 template (Part Name, Material, Units `mm`, Scale, Projection Symbol, General Tolerance `±0.2 mm`, Author, Rev); vector `.pdf` export (`PrintScaling None`) | Run `Check Drawing` before issuing the final `Release_v1.0/` folder (`STEP` + `PDF` drawings + `CSV` BOM). | 3 |

---

## 6. Project Management Controls: Pre-Workshop Provisioning, Risk Register & Acceptance Criteria

### 6.1 Pre-Workshop Digital Starter Pack (`Habib_CAD_Workshop_StarterPack.zip`)
Distributed to all students via LMS/USB **48 hours before Day 1**:
1. **`00_Setup/`:** SolidCraft installer hashes (Win/macOS/Linux), `Preferences_mm_Checklist.pdf`, pre-installed plugin archive (`techsquid-extrusions`, `techsquid-nuts`).
2. **`01_Day1_COTS/`:** `PCB_50x30mm.step`, `USB_C_Port.step`, `Tactile_Switch.step`, `OLED_096.step`, `LiPo_Battery.step`, `M3_Brass_Insert.step`, `Day1_Lego_Build_Guide.md` (+ `images/day1/`).
3. **`02_Day2_COTS/`:** `NEMA17_Stepper.step`, `T_Slot_2020_Gusset.step`, `Retaining_Ring_8mm.step`, `ISO_286_Fit_QuickChart.pdf`, `SnapFit_Calculator_Offline.html`.
4. **`03_Day3_Templates/`:** `Habib_A4_ThirdAngle_TitleBlock.sctpl` (pre-filled with `mm`, Third-Angle symbol, general tolerance `±0.2 mm`, Revision `A`).
5. **`99_Rescue_Checkpoints/`:** Verified fallback save states (`Day1_Chassis_Done.sc`, `Day1_Complete.sc`, `Day2_Gearbox_Done.sc`, `Day3_MasterSketch_Done.sc`) so any student who falls behind after a break jumps straight into assembly and engineering audits without losing the rest of the day.

### 6.2 Classroom & Technical Risk Register

| Risk ID | Risk Description | Likelihood | Impact | Preventive Control | Live Classroom Mitigation |
|---|---|---|---|---|---|
| **R-01** | Students arrive without a 3-button mouse (using laptop trackpads) | High | High | Email mandatory mouse notice 72h & 24h prior; lab brings 10 spare USB mice | Loan spare USB mice immediately before `0:20` on Day 1. |
| **R-02** | Campus Wi-Fi fails during McMaster-Carr / GrabCAD STEP downloads | High | Medium | Pre-package 100% of STEP files & calculators inside offline Starter Pack ZIP | Demonstrate McMaster live on projector (2 min), then have class import from local ZIP. |
| **R-03** | Student breaks sketch constraints (`dof > 0`) or fillets after shelling and falls 15 min behind | High | Medium | Enforce `dof = 0` check before every `Finish Sketch`; teach Fillet-Before-Shell explicitly | Distribute `99_Rescue_Checkpoints/` file at each break so everyone runs the final 30-min audit. |
| **R-04** | Plugin version mismatch on Day 2 (`techsquid-extrusions` missing) | Medium | High | Include plugin verification script in Day 0 setup check; verify during Day 1 break | Fall back to SolidCraft's built-in `WELDMENTS > Frame Member` (zero plugins required) + pre-exported 2020 STEP rail from Starter Pack. |
| **R-05** | Modeling runs overtime and crowds out Assembly Audits / 2D Drawings | High | High | Strict timer per WBS block; **Protect Final 30 Minutes** rule | Trim optional exterior cosmetic chamfers/fillets rather than ever cutting Interference Detection, Section Analysis, or BOM/Drawings. |
| **R-06** | Unexplained gear-tooth overlap when inserting two meshing gears | Medium | Low | Teach exact half-tooth phase rule ($\Delta\theta = 180^\circ / z_2$) right before `Insert Gear` | Demonstrate `occurrence.move` rotation by `180/z2` deg (`4.5°` for 40T, `11.25°` for 16T) and re-run `inspect.interference` to see overlap drop to `0`. |

### 6.3 Quantitative Deliverable Acceptance Criteria & Competency Rubric

| Day | Mandatory Quantitative Acceptance Checks (Student Self-Audit) | Pass Gate |
|---|---|---|
| **Day 1** | 1. All 11 global parameters created; `Lower_Base_Sketch` & all feature sketches at `dof = 0`.<br>2. Stepped lip-and-groove clearance = `0.25 mm`; shadow-line chamfer = `0.6 mm × 45°`.<br>3. Snap-fit peak strain calculated $\varepsilon < 2.0\%$ with root fillet $R \ge 0.5\text{ mm}$.<br>4. Exact-constraint Pin A (round hole `Ø4.25`) + Pin B (slot `4.25 × 6.5`) present.<br>5. `inspect.interference` = **`0` overlaps**; `inspect.socket_reach` = **`clear: true`**; parametric test (`L = 112 mm`) rebuilds with `0` feature errors. | All 5 Pass |
| **Day 2** | 1. Spur gear center distance measured = `42.000 ± 0.01 mm` ($m=1.5, z_1=16, z_2=40$).<br>2. Bearing race isolation verified in Section Analysis (`Ø18` outer-race shoulder, `Ø12` inner-race spacer).<br>3. Hybrid frame built via `WELDMENTS` + 2020 T-slot extrusions with shear locating shoulders & backside compression brass inserts.<br>4. `joint.gear` verified: `Pinion_Rev +90°` drives `Output_Rev -36.0°`.<br>5. `inspect.interference` = **`0` unintended overlaps**; automated BOM includes extrusion cut lengths & fastener counts. | All 5 Pass |
| **Day 3** | 1. Single `Master_Kinematic_Sketch` drives `Primary_Arm_Link` & `Parallel_Arm_Link` (`L = 160 mm, h = 28 mm`).<br>2. Closed 4-bar parallelogram loop solves with `0` conflicts; `-30°` shoulder drive lifts wrist `80.0 ± 0.1 mm` at `0.0°` tilt.<br>3. 1:1 meshed gripper gears drive symmetrically (`+15° ↔ -15°`) with `0` interferences.<br>4. Center of Mass audited; 2D release folder contains Third-Angle ortho + section + ballooned exploded PDF + STEP + CSV BOM with `Check Drawing` clean. | All 4 Pass |

---

## 7. Follow-Up Workshop Bridge & Roadmap

This workshop intentionally focuses on **mechanical engineering CAD competency first**, establishing clean habits that feed directly into two specialized follow-up tracks at Habib University:
1. **Follow-Up Track A — *CAD for 3D Printing (Additive DFM)*:** Takes Day 1's Field Sensor Enclosure and Day 3's Robotic Arm into print-orientation optimization (`body.print_face` + `lay_on_print_faces`), `45°` overhang analysis (`inspect.overhang`), elephant-foot chamfers, teardrop horizontal holes, sequential bridging counterbores, layer-line bending anisotropy for snap-fits, and tolerance calibration coupons.
2. **Follow-Up Track B — *CAD for Sheet Metal & CNC Fabrication*:** Converts Day 2's Structural Frame & Gearbox brackets into SolidCraft's **`SHEET METAL`** workspace (`Flange`, `Tab`, `Hem`, `Jog`, `Corner Relief`, `Press-in Hardware`, `K-Factor` bend tables, and `Create Flat Pattern` DXF export for laser/waterjet cutting) plus `inspect.machinability` 3-axis CNC undercut & corner-radius checks.
