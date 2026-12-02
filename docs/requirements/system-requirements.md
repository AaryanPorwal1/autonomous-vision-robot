# System Requirements Specification

**Document ID:** SRS-P0-001
**Date:** 2026-12-01
**Revision:** 1.0
**Phase:** Phase Zero — Requirements and Feasibility
**Status:** Approved working requirements baseline; engineering feasibility and physical verification pending.

## 1. Purpose and conventions

This concise, build-oriented baseline records approved project objectives. `P1` means mandatory, `P2` desired, and `P3` stretch. A verification method is specified for each requirement, but none of the robot's physical capabilities has been demonstrated. Requirements remain subject to engineering feasibility analysis; this document does not select hardware, software frameworks, or communications protocols.

## 2. Project constraints and development objectives

| ID | Priority | Requirement / target | Verification method |
|---|---|---|---|
| REQ-PRJ-001 | P1 | Total project spending, including tools and materials, shall not exceed **$750**; this is a ceiling, not a spending target. | Track actual and committed costs against the budget. |
| REQ-PRJ-002 | P1 | Plan development for approximately **10 months**. | Review dated project records against the plan. |
| REQ-PRJ-003 | P1 | Plan approximately **8 hours/week** during school and **12 hours/week** during breaks. | Review work logs against the schedule assumptions. |
| REQ-PRJ-004 | P1 | Use **Onshape** for mechanical CAD. | Review design records and version links. |
| REQ-PRJ-005 | P1 | Manufacture primarily by **3D printing and manual assembly**. | Inspect the manufacturing and assembly record. |
| REQ-PRJ-006 | P1 | Plan around the currently available temperature-controlled soldering iron and multimeter. | Confirm required work can be completed with documented tools or revise feasibility. |
| REQ-PRJ-007 | P1 | Target operation in indoor environments and on dry concrete. | Exercise acceptance tests in documented representative environments. |
| REQ-PRJ-008 | P1 | Keep documentation concise, traceable, maintainable, and build-oriented. | Review records for source, units, status, and actionable engineering content. |
| REQ-PRJ-009 | P1 | Exclude identifying residential information from public project records. | Review published documents and media for identifying content before release. |
| REQ-PRJ-010 | P1 | Prioritize building and programming a functional autonomous mobile robot, physical integration, and practical testing over formal research deliverables. | Review phase plans and milestone evidence. |
| REQ-PRJ-011 | P1 | Make uncertainty-aware sensor fusion the primary advanced software feature. | Review the implemented system and practical evaluation when developed. |

## 3. Mechanical and drivetrain requirements

