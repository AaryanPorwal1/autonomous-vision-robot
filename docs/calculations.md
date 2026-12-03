# Engineering Calculations

Keep only calculations that inform a design or component choice. Revisit assumptions when selected hardware and measured behavior become available. Values below are illustrative and are **not measured safe-performance data**.

## Preliminary stopping distance

This simplified estimate supports the initial low-speed operating target. It assumes level ground, successful detection of a stationary obstacle, constant speed during response, constant braking deceleration, and distance measured from the robot's front edge.

Assume response latency \(t_r=0.2\ \mathrm{s}\), braking deceleration magnitude \(a=0.8\ \mathrm{m/s^2}\), and illustrative clearance margin \(d_m=0.15\ \mathrm{m}\). These are preliminary assumptions/targets, not measured values.

$$
d_r=vt_r,\qquad d_b=\frac{v^2}{2a}
$$

$$
d_{\mathrm{stop}}=vt_r+\frac{v^2}{2a},\qquad
d_{\mathrm{clearance}}=d_{\mathrm{stop}}+d_m
$$

where \(v\) is forward velocity in m/s, \(d_r\) reaction distance, \(d_b\) braking distance, \(d_{\mathrm{stop}}\) theoretical stopping distance, and \(d_{\mathrm{clearance}}\) modeled clearance including margin (all distances in metres).

Example at \(0.6\ \mathrm{m/s}\):

$$
d_r=(0.6)(0.2)=0.12\ \mathrm{m},\quad
d_b=\frac{0.6^2}{2(0.8)}=0.225\ \mathrm{m}
$$

$$
d_{\mathrm{stop}}=0.345\ \mathrm{m},\qquad
d_{\mathrm{clearance}}=0.495\ \mathrm{m}
$$

| Speed (m/s) | Reaction (m) | Braking (m) | Stopping (m) | With margin (m) |
|---:|---:|---:|---:|---:|
| 0.30 | 0.060 | 0.05625 | 0.11625 | 0.26625 |
| 0.60 | 0.120 | 0.22500 | 0.34500 | 0.49500 |
| 1.00 | 0.200 | 0.62500 | 0.82500 | 0.97500 |
| 1.79 (about 4 mph) | 0.358 | 2.00256 | 2.36056 | 2.51056 |

At 1.79 m/s, modeled stopping distance is about 6.84 times the 0.6 m/s result. Start tests near 0.3 m/s or lower; increase speed only after braking and perception behavior are validated. Higher speed is optional.

This model excludes moving obstacles, wheel slip, sensor failure, localization uncertainty, variable traction, actual motor braking, additional communication delay, and slopes. It does not establish a safe stopping distance. Measure actual stopping behavior on the built robot before relying on it.

## Phase 1 calculations to add

- Wheel speed from selected wheel diameter and target linear velocity.
- Approximate motor output speed and torque using selected gearing, estimated mass, and rolling/acceleration assumptions.
- Power/runtime checks using selected motors and battery.

Perform these only when needed to compare candidate components; record the assumptions used.
