# Day 2 SEPM Engineering Specification & Verification Report
## Frame-Mounted Geared Drive / Actuator Module — Habib University EE & CE CAD Workshop

> **Document ID:** `J3D-HABIB-CAD-SEPM-D2-001`  
> **Version:** `1.1 (CAD-Verified + ECO-001 Tool-Access Verified)`  
> **Organization:** Jiddat3D × Habib University (EE & CE Competency-First Track)  
> **Module Duration:** 3 Contact Hours (`Modules 2.1 – 2.6`)  
> **Master CAD Deliverable:** [`models/Day2_Geared_Actuator_Module.sc`](models/Day2_Geared_Actuator_Module.sc) (`137` timeline features · `35` closed solid bodies)  
> **STEP AP214 Interchange Export:** [`models/Day2_Geared_Actuator_Module.step`](models/Day2_Geared_Actuator_Module.step)  
> **Companion Student Manual:** [`Day2_Lego_Build_Guide.md`](Day2_Lego_Build_Guide.md) ([PDF](Day2_Lego_Build_Guide.pdf))  
> **Companion Tutorial Video:** [`video/Day2_Geared_Actuator_Timeline_Tutorial.mp4`](video/Day2_Geared_Actuator_Timeline_Tutorial.mp4) ([Spec](Day2_Tutorial_Video_Spec.md))

---

## 1. Executive Charter & Competency Scope

Day 2 transitions EE and CE students from static electronics packaging (Day 1) into **rotating electro-mechanical drivetrains and structural machine frames**. Rather than manually sketching gear teeth, bearings, or aluminum extrusions, students learn to combine **built-in mechanical generators**, **structural weldments**, **installed T-slot extrusion plugins**, **ISO 286 engineering fits**, **load-path design**, and **kinematic gear simulation** into a single production-grade actuator module.

### Real-World EE & CE Capstone Transfer
- **Autonomous Rover / Mobile Robot Wheel-Pods:** NEMA-17 or BLDC motor pilot registration, involute spur reduction, dual 608ZZ bearing support, split-collar hub torque transmission.
- **Automated Lab Rigs & CNC/Sensor Gantries:** Hybrid mitered steel weldment base + MISUMI 2020 T-slot aluminum rails + drop-in M5 T-nuts + shear-locating mounting brackets.
- **Serviceable Split-Case Mechanisms:** Compression-loaded backside heat-set brass inserts and verified tool-access channels (`inspect.socket_reach`) so parts can actually be assembled with a real hex key.

### Visual Proof — Assembled, Open Drivetrain & Exploded Assembly

| Complete Assembled Actuator on Hybrid Frame | Open Split-Gearbox Drivetrain & Involute Mesh |
|---|---|
| ![Day 2 Assembled Actuator](images/day2/day2_01_assembled_iso.png) | ![Day 2 Open Gearbox Drivetrain](images/day2/day2_02_open_gearbox_drivetrain.png) |

| Non-Destructive Exploded View (`Day2_Actuator_Exploded` · 35 Bodies) |
|---|
| ![Day 2 Exploded Assembly](images/day2/day2_05_exploded_view.png) |

---

## 2. Software, Built-In Libraries & Plugin Provisioning Specification

Unlike Day 1 (base install only), Day 2 introduces **SolidCraft's plugin ecosystem** alongside built-in mechanical generators so students experience real industrial CAD extensibility.

### 2.1 Required Built-In Tools (Zero Extra Setup)
| Workspace / Tool | Ribbon Path | Command ID | Day 2 Engineering Role |
|---|---|---|---|
| **Weldments Frame Member** | `WELDMENTS > CREATE > Frame Member` | `frame.member` | Generates mitered `20 × 20 × 2.0 mm` SHS steel perimeter base from a single centerline sketch (`Frame_Skeleton_Sketch`). |
| **Spur Gear Generator** | `SOLID > INSERT > Insert Gear` | `gear.insert` | Generates exact `20°` involute flank geometry for the `16T` pinion and `40T` output gear (`m = 1.5 mm`, `0.15 mm` radial backlash). |
| **ISO Standard Parts** | `SOLID > INSERT > Insert Fastener` | `parts.insert` | Inserts ISO 15 `608` deep-groove ball bearings (`8×22×7 mm`), `ISO 4762 M3×16` SHCS (`×5`), and `ISO 4762 M5×10` SHCS (`×4`). |
| **Joints & Gear Motion Link** | `SOLID > ASSEMBLE > Joint / Motion Link` | `joint.create`, `joint.gear`, `joint.drive` | Chains `Pinion_Rev` and `Output_Rev` (`r_a = 12, r_b = 30, ratio = -0.4`) with `Rigid Group` coupling to the shaft & split hub. |
| **Engineering Inspection Suite** | `SOLID > INSPECT` | `inspect.interference`, `inspect.socket_reach`, `inspect.section`, `assembly.bom` | Runs quantitative clash, tool-access, cutaway, mass, and automated BOM audits. |