| ID | Priority | Requirement / target | Verification method |
|---|---|---|---|
| REQ-MEC-001 | P1 | Use an approximately **300 × 300 mm** chassis footprint as a flexible baseline, not a strict maximum. | Measure the completed chassis and compare against approved packaging dimensions. |
| REQ-MEC-002 | P2 | Target overall height **≤ 300 mm**, subject to component packaging. | Measure assembled robot height. |
| REQ-MEC-003 | P1 | Target operating mass **4–6 kg**, with a maximum of **6 kg**, including the **1 kg payload**. | Weigh the operating robot with the specified payload. |
| REQ-MEC-004 | P1 | Carry a **1 kg payload** within the operating-mass limit. | Load the robot and verify mass and basic operation. |
| REQ-MEC-005 | P1 | Traverse a representative **10 mm floor transition**. | Repeatedly drive over a measured transition under the defined test load. |
| REQ-MEC-006 | P2 | Provide ground clearance **≥ 15 mm** where compatible with characterized terrain. | Measure minimum clearance on the assembled robot. |
| REQ-MEC-007 | P1 | Navigate a passage at least **600 mm** wide. | Run a defined passage traversal and record contact, clearance, and completion. |
| REQ-MEC-008 | P2 | Investigate navigation through passages narrower than **600 mm** if feasible. | Test progressively narrower measured passages after baseline validation. |
| REQ-MEC-009 | P1 | Use a **differential-drive** drivetrain. | Inspect the assembled drivetrain and verify independent left/right actuation. |
| REQ-MEC-010 | P1 | Limit initial maximum operating-speed target to **0.6 m/s**. | Measure speed under representative conditions and confirm configured limit. |
| REQ-MEC-011 | P3 | Retain **1.79 m/s (4 mph)** as a stretch goal only; it shall not compromise cost, safety, or initial operating performance. | Reassess feasibility and verify safe controlled operation before any higher-speed use. |
| REQ-MEC-012 | P1 | Begin physical motion testing at approximately **0.3 m/s or lower as necessary**. | Measure initial test speed and document the controlled test setup. |
| REQ-MEC-013 | P1 | Provide controlled linear acceleration suitable for navigation. | Measure commanded and achieved acceleration during a controlled motion test. |
| REQ-MEC-014 | P2 | Target linear acceleration **≥ 0.5 m/s²** if practical. | Measure acceleration on a level test surface under representative load. |
| REQ-MEC-015 | P1 | At initial operating speed, target braking deceleration of at least **0.8 m/s²**. | Measure stopping behavior on each tested surface and report repeatability and conditions. |
| REQ-MEC-016 | P1 | Support in-place differential-drive rotation. | Command an in-place turn on each supported surface and inspect path and displacement. |
| REQ-MEC-017 | P2 | Target rotation rate **≥ 90 degrees/s** if practical. | Measure angular rate during a controlled turn. |
| REQ-MEC-018 | P1 | Support operation on level surfaces. | Verify operation on a measured level test surface. |
| REQ-MEC-019 | P3 | Investigate operation on slopes up to **5 degrees**. | Measure slope and test under controlled load and speed after level testing. |
| REQ-MEC-020 | P1 | Provide stable closed-loop wheel-velocity tracking. | Compare commanded and measured wheel velocities during steady-state tests. |
| REQ-MEC-021 | P2 | Target steady-state wheel-velocity error **≤ 5%**. | Calculate steady-state error from logged commands and measurements. |
| REQ-MEC-022 | P1 | Support **wood, medium-pile carpet, low-pile carpet, and concrete**. | Run the same documented motion checks on all four characterized surfaces. |

## 4. Electrical and embedded requirements

| ID | Priority | Requirement / target | Verification method |
|---|---|---|---|
| REQ-EMB-001 | P1 | Use an onboard rechargeable battery as the power source. | Inspect the final power architecture and recharge the installed battery. |
| REQ-EMB-002 | P1 | Operate for at least **30 minutes** under a documented representative load. | Time a representative operating run from full charge to the defined low-battery response. |
| REQ-EMB-003 | P2 | Target at least **60 minutes** runtime if feasible. | Repeat the representative-load runtime test. |
| REQ-EMB-004 | P1 | Use an **SBC plus microcontroller** computing architecture. | Inspect the integrated computing and control architecture. |
| REQ-EMB-005 | P1 | Manufacture a custom controller and power/interface PCB using selected modules; prototype with development modules before PCB manufacture. | Review prototype evidence, schematic/layout, and assembled-board integration tests. |
| REQ-EMB-006 | P2 | Increase component integration on the custom PCB where practical. | Review final PCB integration against the prototype implementation. |
| REQ-EMB-007 | P1 | Update motor control at **≥ 50 Hz**. | Measure update intervals from timestamped control records or instrumentation. |
| REQ-EMB-008 | P2 | Target motor-control update frequency **≥ 100 Hz**. | Measure update intervals under representative compute load. |
| REQ-EMB-009 | P1 | Detect motion-command loss within **250 ms**. | Remove command updates under controlled conditions and measure detection latency. |
| REQ-EMB-010 | P2 | Reduce command-loss detection latency below **250 ms** where practical. | Measure and document detection latency during fault injection. |
| REQ-EMB-011 | P1 | Protect the battery against applicable voltage and current limits. | Review protection design and test responses using controlled, safe procedures. |
| REQ-EMB-012 | P1 | Provide overcurrent protection. | Inspect design and verify protection response using an appropriate safe test. |
| REQ-EMB-013 | P1 | Provide reverse-polarity protection. | Inspect design and verify protection without exposing components to unsafe damage. |
| REQ-EMB-014 | P1 | Report battery voltage and system faults. | Inject or simulate documented fault conditions and confirm telemetry. |
| REQ-EMB-015 | P2 | Provide detailed current monitoring. | Compare reported current against a suitable independent measurement. |
| REQ-EMB-016 | P1 | Provide an onboard physical emergency stop that disables motor drive independently of the high-level computer. | Inspect the hardware path and test motor-drive disable with the high-level computer unavailable. |

