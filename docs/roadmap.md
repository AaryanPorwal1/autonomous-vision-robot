# Development Roadmap

Build incrementally and learn each topic when it is needed. The first major milestone is a manually controlled physical robot. No phase is complete without its completion criterion.

## Phase 1 — Component Selection (current)

- [ ] Choose a drivetrain configuration and suitable wheel diameter.
- [ ] Estimate wheel speed and motor torque needs for the intended speed and robot mass.
- [ ] Select compatible motors, gearboxes, and encoders.
- [ ] Select motor drivers, battery, charging, voltage regulation, and electrical protection.
- [ ] Select microcontroller, SBC, IMU, LiDAR, camera, connectors, wiring, fasteners, and supporting hardware.
- [ ] Check interfaces, voltage/current compatibility, packaging, availability, and cost.
- [ ] Record quantities, specifications, purchase links, status, and estimated costs in the [BOM](bom.md).

**Complete when:** A compatible, affordable, sufficiently specified component set is selected. No selections are complete yet.

## Phase 2 — Robot Design

- [ ] Design chassis, drivetrain, and motor mounts in Onshape around selected parts.
- [ ] Place battery, electronics, camera, and LiDAR; plan body and cable routing.
- [ ] Design the robot body and sensor mounts.
- [ ] Design wiring and power distribution.
- [ ] Design the microcontroller PCB in KiCad.
- [ ] Prototype and review critical circuits before PCB manufacture.
- [ ] Prepare CAD exports, drawings, and manufacturing files.
- [ ] Review fit, assembly access, safety, and serviceability.

**Complete when:** Mechanical and electrical designs are sufficiently reviewed for manufacture and assembly.

## Phase 3 — Manufacturing and Assembly

- [ ] Manufacture and print mechanical parts.
- [ ] Assemble chassis, drivetrain, motors, wheels, and encoders.
- [ ] Install sensors and computing hardware.
- [ ] Assemble electrical components and bring up the PCB or development-board prototype.
- [ ] Verify voltage levels, wiring, and power distribution.
- [ ] Test individual hardware components and electrical protection.
- [ ] Verify physical emergency stop and resolve integration issues.

**Complete when:** The robot is assembled, electrically functional, and ready for motion-control software.

## Phase 4 — Teleoperation

- [ ] Develop microcontroller firmware in C/C++.
- [ ] Implement PWM motor control and encoder processing.
- [ ] Implement closed-loop wheel velocity control and differential-drive kinematics.
- [ ] Establish microcontroller-to-SBC communication.
- [ ] Implement handheld-controller input and manual driving.
- [ ] Implement a basic operator dashboard and useful debugging telemetry.
- [ ] Implement E-stop behavior, communication timeouts, watchdogs, and safe motor handling.
- [ ] Tune and practically test drivetrain performance.

**Complete when:** The robot can be driven reliably and safely by an operator.

## Phase 5 — Autonomous Movement

- [ ] Implement wheel odometry and integrate IMU measurements.
- [ ] Add pose estimation and sensor fusion; advanced uncertainty methods are optional.
- [ ] Integrate LiDAR and camera measurements.
- [ ] Calibrate sensors and validate their alignment and data.
- [ ] Implement mapping/SLAM and an appropriate environmental representation.
- [ ] Add destination selection, path planning, and trajectory tracking.
- [ ] Add static and moving obstacle avoidance and dynamic replanning.
- [ ] Integrate autonomous operation with the dashboard.
- [ ] Improve reliability through practical testing and iteration.

**Complete when:** The robot can map an environment, navigate to a selected destination, and respond to unexpected obstacles without continuous operator intervention.