### 2.2 Required Installed Plugin (Pre-Flight Mandatory!)
| Plugin ID | Name & Version | Commands Used | Parameters Used on Day 2 |
|---|---|---|---|
| `techsquid-extrusions` | **Extrusions** (`v0.1.0`) | `techsquid-extrusions.make-extrusion` | `slot: "T-slot"`, `size: "2020"`, `length: 160 mm`, `end_taps: "None"` (placed on `TSlot_Rail_Centers` sketch points at `Y = ±36, Z = 30`). |
| `techsquid-extrusions` | **Extrusions** (`v0.1.0`) | `techsquid-extrusions.make-t-nut` | `type: "HNTP5-5"` (post-assembly M5 drop-in T-nut for 6 mm slot), placed on `TNut_Positions` sketch points at `(12, ±36)` & `(38, ±36), Z = 40`. |

> **Pre-Workshop Lab Provisioning Check (T-24 Hours):**  
> Run `Plugins Manager → Verify techsquid-extrusions v0.1.0 = Enabled` on every lab PC. Stage offline `.step` fallbacks (`2020_Rail_160mm.step`, `MISUMI_HNTP5-5.step`) inside `02_Day2_StarterPack/Offline_Fallback/` in case any student laptop lacks plugin permissions during class.

---

## 3. Work Breakdown Structure (WBS) & 3-Hour Classroom Pacing Runbook

| WBS | Time Block | Module Title | Format | Concrete Student Output / Gate |
|---|---|---|---|---|
| **2.1** | `0:00 – 0:15` | **Pen & Paper First: Drive Layout & Load Paths** | Offline | Paper block diagram showing NEMA-17 → `16T` → `40T` (`C = 42 mm`), dual 608ZZ bearings, force flow arrows into 2020 rails, and split-case parting plane (`Z = 78 mm`). |
| **2.2** | `0:15 – 0:45` | **Hybrid Structural Frame (`WELDMENTS` + Plugin)** | Guided | Mitered `20×20×2` steel base weldment + 2× `2020×160 mm` T-slot aluminum rails + 4× `HNTP5-5` M5 T-nuts (**Checkpoint: `Day2_Frame_Done.sc`**). |
| **2.3** | `0:45 – 1:25` | **COTS Motor, Involute Spur Gears & Bearings** | Hands-On | Grounded NEMA-17 (`Y = -21, Z = 78`), `16T` & `40T` meshed gears (`+4.5°` phased), dual `608ZZ` bearings, `Ø8 mm` shaft, `Ø12` brass inner-race spacers, cobalt-blue Split-Collar Clamping Hub. |
| **—** | `1:25 – 1:40` | ***Break + Center-Distance & Stack-Up Check*** | Break | TAs verify $C = 42.000\text{ mm}$ and bearing axial stack (`X = 4..46 mm`) before enclosing the gearbox. |
| **2.4** | `1:40 – 2:25` | **Split Gearbox, Load Paths & Backside Inserts** | Hands-On | `Gearbox_Lower` (integral `3 mm` locating shear shoulders, `Ø18` outer-race shoulders, `Ø22.05` `H7/k6` pockets, backside compression M3 brass inserts, ECO-001 `Ø6 mm` hex-key channels) + `Gearbox_Upper` + 4× M3×16 & 4× M5×10 SHCS (**Checkpoint: `Day2_Gearbox_Done.sc`**). |
| **2.5** | `2:25 – 2:45` | **Revolute Joints & `2.5 : 1` Gear Motion Link** | Hands-On | Rigid-group output assembly (`40T + Shaft/Hub + Clamp Bolt`), add `Pinion_Rev` & `Output_Rev`, link with `joint.gear (12, 30)`, drive `+90° → -36.0°`. |
| **2.6** | `2:45 – 3:00` | **Automated SEPM Audits & Exploded Release** | Audit | Run Interference (`0` unintended), Socket Reach (`clear: true` on all 9 bolts), 3 Hatched Section Audits, Automated 13-Row BOM & Exploded View. |

---

## 4. Complete Engineering Calculations & Mechanical Design Rules

