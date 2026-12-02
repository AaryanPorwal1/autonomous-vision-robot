# Autonomous Vision Robot

A multidisciplinary engineering project to design, build, and validate a physical autonomous mobile robot. The project brings together mechanical design and manufacturing, electronics and firmware, perception, localization, sensor fusion, mapping, planning, control, simulation, and quantitative experimental validation. This repository is the central engineering record; it is not limited to software.

## Engineering objectives

- Design, manufacture, and program a fully functional autonomous mobile robot.
- Prioritize physical construction, mechanical and electrical engineering, embedded systems, integration, and practical testing.
- Deliver functional autonomous navigation; uncertainty-aware sensor fusion is the primary advanced software feature.
- Keep research and documentation concise, traceable, and build-oriented.

## Approved working requirements baseline

The design objectives and preliminary performance targets are approved as a working requirements baseline. **Approval does not establish engineering feasibility or physical verification.** See the [system requirements](docs/requirements/system-requirements.md) and [preliminary stopping-distance analysis](docs/calculations/stopping-distance-analysis.md).

| Parameter | Preliminary specification |
|---|---|
| Budget ceiling | $750 including tools and materials; a ceiling, not a spending target |
| Development duration and time | Approximately 10 months; about 8 hours/week during school and 12 hours/week during breaks |
| Chassis and mass | Approximately 300 × 300 mm (flexible); 4–6 kg operating mass, maximum 6 kg, including 1 kg payload |
| Speed | Initial maximum target 0.6 m/s; initial tests approximately 0.3 m/s or lower; 1.79 m/s (4 mph) is a stretch goal |
| Drivetrain and surfaces | Differential drive; wood, medium-pile carpet, low-pile carpet, and concrete |
| Floor transition | 10 mm traversal target |
| Computing and perception | SBC plus microcontroller; onboard RGB camera and LiDAR |
| Localization | Onboard operation without external cameras or infrastructure-dependent fiducial markers such as AprilTags |
| Operator control | Laptop dashboard and handheld game controller; independent onboard physical emergency stop |
| Mechanical design and build | Onshape; primarily 3D printing and manual assembly |
| Available tools | Temperature-controlled soldering iron and multimeter |
| Development philosophy | Build-first, iterative integration; practical validation and concise documentation |

No motors, sensors, controller boards, processors, batteries, or communications protocols have been selected. Approved targets are not measured performance.

## Current development status

**Phase Zero — Requirements and Feasibility (active).** Project scope, repository setup, operating-environment characterization ([record](docs/requirements/environment-characterization.md)), and the approved working quantitative requirements baseline are complete. The next task is drivetrain speed calculations, followed by drivetrain torque/power analysis and feasibility assessment. No robot capabilities have been physically verified.

### Phase Zero checklist

- [x] Establish initial project scope and constraints
- [x] Establish GitHub repository
- [x] Characterize operating environment
- [x] Establish quantitative engineering requirements
- [ ] Calculate drivetrain speed requirements
- [ ] Calculate drivetrain torque and power requirements
- [ ] Evaluate preliminary feasibility
- [ ] Complete Phase Zero documentation

## Development sequence

Build and integrate iteratively; the first major functional milestone is a manually controlled physical robot. Do not delay construction for extensive simulation, formal research, or unnecessary documentation.

| Phase | Objective |
|---|---|
| 0 | Requirements and feasibility |
| 1 | Mechanical and electrical design |
| 2 | Manufacture and assemble a manually controlled mobile robot |
| 3 | Embedded systems and custom PCB |
| 4 | Localization and operator interface |
| 5 | Autonomous mapping and navigation |
| 6 | Advanced uncertainty-aware sensor fusion and dynamic navigation |
| 7 | Final integration, reliability improvements, and project presentation |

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

1. Define measurable requirements, with units, priority, rationale, concise verification method, and verification state.
2. Record assumptions and trace calculations from governing equations to results; identify uncertainty and limitations.
3. Capture major engineering choices in Architecture Decision Records (ADRs), including alternatives and trade-offs.
4. Use experiment protocols that identify variables, equipment, procedure, raw-data location, and reproducibility details.
5. Distinguish assumptions, calculated results, and experimentally verified results in every engineering record. Do not mark an item verified without recorded evidence.
6. Review cost, mass, schedule, safety, and integration impacts as designs evolve.

Documentation supports construction and engineering decisions; keep it concise and maintainable. The laptop dashboard must provide live map, camera, planned path, destination selection, manual override, and remote stop functions. A handheld game controller is required; see the system requirements for the complete interface baseline.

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
