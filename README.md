# Jiddat — Engineering & Design Workshops

Welcome to the official workshop repository for **Jiddat (Jiddat3D)** — a structured, open-access archive of hands-on engineering workshops, CAD models, step-by-step build manuals, SEPM documentation, and tutorial walkthroughs developed for universities, labs, and student engineering teams.

---

## Current Workshops

We kicked off this initiative with our **first workshop centered around CAD & Mechanical Design**, delivered for **Habib University (2026)**.

| Year | Institution | Workshop Track | Platform | Directory |
|---:|---|---|---|---|
| **2026** | **Habib University** | **CAD & Mechanical Design (EE & CE Competency-First Track)** | SolidCraft (Open-Source Parametric 3D CAD) | [`Habib/CAD_Design/`](Habib/CAD_Design/) |

---

## Featured Workshop: Habib University — CAD & Mechanical Design (2026)

A 3-day (9-hour) **competency-first** CAD curriculum designed specifically for Electrical Engineering (EE) and Computer Engineering (CE) students—teaching real-world mechanical packaging, drivetrains, structural frames, kinematics, engineering audits, and 2D technical drawings through three functional builds:

| Day 1 · Field Sensor Enclosure | Day 2 · Geared Actuator Module | Day 3 · Parallelogram Arm & Gripper |
|---|---|---|
| ![Day 1 Enclosure](Habib/CAD_Design/images/day1/step_14_fasteners_and_complete_assembly.png) | ![Day 2 Actuator](Habib/CAD_Design/images/day2/day2_01_assembled_iso.png) | ![Day 3 Robotic Arm](Habib/CAD_Design/images/day3/day3_01_assembled_nominal_iso.png) |
| 3-Part COTS-first enclosure around PCB, USB-C, OLED, Switch & LiPo with tapered snap-fits, brass inserts & exact-constraint pins | NEMA-17 `2.5 : 1` involute spur gear drive on mitered steel weldment + MISUMI 2020 T-slot rails, 608ZZ race isolation & backside inserts | Closed 4-bar parallelogram manipulator driven by a Master Kinematic Sketch, 1:1 synchronized geared gripper & vector ISO A3 2D drawing |

### Quick Links (`Habib/CAD_Design/`)

| Resource | Master / Overview | Day 1 | Day 2 | Day 3 |
|---|---|---|---|---|
| **SEPM Documentation & Audits** | [Master SEPM (MD)](Habib/CAD_Design/SEPM_Workshop_Documentation.md) · [PDF](Habib/CAD_Design/SEPM_Workshop_Documentation.pdf) | Included in Master SEPM | [Day 2 SEPM (MD)](Habib/CAD_Design/Day2_SEPM_Verification_Report.md) · [PDF](Habib/CAD_Design/Day2_SEPM_Verification_Report.pdf) | [Day 3 SEPM (MD)](Habib/CAD_Design/Day3_SEPM_Verification_Report.md) · [PDF](Habib/CAD_Design/Day3_SEPM_Verification_Report.pdf) |
| **LEGO-Style Student Manuals** | — | [Guide (MD)](Habib/CAD_Design/Day1_Lego_Build_Guide.md) · [PDF](Habib/CAD_Design/Day1_Lego_Build_Guide.pdf) | [Guide (MD)](Habib/CAD_Design/Day2_Lego_Build_Guide.md) · [PDF](Habib/CAD_Design/Day2_Lego_Build_Guide.pdf) | [Guide (MD)](Habib/CAD_Design/Day3_Lego_Build_Guide.md) · [PDF](Habib/CAD_Design/Day3_Lego_Build_Guide.pdf) |
| **1080p Timeline Tutorial Videos** | — | [MP4](Habib/CAD_Design/video/Day1_Field_Sensor_Timeline_Tutorial.mp4) · [Spec](Habib/CAD_Design/Day1_Tutorial_Video_Spec.md) | [MP4](Habib/CAD_Design/video/Day2_Geared_Actuator_Timeline_Tutorial.mp4) · [Spec](Habib/CAD_Design/Day2_Tutorial_Video_Spec.md) | [MP4](Habib/CAD_Design/video/Day3_Parallelogram_Arm_Timeline_Tutorial.mp4) · [Spec](Habib/CAD_Design/Day3_Tutorial_Video_Spec.md) |
| **3D CAD Models (`.sc` & `.step`)** | [`models/`](Habib/CAD_Design/models/) | [`Day1_Field_Sensor_Enclosure.sc`](Habib/CAD_Design/models/Day1_Field_Sensor_Enclosure.sc) | [`Day2_Geared_Actuator_Module.sc`](Habib/CAD_Design/models/Day2_Geared_Actuator_Module.sc) | [`Day3_Parallelogram_Arm_Gripper.sc`](Habib/CAD_Design/models/Day3_Parallelogram_Arm_Gripper.sc) |
| **Manufacturing Release Pack** | — | — | — | [`Release_v1.0/`](Habib/CAD_Design/Release_v1.0/) (STEP + Vector ISO A3 PDF + CSV BOM) |

---

## Repository Structure

This repository is organized hierarchically so future workshops across universities, cohorts, and engineering disciplines scale cleanly under one roof:

```text
.
├── README.md                          # Master catalog of all Jiddat workshops
├── .gitignore                         # Ignores CAD lock/backup & build artifacts
└── Habib/                             # Partner institution
    └── CAD_Design/                    # 2026 CAD & Mechanical Design Workshop
        ├── SEPM_Workshop_Documentation.{md,pdf}
        ├── Day{2,3}_SEPM_Verification_Report.{md,pdf}
        ├── Day{1,2,3}_Lego_Build_Guide.{md,pdf}
        ├── Day{1,2,3}_Tutorial_Video_Spec.md
        ├── models/                    # Verified SolidCraft (.sc) & AP214 (.step) files
        ├── images/day{1,2,3}/         # Step-by-step renders, sketches & hatched sections
        ├── video/                     # Full HD (1080p, 30 fps) timeline tutorial MP4s
        └── Release_v1.0/              # Shop-ready STEP, ISO A3 vector PDF & CSV BOM
```

Future workshops will follow the same `<Institution>/<Workshop_Track>/` layout (and `<Year>/` subfolders whenever a track runs across multiple cohorts).

---

## Tools & Environment

- **Primary CAD Platform:** [SolidCraft](https://solidcraft.io) (Free & Open-Source Parametric 3D CAD — Windows, macOS, Linux; units in `mm`, `+Z` up).
- **Plugins Used (Day 2):** `techsquid-extrusions` (`v0.1.0`) for MISUMI 2020 T-slot aluminum rails and `HNTP5-5` post-assembly M5 T-nuts.
- **Universal Interchange Formats:** All designs include standard `.step` (AP214) models, PDF manuals, and `.mp4` (H.264 `yuv420p`) walkthroughs so materials remain accessible on any device.

---

## Maintainer

**Basil Saeed Bari** — **Jiddat (Jiddat3D)**  
GitHub: [@BasilSaeedBari](https://github.com/BasilSaeedBari) · Email: `basilsaeed54@gmail.com`