### 4.1 Global Parametric Table (`Day2_Geared_Actuator_Module.sc`)
| Parameter | Value / Expression | Engineering Function |
|---|---|---|
| `m_gear` | `1.5 mm` | Standard metric involute spur gear module |
| `z1` | `16` | Input pinion tooth count (mounted on `Ø5 mm` NEMA-17 shaft) |
| `z2` | `40` | Output gear tooth count (mounted on `Ø8 mm` output shaft) |
| `C_dist` | `42 mm` | Exact shaft center distance: $m_{\text{gear}}(z_1 + z_2)/2 = 1.5(56)/2 = 42.000\text{ mm}$ |
| `Z_shaft` | `78 mm` | Horizontal split-case parting plane & common shaft centerline elevation |
| `b_gear` | `10 mm` | Uniform gear face width (`X ∈ [20, 30]`) |

### 4.2 Spur Gear Geometry & Torque Amplification Proof
- **Pitch Diameters:** $d_1 = m \cdot z_1 = 1.5 \times 16 = \mathbf{24.00\text{ mm}}$ ($r_1 = 12.0\text{ mm}$); $d_2 = m \cdot z_2 = 1.5 \times 40 = \mathbf{60.00\text{ mm}}$ ($r_2 = 30.0\text{ mm}$).
- **Addendum / Outside Diameters:** $d_{a1} = 24.0 + 3.0 = \mathbf{27.0\text{ mm}}$; $d_{a2} = 60.0 + 3.0 = \mathbf{63.0\text{ mm}}$.
- **Center Distance & Gear Ratio:**
  $$C = \frac{d_1 + d_2}{2} = \frac{24.0 + 60.0}{2} = \mathbf{42.000\text{ mm}}, \qquad i = \frac{z_2}{z_1} = \frac{40}{16} = \mathbf{2.500 : 1}$$
- **Tooth Phasing for Zero Initial Interference:** Angular pitch of the 40T gear is $\Delta\theta_2 = 360^\circ / 40 = 9.0^\circ$. Rotating `Output_Gear_40T` by half a pitch (**$+4.5^\circ$**) aligns a 40T tooth space dead-center on a 16T tooth along the line of centers (`Y = -21 ↔ +21`), leaving clean `0.15 mm` radial backlash!
- **Output Torque Estimate (NEMA-17 `0.45 N·m` holding, $\eta \approx 92\%$):**
  $$T_{\text{out}} = T_{\text{in}} \cdot i \cdot \eta = 0.45 \times 2.5 \times 0.92 \approx \mathbf{1.035\text{ N}\cdot\text{m}}$$

### 4.3 ISO 286 Engineering Fits & Bearing Race Isolation Proof
| Interface | Nominal Size | CAD Feature Size | ISO 286 Class | Engineering Purpose |
|---|---|---|---|---|
| **608ZZ Outer Race ↔ Housing Pocket** | `Ø22.00 mm` | `Ø22.05 mm` | Transition (`H7/k6` 3DP-tuned) | Stationary outer race seats firmly without radial play or crushing preload. |
| **Housing Axial Shoulder ↔ Outer Race** | `Ø18.00 mm` | `Ø18.00 mm` bore | Clearance to inner race/shield | Contacts **ONLY the outer race (`Ø18–22 mm`)**; shields & rotating inner race stay 100% free. |
| **Brass Shaft Spacers ↔ Inner Race** | `Ø8.00 mm` shaft | `ID 8.05 / OD 12.0 mm` | Clearance (`H8/g6`) | Contacts **ONLY the rotating inner race (`Ø8–12 mm`)**; traps `40T` gear axially (`X = 20..30 mm`) without touching outer race or shields. |
| **NEMA-17 Pilot Boss ↔ Gearbox Wall** | `Ø22.00 mm` | `Ø22.10 mm` | Close Clearance (`H8/f7`) | Concentrically locates motor shaft to `C = 42.000 mm` (`Screws Clamp; Geometry Locates`). |
| **Split-Collar Hub ↔ Output Shaft** | `Ø8.00 mm` | `Ø8.04 mm` + `1.6 mm` slot | Clamping Slip Fit | Slides on smoothly, then tightens uniformly $360^\circ$ around shaft via tangential M3×16 SHCS without marring steel shaft. |

### 4.4 Structural Load-Path Proofs (Hatched Cross-Sections)

| Audit #1: Bearing Race Isolation (`XZ · Y = +21.0 mm`) | Audit #2: Backside Inserts, Shear Shoulders & Hex-Key Channels (`YZ · X = +10.0 mm`) |
|---|---|
| ![Section Bearing Race Isolation](images/day2/day2_03_section_bearing_race_isolation.png) | ![Section Backside Inserts & Shear Shoulders](images/day2/day2_04_section_backside_inserts_and_shear_shoulders.png) |

