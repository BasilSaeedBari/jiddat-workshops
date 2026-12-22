# Day 1 CAD Timeline Tutorial Video — Requirements, Pipeline & Storyboard Specification

> **Document ID:** `J3D-HABIB-CAD-VID-001`  
> **Target Project:** Day 1 — 3-Part Industrial Handheld Field Sensor Enclosure ([`Day1_Field_Sensor_Enclosure.sc`](models/Day1_Field_Sensor_Enclosure.sc))  
> **Output Deliverable:** [`video/Day1_Field_Sensor_Timeline_Tutorial.mp4`](video/Day1_Field_Sensor_Timeline_Tutorial.mp4)  
> **Audience:** Habib University EE & CE Students (Self-Paced Study + Classroom Projection) & Instructors (Quick-Skim Review)

---

## 1. Functional & Technical Requirements List

### 1.1 Content & Pedagogical Requirements
| Req ID | Requirement | Acceptance Criterion |
|---|---|---|
| **VR-01** | **Full Parametric Timeline Progression** | Video walks chronologically through the actual SolidCraft feature history—from empty workspace / COTS staging → `Lower_Chassis` → `Upper_Shell` → `Service_Bezel` → `M3×16` Fasteners → Exploded View → Engineering Section Audits. |
| **VR-02** | **Live 2D Sketch Previews Before 3D Features** | Whenever a 3D feature is driven by a 2D sketch (`Lower_Base_Sketch`, `Battery_Divider_Sketch`, `USBC_Cutout_Sketch`, `Insert_Boss_Sketch`, `SnapFit_Profile_Sketch`, `Upper_Base_Sketch`, `Align_SlotCut_Sketch`, `Bezel_Pocket_Sketch`), the video explicitly rolls to the sketch, turns the sketch **visible in 3D space**, and holds on a dedicated **`2D SKETCH`** beat (amber glow HUD) right before extruding/cutting it into 3D! |
| **VR-03** | **Clear Step Label & Phase Tracking** | Every single frame displays a high-contrast Step Badge (`STEP 01`–`STEP 18`), Sub-Beat Mode Badge (`2D SKETCH` / `3D FEATURE` / `PLASTIC TOOL` / `STD PARTS` / `AUDIT`), and a live full-width **Timeline Progress Bar** at the bottom edge. |
| **VR-04** | **Process, Ribbon Tools & Shortcuts Shown Per Step** | Every step lists the exact **Active Component**, exact **SolidCraft Ribbon Path** (e.g., `PLASTIC › CREATE › Lip`), **Keyboard Shortcut Keycaps** (`E`, `F`, `H`, `D`, `L`), and **Key Parametric Dimensions / Engineering Math** (e.g., `ε = 1.38% < 2.0%`). |
| **VR-05** | **Camera Angles Matched to Feature Visibility** | Default consistent Isometric framing for continuity, automatically switching to optimal angles when features live on hidden faces: Left `-X` close-up for USB-C slot, Underside view for Upper Shell hole-and-slot, Front/Right orthographic views for Section Audits. |
| **VR-06** | **Engineering Audit Finale** | Video concludes with the Non-Destructive Exploded View, all 3 hatched Section Analyses (`Y=0`, `X=0`, `Y=21.5`), and the final Quantitative Pass Scorecard (`0 Interferences · Socket Reach Clear · Parametric Rebuild PASS`). |