No processor, battery, microcontroller, motor, motor driver, or communication protocol is selected by this baseline.

## 5. Localization and sensor fusion requirements

| ID | Priority | Requirement / target | Verification method |
|---|---|---|---|
| REQ-LOC-001 | P1 | Normal operation shall not require external cameras or infrastructure-dependent fiducial markers. | Demonstrate onboard operation with external infrastructure unavailable. |
| REQ-LOC-002 | P1 | Support localization across all four characterized surfaces. | Compare estimates against external ground truth on each surface. |
| REQ-LOC-003 | P1 | Limit endpoint localization error to **100 mm** over a defined **5 m** course. | Compare the final estimated position with independently measured ground truth. |
| REQ-LOC-004 | P2 | Target endpoint localization error **≤ 50 mm** over the same defined course. | Repeat the ground-truth comparison after the P1 target is evaluated. |
| REQ-LOC-005 | P1 | Maintain a stable heading estimate. | Compare estimated heading with independent angular ground truth during a defined course. |
| REQ-LOC-006 | P2 | Target heading error **≤ 3 degrees**. | Calculate heading error from synchronized estimates and ground truth. |
| REQ-LOC-007 | P1 | Update the estimated robot state at **≥ 30 Hz**. | Measure timestamped state-update intervals. |
| REQ-LOC-008 | P1 | Maintain and use state uncertainty in localization/fusion outputs. | Inspect uncertainty outputs and verify they affect the documented estimator behavior. |
| REQ-LOC-009 | P1 | Detect unreliable or missing sensor measurements and handle measurement recovery. | Disconnect, suppress, or degrade an input under controlled tests; verify detection and recovery behavior. |
| REQ-LOC-010 | P2 | Develop reliability-aware sensor weighting or adaptive uncertainty handling. | Compare documented estimator behavior under controlled sensor-quality changes. |
| REQ-LOC-011 | P1 | Compare encoder-only localization with fused localization using practical tests after the robot is operational; no predetermined percentage improvement or formal research study is required. | Run comparable courses and report observations, conditions, and limitations. |
| REQ-LOC-012 | P1 | External measurement equipment may provide experimental ground truth but shall not be required for normal autonomous operation. | Demonstrate normal operation with external measurement equipment disconnected. |

## 6. Perception and mapping requirements

| ID | Priority | Requirement / target | Verification method |
|---|---|---|---|
| REQ-PER-001 | P1 | Provide onboard RGB camera and LiDAR perception hardware. | Inspect integrated sensors and verify data is available onboard. |
| REQ-PER-002 | P1 | Support perception under bright and dim indoor conditions. | Run a documented perception check under recorded bright and dim conditions. |
| REQ-PER-003 | P2 | Improve perception robustness to lighting variation. | Compare documented results across the defined lighting conditions. |
| REQ-PER-004 | P1 | Calibrate camera intrinsic and extrinsic parameters. | Record calibration procedure and verify calibration outputs against the selected validation checks. |
| REQ-PER-005 | P1 | Generate a map of a previously unknown environment. | Start without a prior map and inspect the resulting map against the documented course. |
| REQ-PER-006 | P2 | Save and reload generated maps. | Save a map, restart the system, reload it, and confirm consistency. |
| REQ-PER-007 | P1 | Generate an online 2D occupancy map. | Inspect map output during a live mapping run. |
| REQ-PER-008 | P1 | Use a map resolution sufficient for safe navigation. | Demonstrate safe navigation on a defined course and record configured resolution. |
| REQ-PER-009 | P2 | Target occupancy-grid resolution **≤ 50 mm per cell**. | Inspect map configuration and verify the represented cell size. |
| REQ-PER-010 | P1 | Update the local map in real time. | Measure update behavior while moving past known test objects. |
| REQ-PER-011 | P2 | Target local-map update frequency **≥ 5 Hz**. | Measure timestamped map updates under representative load. |
| REQ-PER-012 | P1 | Provide functional real-time camera processing. | Demonstrate live processing while recording update intervals and conditions. |
| REQ-PER-013 | P2 | Target camera-processing frequency **≥ 10 Hz**. | Measure timestamped processing updates under representative load. |
| REQ-PER-014 | P1 | Detect representative static and dynamic obstacles. | Test against documented stationary and controlled moving test objects. |
| REQ-PER-015 | P2 | Detect selected low-profile obstacles. | Test against specified low-profile test objects and record detection limits. |
| REQ-PER-016 | P1 | Document limitations of horizontally mounted 2D LiDAR: transparent objects, low-profile obstacles, overhangs, and drop-offs may not be reliably detected. | Review sensing design and hazard controls against these stated limitations. |