| Audit #3: Involute Gear Mesh Midplane (`YZ · X = +25.0 mm`) |
|---|
| ![Section Gear Mesh Midplane](images/day2/day2_06_section_gear_mesh.png) |

---

## 5. Automated Bill of Materials (BOM) & Structural Cut List

Extracted directly from `assembly.bom` and `assembly.mass_properties` on `Day2_Geared_Actuator_Module.sc` (`13` BOM rows, `25` component occurrences, `35` closed solid bodies):

| Item | Part / Definition | Part Number / Spec | BOM Type | Qty | Est. Mass (g) | Engineering Function |
|---:|---|---|---|---:|---:|---|
| **1** | `Bearing_608_Front; Rear` | ISO 15 `608` (`8×22×7 mm`) | Standard | 2 | `34.8` | Straddle-mounted radial/axial support for output shaft |
| **2** | `GB_Clamp_M3_1..4; Hub_Clamp_Bolt` | `ISO 4762 M3×16 SHCS` | Standard | 5 | `7.0` | 4× split-case flange clamps + 1× split-collar hub clamp |
| **3** | `GB_Frame_M5_1..4` | `ISO 4762 M5×10 SHCS` | Standard | 4 | `14.0` | Clamps `Gearbox_Lower` down onto twin 2020 T-slot rails |
| **4** | `T-nut M5 post-assembly` | MISUMI `HNTP5-5` (Plugin) | Purchased | 4 | `2.0` | Drop-in M5 slot nuts inside 2020 top channels |
| **5** | `T-slot 2020 x 160` | MISUMI 5-Series `2020 × 160 mm` (Plugin) | Purchased | 2 | `74.8` | Modular twin aluminum mounting rails (`Y = ±36 mm`) |
| **6** | `Backside_Inserts` (`×4` bodies) | M3 Brass Heat-Set (`Ø4.56 × 5.7 mm`) | COTS | 1 sub (4) | `0.3` | Underside compression-loaded flange threads (`Z = 68 mm`) |
| **7** | `Gearbox_Lower` | Custom Split Lower Case | Custom | 1 | `148.1` | Carries shear shoulders, lower bearing pockets, ECO-001 hex channels |
| **8** | `Gearbox_Upper` | Custom Split Upper Cap | Custom | 1 | `132.8` | Completes `Ø22.05` bearing bores & encloses drivetrain |
| **9** | `NEMA17_Motor` | NEMA-17 `42.3×42.3×42 mm` | COTS | 1 | `97.3` | Primary drive actuator (`Ø22` pilot, `Ø5` shaft) |
| **10** | `Output_Gear_40T` | `m=1.5, z=40, b=10` Involute | Generated | 1 | `35.2` | Driven reduction gear (`d = 60.0 mm`, `+4.5°` phased) |
| **11** | `Output_Shaft_Assembly` | `Ø8×66` Shaft + 2× Brass Spacers + Split Hub | Custom | 1 sub (4) | `15.3` | Torque output shaft, inner-race spacers & clamping hub |
| **12** | `Pinion_16T` | `m=1.5, z=16, b=10` Involute | Generated | 1 | `5.3` | Input drive pinion (`d = 24.0 mm`) on NEMA-17 shaft |
| **13** | `Support_Frame` | Weldment `20×20×2.0 mm` SHS (`4` mitered tubes) | Weldment | 1 sub (4) | `90.7` | Rigid steel perimeter base (`160 × 130 mm` outer) |
| **—** | **Total Verified Assembly** | **13 BOM Rows · 25 Occurrences · 35 Solids** | — | **25 occ.** | **`657.6 g`** *(CAD default densities)* | **100% Closed Solids · Zero Unintended Clashes** |

### Structural Frame Cut List (Steel Weldment + Aluminum Extrusions)
| Cut Item | Stock Profile | Qty | Cut Length (mm) | End Cuts |
|---|---|---:|---:|---|
| `Steel_Frame_Tube` (Front & Rear, `Y = ±55`) | `SHS 20 × 20 × 2.0 mm` Steel | 2 | `160.0` | `45° / 45°` Mitered |
| `Steel_Frame_Tube` (Left & Right, `X = -60, +80`) | `SHS 20 × 20 × 2.0 mm` Steel | 2 | `130.0` | `45° / 45°` Mitered |
| `T-slot 2020 x 160` (`Y = ±36`) | MISUMI `2020` T-Slot Aluminum | 2 | `160.0` | `90° / 90°` Square |