### 1.2 Visual Readability & Technical Encoding Requirements
| Req ID | Specification | Target Value | Why It Matters |
|---|---|---|---|
| **TR-01** | **Resolution & Aspect Ratio** | `1920 × 1080` (16:9 Full HD) | Razor-sharp on classroom 1080p projectors, laptops, and mobile screens. |
| **TR-02** | **Frame Rate & Codec** | `30 fps`, H.264 (`libx264`, `yuv420p`, `-movflags +faststart`, CRF `18`) | 100% universal playback in PowerPoint, LMS, Chrome/Edge, VLC, QuickTime, and WhatsApp/Telegram. |
| **TR-03** | **Zero Model Occlusion Layout** | Translucent dark-glass **Left Tutorial HUD Panel (`492 px` wide)** + slim **Bottom Timeline Bar (`64 px` tall)**; 3D model framed cleanly in the right/center open viewport (`X = 524..1920 px`) | Locked calibrated `ISO_CAM` and dedicated `1400×1016` centered section views ensure zero HUD overlap on any CAD geometry! |
| **TR-04** | **Broadcast Typography Scale** | Step title `31 px` extrabold, body `18.5 px`, tool pills `13.5–15.5 px`, contrast ratio ≥ `7:1` | Readable from the back row of a lecture hall AND on a student's phone screen. |
| **TR-05** | **Pacing & Smooth Transitions** | `3.2–4.8 sec` pure readable hold per beat (`4.0–4.2 s` on dense sketches & section audits) + `0.45 s` smooth `ffmpeg xfade` cross-dissolves → verified runtime **`115.65 s` (`01:55.7`, `13.16 MB`)** | Fast enough to watch in one sitting without dragging; slow enough to pause cleanly on any single step! |

---

## 2. Production Approach & Technical Pipeline (How We Build It)

### Why Automated CAD Timeline Rollback Beats Live Screen Recording
| Dimension | Manual Screen Recording (OBS) | **Our Automated SolidCraft + HUD + FFmpeg Pipeline** |
|---|---|---|
| **Visual Clarity** | Mouse cursor clutter, modal popups covering the model, uneven pauses | Zero UI clutter; clean 1920×1080 GPU renders with dedicated broadcast HUD sidebar |
| **2D Sketch Visibility** | Sketches auto-hide after Finish Sketch | Programmatic `timeline.roll_to` + `browser.visibility` spotlights every 2D sketch in 3D space! |
| **Consistency** | Camera bumps between steps | Exact locked camera framing across consecutive beats so features *morph* seamlessly in place |
| **Reproducibility** | Must re-record entire video if one dimension changes | 100% script-driven—re-runs in ~2 minutes if CAD changes |

### 4-Stage Automated Pipeline
1. **Stage 1 — Live SolidCraft Timeline Capture (`solidcraft-live` MCP):**
   - Open verified [`Day1_Field_Sensor_Enclosure.sc`](models/Day1_Field_Sensor_Enclosure.sc) (`103` timeline features).
   - Step through **29 live timeline, sketch, exploded, and section checkpoints** (`video/day1_frames/raw_01.png`–`raw_29.png`) using `timeline.roll_to { feature }`.
   - At all **8 live 2D sketch beats**, toggle `browser.visibility { items: [sketch], visible: true }`, capture `1920×1080` GPU PNG (`source: "model"`), then hide the sketch after its 3D feature is captured so the viewport stays spotless.
   - Capture the 16-body labelled Exploded View (`explode.show`) and 3 centered `1400×1016` live hatched Section Analyses (`inspect.section`), then restore `timeline.roll_to_end` + clear sections so the `.sc` file stays untouched.
2. **Stage 2 — Broadcast HUD Compositing (HTML/CSS + Edge Headless `1920×1080`):**
   - Composite each raw CAD render inside a crisp HTML/CSS broadcast template featuring:
     - **Left Glass HUD Card:** Phase indicator, Step Badge, Mode Pill (`2D SKETCH` amber glow / `3D FEATURE` / `PLASTIC TOOL` / `3D PATTERN` / `3D MIRROR` / `STD PARTS` / `AUDIT`), Large Title, Active Component Pill, "What Happens Here" explanation, Ribbon Tool Pills + Keyboard Keycaps, and Exact Parameter / Formula Callout.
     - **Bottom Timeline Bar:** Smooth gradient progress fill + 4 color-coded phase segments (`1. Setup & COTS` → `2. Lower Chassis` → `3. Upper Shell & Bezel` → `4. Audits & Release`) + live step counter.
   - Render all **31 beats** (Beat `00` Title Card + Beats `01–29` Timeline/Sketch/Audit + Beat `30` Final Scorecard) at pixel-exact `1920×1080` PNG via Edge headless `--screenshot`.
