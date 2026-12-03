# Project Requirements

Flexible working targets for a practical build-and-learn project. Requirements guide design; they are not claims of measured or implemented capability. Safety and the $750 budget ceiling are constraints. Other targets may change when component compatibility, cost, and testing justify it.

## Project

- Build a functional physical autonomous mobile robot from scratch; prioritize construction, integration, and practical operation over academic research or extensive documentation.
- Plan for about 10 months without a strict deadline; availability is approximately 8 hours/week during school and 12 hours/week during breaks.
- Total budget ceiling: **$750**, including tools and materials.
- Learn concepts just in time and build incrementally; the first major milestone is a manually driven robot.
- Exclude identifying residential information from public project content.

## Mechanical and electrical

- Differential drive; approximately **300 mm** footprint, flexible to fit components.
- Target **4–6 kg operating mass**, including a proposed **1 kg payload**.
- Begin motion tests at low speed. Initial operating-speed target is approximately **0.6 m/s**; up to **4 mph** is optional and only after safe operation is demonstrated.
- Target approximately **10–30 minutes** battery runtime.
- Operate primarily on reasonably flat indoor surfaces; no individual flooring-material performance targets are required.
- Use a custom Onshape CAD chassis, partly or fully 3D printed and manually assembled.
- Planned electronics: SBC plus dedicated microcontroller and custom KiCad PCB. Prototype with development boards and external drivers when useful.
- Provide onboard rechargeable power, suitable electrical protection, and an independent physical emergency stop.

## Sensing and autonomy

- Planned onboard sensors: LiDAR, RGB camera, IMU, and wheel encoders.
- Localization must work without AprilTags, external cameras, or external positioning infrastructure.
- Generate maps internally and use robot-relative coordinate frames.
- Develop teleoperation and basic telemetry before autonomous movement.
- Add odometry, sensor integration, mapping/SLAM, destination selection, planning, tracking, and obstacle response incrementally.
- Uncertainty-aware sensor fusion, covariance-based navigation, and advanced localization are optional extensions, not research deliverables.
- Functional testing, calibration, debugging, and safety checks remain part of development; no physical capability is considered complete until tested.

## Operator control and safety

- Provide a laptop dashboard and handheld game controller for manual driving.
- Include a basic view of robot state and mapping/navigation information as autonomy is added.
- Support manual override, remote stop, communication timeout handling, watchdogs, and safe motor behavior.
- The onboard physical E-stop must disable motor drive independently of the high-level computer. Remote software stops are supplementary, not substitutes.
- Define safe test conditions; use controlled test objects for moving-obstacle tests and isolate stairs/drop-offs during early tests.
- Motor-drive disable may result in coasting; verify actual stopping behavior.

## Build completion

The project is functionally complete when the assembled robot can be manually driven safely, then map an environment, navigate to a selected destination, and respond to unexpected obstacles without continuous operator intervention. Verify behavior through practical tests; do not claim success before the corresponding hardware is built and tested.
