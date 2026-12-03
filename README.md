# Autonomous Vision Robot

Build a functional autonomous mobile robot from scratch as a practical engineering and learning project. Priorities are physical construction, cost-effective design, reliable integration, incremental development, and a working final robot—not academic research or extensive documentation.

## Current status

**Phase 1 — Component Selection.** The repository is established and the project scope is defined. No components have been selected, and the robot has not been built. The first task is to determine drivetrain configuration and wheel diameter, then calculate approximate motor speed and torque needs.

## Project objectives

- Design, manufacture, assemble, and program a complete mobile robot.
- Learn mechanical, electrical, embedded, and robotics concepts as they are needed in implementation.
- Build and test a manually controlled robot before adding autonomous behavior.
- Add mapping and autonomous navigation incrementally; treat advanced uncertainty-aware fusion as optional.

## Development phases

1. **Component Selection** — Choose compatible, affordable components and establish the BOM.
2. **Robot Design** — Design mechanical/electrical systems and prepare manufacturing files.
3. **Manufacturing and Assembly** — Build the robot and verify basic hardware and safety.
4. **Teleoperation** — Implement safe manual driving, firmware, and a basic dashboard.
5. **Autonomous Movement** — Add localization, mapping, planning, and obstacle response incrementally.

See the [phase checklists](docs/roadmap.md) for tasks and completion criteria.

## Important specifications

These are flexible design targets, not verified capabilities.

| Item | Target |
|---|---|
| Budget | Up to $750 including tools and materials; a ceiling, not a spending target |
| Schedule | Approximately 10 months, without a strict deadline |
| Weekly time | About 8 hours during school and 12 hours during breaks |
| Footprint and mass | Approximately 300 mm footprint; 4–6 kg including proposed 1 kg payload |
| Drive and initial speed | Differential drive; approximately 0.6 m/s maximum target; test slower initially |
| Runtime | Approximately 10–30 minutes |
| Build | Custom Onshape CAD chassis, partly or fully 3D printed |
| Electronics | SBC plus dedicated microcontroller; custom KiCad PCB |
| Sensors | Onboard LiDAR, RGB camera, IMU, and wheel encoders |
| Operator control | Laptop dashboard, handheld game controller, independent physical emergency stop |
| Localization | Self-contained, internally generated map, robot-relative frames; no AprilTags, external cameras, or positioning infrastructure |
| Higher speed | Up to 4 mph is optional and requires demonstrated safe operation |

## Repository

```text
.
├── docs/       requirements, roadmap, BOM, and decision-support calculations
├── mechanical/ CAD and fabrication work when design begins
├── electrical/ schematics and PCB work when design begins
├── firmware/   embedded control
└── software/   teleoperation and autonomy
```

Essential documents: [requirements](docs/requirements.md), [roadmap](docs/roadmap.md), [BOM](docs/bom.md), and [calculations](docs/calculations.md).

## Method

Learn just in time: drivetrain calculations during motor selection; Onshape during mechanical design; KiCad during PCB design; embedded C/C++ during teleoperation; ROS 2 if integration calls for it; Kalman filters during sensor fusion; and SLAM during mapping. Use established libraries where appropriate while learning key algorithms through implementation. Let practical testing guide the next step; do not claim capabilities before testing.