3. **Stage 3 — Smooth Video Assembly (`D:\OctoPrint\ffmpeg.exe`):**
   - Chain all **31** `1920×1080` composited beats with `0.45 s` smooth `fade` cross-dissolves (`xfade=transition=fade`), encoding at `30 fps`, H.264 `High@L4.1`, `yuv420p`, `crf=18`, `+faststart` → **`115.65 s` (`3,470 frames`), `13.16 MB`**.
4. **Stage 4 — Visual & Technical QA:**
   - Visually audited rendered HUD PNGs (fixing title/scorecard framing & moving the Exploded View pill clear of top screw callouts), verified stream metadata via `ffprobe`, and inspected decoded MP4 check frames.

---

## 3. Complete 31-Beat Shot-by-Shot Storyboard (Final Encoded Video)

| Beat | Phase | Mode | Raw Capture / Marker | Tools & Shortcuts Displayed | Hold (s) |
|---:|---|---|---|---|---:|
| **00** | Intro | `TITLE CARD` | Hero + Exploded Preview | SolidCraft Base Install · Zero Plugins · 18 Steps | 4.0 |
| **01** | 1 · Setup | `COTS-FIRST` | `raw_01` (`PCB_Hole_4`) | `Change Parameters` (11 params) · `New Component` · `Insert STEP` | 3.5 |
| **02** | 1 · Setup | `COTS-FIRST` | `raw_02` (`LiPo_Pack`) | All 5 COTS (`PCB`, `USB-C`, `Switch`, `OLED`, `LiPo`) · `Ground` | 3.6 |
| **03** | 2 · Lower | `2D SKETCH` | `raw_03` (`Lower_Base_Sketch` visible!) | `Create Sketch (XY)` · `Center Rectangle` · <kbd>D</kbd> `L × W` (`dof=0`) | 3.6 |
| **04** | 2 · Lower | `3D FEATURE` | `raw_04` (`Lower_Base_Extrude`) | `Extrude` <kbd>E</kbd> `H_bot = 15 mm` · `Appearance` <kbd>A</kbd> | 3.2 |
| **05** | 2 · Lower | `3D FEATURE` | `raw_05` (`Lower_Bottom_Fillet`) | `Fillet` <kbd>F</kbd> `corner_r = 6 mm` + `R2 mm` *(Fillet Before Shell!)* | 3.5 |
| **06** | 2 · Lower | `3D FEATURE` | `raw_06` (`Lower_Shell`) | `SOLID › MODIFY › Shell` (`wall = 2.5 mm`, top face removed) | 3.5 |
| **07** | 2 · Lower | `PLASTIC TOOL` | `raw_07` (`Lower_Shadow_Chamfer`) | `PLASTIC › CREATE › Lip` (`1.25 × 2.0 mm`) + `Chamfer` (`0.6 mm`) | 3.6 |
| **08** | 2 · Lower | `PLASTIC TOOL` | `raw_08` (`PCB_Standoff_RR`, 4× Bosses) | `PLASTIC › CREATE › Boss` (`Ø6 × 4 mm`, `Ø2.6` pilot, `R0.6` root) | 3.6 |
| **09** | 2 · Lower | `2D SKETCH` | `raw_09` (`Battery_Divider_Sketch` visible!) | `Create Sketch (Z = wall)` · `Center Rect 1.6 × 32 mm` (`dof=0`) | 3.4 |
| **10** | 2 · Lower | `3D FEATURE` | `raw_10` (`Battery_Divider_Wall`) | `Extrude` <kbd>E</kbd> (`6.0 mm`, `Join`) isolating LiPo bay | 3.2 |
| **11** | 2 · Lower | `2D SKETCH` | `raw_11` (`USBC_Cutout_Sketch` visible!) | `Create Sketch (YZ -L/2)` · `Overall Slot` (`9.5×3.7` + `13×7.2`) | 3.6 |
| **12** | 2 · Lower | `3D FEATURE` | `raw_12` (`USBC_Boot_Recess`) | `Extrude Cut` <kbd>E</kbd> (Through slot + `0.7 mm` boot recess) | 3.4 |
| **13** | 2 · Lower | `2D SKETCH` | `raw_13` (`Insert_Boss_Sketch` visible!) | `Circle` <kbd>C</kbd> `Ø9.0 / Ø4.6` (`1.96×` bore) · `Concentric` | 3.6 |
| **14** | 2 · Lower | `3D PATTERN` | `raw_14` (`Brass_Insert_ID_4`, 2×2 + Brass) | `Extrude` + `Hole` <kbd>H</kbd> (`6.5 mm`) + `Rect Pattern (2×2)` + 4× Brass | 3.8 |
| **15** | 2 · Lower | `3D FEATURE` | `raw_15` (`Align_Pin_Chamfer_B`) | `Cylinder` (`Ø7` pedestal + `Ø4×4` pin) + `0.5 mm` chamfer (Pins A & B) | 3.5 |
| **16** | 2 · Lower | `2D SKETCH` | `raw_16` (`SnapFit_Profile_Sketch` visible!) | `Line` <kbd>L</kbd> on `YZ`: 7-vertex 50%-tapered profile (`ε = 1.38%`) | 4.0 |
| **17** | 2 · Lower | `3D MIRROR` | `raw_17` (`SnapFit_Latch_Mirror`) | `Extrude (4 mm Sym)` + `Fillet (R0.8)` + `Mirror (XZ)` | 3.6 |
| **18** | 3 · Upper | `2D SKETCH` | `raw_18` (`Upper_Base_Sketch` visible!) | `Offset Plane (Z = H_bot)` · `New Component` · `Center Rect L × W` | 3.4 |
| **19** | 3 · Upper | `PLASTIC TOOL` | `raw_19` (`Upper_Shadow_Chamfer`) | `Extrude` → `Fillet` → `Shell` → `PLASTIC › Lip (Groove)` → `Chamfer` | 3.8 |
| **20** | 3 · Upper | `2D SKETCH` | `raw_20` (`Align_SlotCut_Sketch`, underside!) | Exact Constraint: Round Hole `Ø4.25` (Pin A) + Slot `4.25×6.5` (Pin B) | 4.0 |
| **21** | 3 · Upper | `3D FEATURE` | `raw_21` (`Snap_Catch_Windows`, underside) | 4× Counterbored M3 Bosses + Hole/Slot Cuts + Symmetric Snap Windows | 3.8 |
| **22** | 3 · Bezel | `2D SKETCH` | `raw_22` (`Bezel_Pocket_Sketch` visible!) | `Rounded Rectangle` (`56×30 R3.5` + `48×22 R2.5` shelf) on `Z = 28` | 3.6 |
| **23** | 3 · Bezel | `3D FEATURE` | `raw_23` (`Upper_Bezel_ThroughCut`) | Two-stage `Extrude Cut` <kbd>E</kbd> (`1.5 mm` shelf + through opening) | 3.4 |
| **24** | 3 · Bezel | `3D FEATURE` | `raw_24` (`Bezel_Button_Chamfer`) | `New Component (Service_Bezel)` · `0.25 mm` reveal · OLED & button bevels | 3.8 |
| **25** | 3 · Hardware | `STD PARTS` | `raw_25` (End `103/103`) | `SOLID › INSERT › Insert Fastener` · 4× `ISO 4762 M3×16 SHCS` | 3.8 |
| **26** | 4 · Audit | `EXPLODED VIEW` | `raw_26` (`LEGO_Assembly_Exploded`) | `SOLID › ASSEMBLE › Exploded View` (all 16 bodies labelled) | 4.0 |
| **27** | 4 · Audit | `AUDIT #1` | `raw_27` (Section `XZ · Y = 0`) | `Section Analysis`: USB-C, PCB, OLED, Switch, Divider & LiPo | 4.2 |
| **28** | 4 · Audit | `AUDIT #2` | `raw_28` (Section `YZ · X = 0`) | `Section Analysis`: Tapered Snap-Fit, R0.8 Root, Lip & Shadow V-Groove | 4.2 |
| **29** | 4 · Audit | `AUDIT #3` | `raw_29` (Section `XZ · Y = +21.5`) | `Section Analysis`: M3×16 SHCS, Brass Insert Melt Pocket & Pin A | 4.2 |
| **30** | Finale | `SCORECARD` | Verified Summary Card | `16 Bodies · 11 Params · 0 Interferences · Socket Reach Clear · Rebuild PASS` | 4.8 |