The sensing architecture remains open for later development.

## 7. Autonomous navigation requirements

| ID | Priority | Requirement / target | Verification method |
|---|---|---|---|
| REQ-NAV-001 | P1 | Navigate autonomously to a selected destination. | Run a defined start-to-goal course without manual motion commands. |
| REQ-NAV-002 | P1 | Navigate passages at least **600 mm** wide. | Run the documented passage traversal and verify completion without contact. |
| REQ-NAV-003 | P1 | Reach the goal within **100 mm** of its defined location. | Measure endpoint error against independent ground truth. |
| REQ-NAV-004 | P2 | Target goal-position error **≤ 50 mm**. | Repeat the goal-position test with the same measurement method. |
| REQ-NAV-005 | P1 | Avoid representative static obstacles. | Run acceptance trials with defined stationary obstacle geometry and placement. |
| REQ-NAV-006 | P1 | Avoid representative dynamic obstacles. | Run controlled trials with moving test objects, not people during early development. |
| REQ-NAV-007 | P2 | Investigate predictive handling of obstacle motion. | Compare the planner response with documented moving-object trajectories. |
| REQ-NAV-008 | P1 | Safely stop or autonomously replan when a path is blocked. | Block a planned route and verify stopping or recovery behavior. |
| REQ-NAV-009 | P1 | Achieve at least **90%** success across defined acceptance trials. | Report successes and total trials using a protocol fixed before testing. |
| REQ-NAV-010 | P2 | Target at least **95%** success across the same defined acceptance trials. | Repeat the defined trial set and calculate the success rate. |
| REQ-NAV-011 | P1 | Have zero physical collisions during acceptance tests. | Record each trial and inspect for contact or collision events. |
| REQ-NAV-012 | P1 | Respond to an obstacle within **200 ms** during defined initial-speed tests. | Measure obstacle-detection-to-response latency with synchronized records. |
| REQ-NAV-013 | P1 | Provide functional global path planning. | Plan a route on a defined map and verify it reaches the selected goal without prohibited regions. |
| REQ-NAV-014 | P2 | Target global planning time **≤ 500 ms** on defined maps. | Measure planning latency on the documented map set and compute platform. |
| REQ-NAV-015 | P1 | Replan locally in a timely way when obstacles or route conditions change. | Introduce a controlled route change and verify the response. |
| REQ-NAV-016 | P2 | Target local replanning frequency **≥ 10 Hz**. | Measure timestamped local-plan updates under representative load. |
| REQ-NAV-017 | P1 | Avoid prohibited terrain, including stairs and significant drop-offs, within explicitly defined operating limits. | Verify terrain boundaries and test the documented detection/avoidance response in a controlled safe setup. |
| REQ-NAV-018 | P1 | Define obstacle geometry, movement, surface, speed, course length, and success criteria before claiming navigation compliance. | Review the test record for these predeclared conditions and criteria. |

## 8. Laptop operator dashboard and controller

### Dashboard functions

