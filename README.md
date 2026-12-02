# Autonomous Vision Robot

A multidisciplinary engineering project to design, build, and validate a physical autonomous mobile robot. The project brings together mechanical design and manufacturing, electronics and firmware, perception, localization, sensor fusion, mapping, planning, control, simulation, and quantitative experimental validation. This repository is the central engineering record; it is not limited to software.

## Engineering objectives

- Develop a differential-drive mobile robot for autonomous navigation on wood, carpet, and concrete.
- Combine LiDAR and RGB-camera observations with uncertainty-aware sensor fusion.
- Support dynamic path planning and obstacle avoidance.
- Design custom electronics and embedded firmware alongside a CAD-designed, primarily 3D-printed chassis.
- Make engineering decisions traceable to requirements, calculations, and reproducible experiments.
- Complete the project within the preliminary cost and schedule constraints below.

## Preliminary specifications

All values below are **preliminary planning targets**, not verified requirements or measured results. They are subject to engineering validation during Phase Zero.

| Parameter | Preliminary specification |
|---|---|
| Budget ceiling | $750, including tools and materials |
| Development duration | Approximately 10 months |
| Weekly commitment | 8 hours during school; 12 hours during breaks |
| Robot dimensions | Approximately 300 mm |
| Total mass | 4–6 kg |
| Payload | 1 kg, included in total mass |
| Maximum desired speed | Approximately 4 mph |
| Initial development speed | 0.3–0.6 m/s |
| Operating surfaces | Wood, carpet, concrete |
| Drivetrain | Differential drive |
| Computing architecture | Single-board computer (SBC) plus microcontroller |
| Perception | LiDAR and RGB camera |
| Localization constraint | Onboard localization without external cameras or infrastructure-dependent fiducial markers such as AprilTags |
| Mechanical CAD | Onshape |
| Manufacturing | Primarily 3D printing |
| Available tools | Temperature-controlled soldering iron and multimeter |

No motors, sensors, controller boards, or other hardware have been selected in this repository. No drivetrain calculations or experimental results are asserted as complete.

## Current development status

**Phase Zero — Requirements and Feasibility (active).** The project scope and initial constraints are established, and initial operating environment characterization is complete ([characterization record](docs/requirements/environment-characterization.md)). The next task is to establish quantitative engineering requirements; drivetrain sizing and feasibility assessment remain open.

### Phase Zero checklist

- [x] Establish initial project scope and constraints
- [x] Establish GitHub repository
- [x] Characterize operating environment
- [ ] Establish quantitative engineering requirements
- [ ] Calculate drivetrain speed requirements
- [ ] Calculate drivetrain torque and power requirements
- [ ] Evaluate preliminary feasibility
- [ ] Complete Phase Zero documentation

## Repository structure

```text
.
├── docs/          Requirements, architecture, calculations, decisions, logs, reports, references
├── mechanical/    CAD exports, drawings, manufacturing records, mechanical BOM
├── electrical/    Schematics, PCB design, wiring, electrical BOM
├── firmware/      Embedded source, headers, and tests
├── software/      Perception, localization, fusion, mapping, planning, control, and tests
├── simulation/    Simulation models, configuration, and documented outputs
├── experiments/   Protocols, results, and analysis
├── data/          Representative samples and processed datasets
├── media/         Project photos, diagrams, and renders
└── tools/         Project-specific utilities and engineering tools
```

Each directory contains a README explaining its scope and expected contents. Reusable documentation templates are available for [requirements](docs/requirements/requirements-template.md), [calculations](docs/calculations/calculation-template.md), [architecture decisions](docs/decisions/adr-template.md), [project logs](docs/project-log/log-template.md), and [experiments](experiments/protocols/experiment-template.md).

## Engineering methodology

1. Define measurable requirements, including units, tolerance, priority, rationale, verification method, and status.
2. Record assumptions and trace calculations from governing equations to results; identify uncertainty and limitations.
3. Capture major engineering choices in Architecture Decision Records (ADRs), including alternatives and trade-offs.
4. Use experiment protocols that identify variables, equipment, procedure, raw-data location, and reproducibility details.
5. Distinguish assumptions, calculated results, and experimentally verified results in every engineering record. Do not mark an item verified without recorded evidence.
6. Review cost, mass, schedule, safety, and integration impacts as designs evolve.

## Documentation and engineering conventions

- Use Markdown for engineering documentation and LaTeX-compatible notation for equations.
- Use SI units by default; state any non-SI units and conversions explicitly.
- Use kebab-case for documentation filenames (for example, `drivetrain-sizing.md`) and snake_case for Python module filenames (for example, `extended_kalman_filter.py`).
- Name CAD milestone exports `chassis-rev01.step`; name photographs `YYYY-MM-DD-description.jpg`.
- Name decisions `ADR-0001-description.md`, experiments `EXP-001-description.md`, project logs `YYYY-MM-DD.md`, and phase reports `phase-00-feasibility.pdf`.
- Include the date, revision or identifier, source references, and verification state where relevant. Keep records factual and reproducible.

### Storage policy

- Use standard Git for source, documentation, small CAD exports, PCB design files, and compressed photographs. Aim to keep the repository below 500 MB and documentation photographs below 1 MB each.
- Review binary files larger than 10 MB before committing. Introduce Git LFS selectively only when large binary assets are added; it is not configured yet.
- Use GitHub Releases for major manufacturing and software deliverables.
- Store raw sensor datasets, original high-resolution photographs, and large video recordings externally. Keep dataset manifests and representative samples in the repository.

### Mechanical CAD policy

Onshape is the source of truth for editable parametric CAD. GitHub should contain links to specific Onshape versions, STEP exports, STL/3MF manufacturing files, dimensioned drawings, CAD renders, mechanical bills of materials, and manufacturing instructions. Use revisioned filenames for milestone exports.

## Licensing

No license has been selected. Do not assume permission to reuse or redistribute project contents until a licensing policy is established.
