# Calculation: Preliminary Stopping-Distance Analysis

## Document control

- **Calculation ID:** CALC-P0-001
- **Revision:** 1.0
- **Date:** 2026-12-01
- **Status:** Preliminary theoretical analysis

## Objective

Estimate the minimum forward clearance needed to stop before a stationary obstacle at several operating speeds. This is a theoretical model, not a measured safe stopping distance.

## Assumptions

- Level ground.
- Successful obstacle detection.
- Constant initial velocity during the response interval.
- Constant braking deceleration after braking begins.
- Response latency, \(t_r = 0.2\ \mathrm{s}\).
- Braking deceleration magnitude, \(a = 0.8\ \mathrm{m/s^2}\).
- Illustrative additional clearance margin, \(d_m = 0.15\ \mathrm{m}\).
- Stationary obstacle.
- Distance is measured from the robot's leading edge.

The response latency, braking deceleration, and margin are preliminary targets or assumptions, not measured values.

## Known variables and units

| Variable | Description | Value | Units | Source or basis |
|---|---|---:|---|---|
| \(v\) | Initial forward velocity | 0.30, 0.60, 1.00, 1.79 | m/s | Example operating points |
| \(t_r\) | Response latency | 0.2 | s | Preliminary assumption |
| \(a\) | Braking deceleration magnitude | 0.8 | m/s² | Preliminary target/assumption |
| \(d_m\) | Additional illustrative clearance margin | 0.15 | m | Preliminary assumption |
| \(d_r\) | Reaction distance | Calculated | m | \(v t_r\) |
| \(d_b\) | Braking distance | Calculated | m | \(v^2/(2a)\) |
| \(d_{\mathrm{stop}}\) | Theoretical stopping distance | Calculated | m | \(d_r+d_b\) |
| \(d_{\mathrm{clearance}}\) | Modeled clearance including margin | Calculated | m | \(d_{\mathrm{stop}}+d_m\) |

## Governing equations

Reaction distance:

$$
d_r=vt_r
$$

Braking distance:

$$
d_b=\frac{v^2}{2a}
$$

Total theoretical stopping distance:

$$
d_{\mathrm{stop}}=vt_r+\frac{v^2}{2a}
$$

Modeled clearance including additional margin:

$$
d_{\mathrm{clearance}}=vt_r+\frac{v^2}{2a}+d_m
$$

Here, \(v\) is initial velocity in metres per second, \(t_r\) is response latency in seconds, \(a\) is the positive magnitude of braking deceleration in metres per second squared, and \(d_m\) is an illustrative clearance margin in metres. All distances are in metres.

## Mathematical derivation

At \(v=0.6\ \mathrm{m/s}\):

$$
d_r=(0.6\ \mathrm{m/s})(0.2\ \mathrm{s})=0.12\ \mathrm{m}
$$

$$
d_b=\frac{(0.6\ \mathrm{m/s})^2}{2(0.8\ \mathrm{m/s^2})}
=\frac{0.36}{1.6}\ \mathrm{m}
=0.225\ \mathrm{m}
$$

$$
d_{\mathrm{stop}}=0.12+0.225=0.345\ \mathrm{m}
$$

$$
d_{\mathrm{clearance}}=0.345+0.15=0.495\ \mathrm{m}
$$

## Results

| Velocity (m/s) | Reaction distance (m) | Braking distance (m) | Stopping distance (m) | Clearance including margin (m) |
|---:|---:|---:|---:|---:|
| 0.30 | 0.060 | 0.05625 | 0.11625 | 0.26625 |
| 0.60 | 0.120 | 0.22500 | 0.34500 | 0.49500 |
| 1.00 | 0.200 | 0.62500 | 0.82500 | 0.97500 |
| 1.79 | 0.358 | 2.00256 | 2.36056 | 2.51056 |

Values were independently recalculated from the governing equations using \(t_r=0.2\ \mathrm{s}\), \(a=0.8\ \mathrm{m/s^2}\), and \(d_m=0.15\ \mathrm{m}\). At 1.79 m/s, the modeled stopping distance is \(2.36056/0.345 \approx 6.84\) times the 0.6 m/s result, or almost seven times greater.

## Uncertainty and limitations

This model does not establish actual safe stopping distances. It does not account for:

- Moving obstacles.
- Wheel slip.
- Sensor failures.
- Localization uncertainty.
- Variable surface traction.
- Motor braking characteristics.
- Communication delays beyond the assumed response time.
- Inclined surfaces.

The response latency, braking deceleration, and clearance margin are preliminary engineering targets or assumptions, not measured values. Actual stopping behavior must be experimentally validated.

## Engineering implications

- Initially test at approximately 0.3 m/s or lower.
- Increase speed only after validating braking and perception performance.
- Use 0.6 m/s as the initial maximum operating-speed target.
- Retain approximately 4 mph (1.79 m/s) as a stretch goal.
- Account for the substantial increase in modeled stopping distance before considering higher speeds.

## References

- [System requirements, including speed and braking targets](../requirements/system-requirements.md)
- [Environment characterization](../requirements/environment-characterization.md)