| ID | Priority | Requirement / target | Verification method |
|---|---|---|---|
| REQ-UI-001 | P1 | Show a live occupancy-grid map. | Inspect dashboard updates during mapping. |
| REQ-UI-002 | P1 | Show live RGB camera visualization. | Confirm live image updates while the camera is operating. |
| REQ-UI-003 | P1 | Show current robot position and heading. | Compare displayed pose with available test ground truth. |
| REQ-UI-004 | P1 | Visualize the planned path. | Compare displayed path with the active planner output. |
| REQ-UI-005 | P1 | Allow destination selection on the map. | Select a destination and verify it is accepted by navigation. |
| REQ-UI-006 | P1 | Provide a manual override control. | Activate override during autonomous motion and verify arbitration. |
| REQ-UI-007 | P1 | Provide a remote emergency-stop command. | Issue the remote stop and verify the safe-stop response; this does not replace physical E-stop. |
| REQ-UI-008 | P1 | Support a standard handheld game controller connected to the operator's laptop. | Connect the controller and verify input is received and can command manual operation. |
| REQ-UI-009 | P1 | Show battery and connection status. | Change connection and battery-status inputs and verify display behavior. |
| REQ-UI-010 | P1 | Show robot velocity and operating mode. | Compare displayed values with the active state and command records. |
| REQ-UI-011 | P2 | Visualize localization uncertainty. | Change estimator uncertainty in a controlled test and verify the display responds. |
| REQ-UI-012 | P2 | Show motor current and system diagnostics. | Compare displayed diagnostics with available telemetry and injected test conditions. |
| REQ-UI-013 | P2 | Show historical robot trajectory. | Complete a run and compare the displayed history with recorded pose data. |
| REQ-UI-014 | P3 | Record and replay navigation sessions. | Record a session and verify replay reproduces its logged sequence. |

### Interface performance and stale data

| ID | Priority | Requirement / target | Verification method |
|---|---|---|---|
| REQ-UI-015 | P2 | Target camera stream display of at least **10 FPS**. | Measure displayed frame timestamps during a representative session. |
| REQ-UI-016 | P2 | Target map visualization refresh of at least **5 Hz**. | Measure displayed map refresh timestamps. |
| REQ-UI-017 | P1 | Update planned-path visualization following replanning. | Trigger replanning and confirm the displayed path changes. |
| REQ-UI-018 | P2 | Target handheld-controller input processing of at least **50 Hz**. | Measure processed input timestamps under representative load. |
| REQ-UI-019 | P2 | Target manual-override response of no more than **200 ms**. | Measure override-input-to-motion-response latency. |
| REQ-UI-020 | P1 | Visibly indicate stale or lost telemetry. | Interrupt or delay telemetry and verify a clear stale/lost indication. |
| REQ-UI-021 | P1 | Initiate safe stopping following operator connection failure. | Interrupt the operator connection during controlled motion and measure response. |

### Manual control and command arbitration

| ID | Priority | Requirement / target | Verification method |
|---|---|---|---|
| REQ-CTL-001 | P1 | Map left joystick Y-axis to forward/reverse velocity. | Verify direction and scaling in a restrained low-speed test. |
| REQ-CTL-002 | P1 | Map right joystick X-axis to angular velocity. | Verify turn direction and scaling in a restrained low-speed test. |
| REQ-CTL-003 | P1 | Require the left trigger as a hold-to-enable manual-driving input. | Release the trigger during controlled motion and verify safe stopping. |
| REQ-CTL-004 | P1 | Provide an A-button request for manual control. | Request manual control and verify arbitration state. |
| REQ-CTL-005 | P1 | Map the B button to remote stop. | Press B during a controlled test and verify stop handling. |
| REQ-CTL-006 | P2 | Allow bumpers to provide optional speed adjustment. | Verify bounded speed adjustment if implemented. |
| REQ-CTL-007 | P1 | Apply motion-source priority: emergency stop/critical faults, manual operator, autonomous navigation, then idle. | Exercise each source conflict in a controlled test and verify the priority order. |
| REQ-CTL-008 | P1 | Manual override shall interrupt autonomous motion during normal operation but never override emergency stops or critical safety faults. | Request manual override during autonomous motion and with a simulated critical stop condition. |
| REQ-CTL-009 | P1 | Releasing manual enable or losing controller connection shall initiate safe stopping. | Release the enable input and separately disconnect the controller during controlled motion. |
| REQ-CTL-010 | P1 | Resume autonomous motion only after explicit operator authorization. | Interrupt autonomy, restore conditions, and verify motion remains idle until authorization. |
| REQ-CTL-011 | P1 | Permit only one active motion-command source at a time. | Submit competing source commands and verify only the highest-priority authorized source controls motion. |