---

## 6. Quantitative SEPM Verification Matrix & ECO-001 Log

Every engineering requirement for Day 2 has been **directly executed and verified inside SolidCraft MCP**:

| Audit ID | Verification Gate | SolidCraft Command / Method | Measured Result | Status |
|---|---|---|---|---|
| **V-01** | **Solid Kernel Integrity** | `measure` (`35` bodies) | `35 / 35` closed watertight solids · `0` open shells · `137 / 137` timeline features healthy | **PASS** |
| **V-02** | **Interference Detection** | `inspect.interference` (`77` candidate pairs) | **`0` unintended overlaps**. Only `4` intended M5×10 SHCS ↔ `HNTP5-5` T-nut thread engagements (`8.12 mm³` each at `(12,±36)` & `(38,±36)`) | **PASS** |
| **V-03** | **Kinematic Gear Link** | `joint.drive (Pinion_Rev: +90.0°)` → `joint.list` | `Output_Rev = -36.000°` exact (`ratio = -0.400`), `Rigid Group` rotates shaft + split hub + clamp bolt in sync; `0` conflicts, `0` floating chains | **PASS** |
| **V-04** | **Tool Access (Flange & Hub M3 Bolts)** | `inspect.socket_reach` (`Ø6.0 × 40 mm`) | `GB_Clamp_M3_1..4` (`+Z` from `Z = 85`): **`clear: true`** · `Hub_Clamp_Bolt` (`-Y` from `Y = 14`): **`clear: true`** | **PASS** |
| **V-05** | **Tool Access (Frame M5 Bolts) — ECO-001** | `inspect.socket_reach` (`Ø5.5 × 40 mm` 4 mm hex key) | **Initial audit caught `1.3 mm` wall overhang above `Z = 59` (`clear: false`)** → Applied **ECO-001** (`GB_HexKey_Access_1..4`, `Ø6.0 mm`, `Z = 57..79`, `1.12 mm` margin to 608ZZ) → Re-verified **`reachM5_up: true` & `reachM5_down: true` (`blocked: []`)**! | **PASS (via ECO-001)** |
| **V-06** | **Bearing Race Isolation** | `inspect.section (XZ, Y = +21.0 mm)` | `Ø18` outer-race shoulders & `Ø12` brass inner-race spacers visibly isolate stationary vs. rotating races with clear shield gaps | **PASS** |
| **V-07** | **Backside Compression & Shear Path** | `inspect.section (YZ, X = +10.0 mm)` | M3 inserts seated from underside (`Z = 68 mm`), `3 mm` shear shoulders hug 2020 inner faces (`Y = ±26 mm`), M5 hex channels open cleanly | **PASS** |
| **V-08** | **STEP AP214 & Native Archive** | `file.save` + `file.export` | Saved `Day2_Geared_Actuator_Module.sc` (with `Day2_Actuator_Exploded` + ECO-001) & exported clean `.step` | **PASS** |

---

## 7. Classroom Risk Register & Mitigation Controls

| Risk ID | Failure Mode Observed in Workshops | Likelihood | Impact | Preventive Control / Recovery Action |
|---|---|---|---|---|
| **R2-01** | `techsquid-extrusions` plugin missing or disabled on a student laptop | Medium | High | Pre-install & test T-24h; keep `2020_Rail_160mm.step` & `HNTP5-5.step` in offline Starter Pack folder. |
| **R2-02** | Gear teeth visually collide at `0°` (`Output_Gear_40T` unphased) | High | Medium | Explicitly rotate `Output_Gear_40T` by **`+4.5°`** (half angular pitch) before creating `Output_Rev` joint; verify in Section `YZ (X = 25)`. |
| **R2-03** | Student models flat `Ø8` housing hole that rubs 608ZZ bearing shields | High | High | Mandate Golden Rule #4 (*Isolate Bearing Races*): `Ø18 mm` housing shoulder + `Ø12 mm` shaft spacer; check in Section `XZ (Y = +21)`. |
| **R2-04** | Student installs M3 brass inserts from the TOP of `Gearbox_Lower` | Medium | Medium | Show `day2_04` cutaway proving top insertion loads inserts in *pull-out tension*, whereas backside (`Z = 68`) loads them in *compression*. |
| **R2-05** | M5 rail bolts trapped under solid gearbox wall with no Allen key path | Medium | High | Demonstrate **ECO-001 live in class** using `inspect.socket_reach` so students see CAD auditing catch real assembly errors before manufacturing! |