The proposed controller mapping may be revised during implementation; any revision must preserve the safety and arbitration requirements.

## 9. Safety requirements

| ID | Priority | Requirement / target | Verification method |
|---|---|---|---|
| REQ-SAF-001 | P1 | Provide an independent onboard physical emergency stop that disables motor drive without relying on the high-level computer. | Test hardware-level motor-drive disable with the high-level computer unavailable. |
| REQ-SAF-002 | P1 | Provide dashboard and controller remote-stop commands. | Issue each remote command independently and verify the safe-stop response. |
| REQ-SAF-003 | P1 | Stop safely following communication failure. | Interrupt each relevant control communication path during controlled low-speed operation. |
| REQ-SAF-004 | P1 | Respond safely to critical sensor failure. | Simulate loss or invalidity of each safety-relevant sensor and verify the defined response. |
| REQ-SAF-005 | P1 | Provide appropriate low-battery behavior. | Lower battery state under controlled conditions and verify warning and safe response thresholds. |
| REQ-SAF-006 | P1 | Prevent unintended motor movement during startup. | Power-cycle through documented startup conditions and verify zero unintended motion. |
| REQ-SAF-007 | P1 | Provide configurable speed limits. | Configure and measure multiple allowed limits; verify commands cannot exceed the active limit. |
| REQ-SAF-008 | P1 | Do not automatically restart motion after emergency-stop activation. | Activate and release E-stop; verify no motion resumes without reset and authorization. |
| REQ-SAF-009 | P1 | Require explicit reset and authorization before restarting after emergency-stop activation. | Verify reset and authorization sequence in controlled tests. |
| REQ-SAF-010 | P1 | Physically isolate stairs and drop-offs during early testing. | Inspect and document test-area barriers before each early test session. |
| REQ-SAF-011 | P1 | Use test objects, not people, for controlled dynamic-obstacle tests during early development. | Review the test setup and records before running dynamic-obstacle trials. |
| REQ-SAF-012 | P1 | Distinguish remote software stop from independent physical emergency stop; remote stop is not a substitute for hardware-level disable. | Review architecture and demonstrate the physical E-stop independently. |
| REQ-SAF-013 | P1 | Verify actual stopping behavior when motor drive is disabled; coasting may occur instead of active braking. | Measure stop distance and deceleration after motor-drive disable on each relevant surface. |
| REQ-SAF-014 | P1 | Treat these as project-level requirements, not claims of compliance with industrial robotics safety standards. | Review project claims and published materials for unsupported compliance statements. |

## 10. Development sequence

Build and integrate iteratively. The first major functional milestone is a manually controlled physical robot.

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

Do not delay construction for extensive simulation, formal research, or unnecessarily detailed documentation.

## 11. Final physical acceptance checklist

All items remain **unchecked** because the robot has not been built. Proposed targets are not verified capabilities.

- [ ] Operate on all four characterized surface types.
- [ ] Carry a 1 kg payload within the specified operating mass.
- [ ] Operate for at least 30 minutes under representative load.
- [ ] Navigate through a 600 mm passage.
- [ ] Traverse a representative 10 mm floor transition.
- [ ] Generate a map of a previously unknown environment.
- [ ] Display the map, camera feed, and planned path on a laptop.
- [ ] Navigate autonomously to a selected destination.
- [ ] Avoid representative static and dynamic obstacles.
- [ ] Achieve endpoint localization error no greater than 100 mm over a defined 5 m course.
- [ ] Support game-controller driving and manual override.
- [ ] Safely respond to emergency stops and communication failures.
- [ ] Operate using a custom-designed controller PCB.
- [ ] Operate within the custom-designed and manufactured chassis.

Use concise, repeatable practical tests: measure mass and dimensions; time runtime; measure passage, transition, speed, and endpoint performance; inspect map and dashboard behavior; use controlled test objects for obstacle trials; and verify stop/fault responses in a controlled area. Define test conditions and success criteria before claiming compliance.

## 12. Open engineering work

Approved objectives still require feasibility analysis, component selection in later phases, design, integration, and physical verification. The next Phase Zero task is drivetrain speed calculation, followed by torque/power analysis and feasibility assessment. No requirement in this baseline is evidence that a capability has already been implemented or verified.
