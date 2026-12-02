# Operating Environment Characterization

**Document ID:** ENV-P0-001
**Date:** 2026-12-01
**Revision:** 1.0
**Project Phase:** Phase Zero — Requirements and Feasibility
**Measurement equipment:** Tape measure
**Status:** Preliminary environmental characterization

## 1. Objective

Characterize representative indoor operating environments to establish mechanical, drivetrain, perception, localization, and navigation requirements for an autonomous mobile robot.

## 2. Passage Geometry

| Passage ID | Measured width (mm) | Clearance per side for a 300 mm robot (mm) |
|---|---:|---:|
| P-001 | 901.7 | 300.85 |
| P-002 | 1193.8 | 446.90 |
| P-003 | 609.6 | 154.80 |
| P-004 | 1397.0 | 548.50 |

Minimum measured passage width: 609.6 mm.

Proposed minimum navigable passage width: 600 mm.

## 3. Surface Characteristics

| Surface ID | Surface | Characteristics |
|---|---|---|
| SUR-01 | Wood | Slick, clean, continuous surface |
| SUR-02 | Medium-pile carpet | Approximately 10 mm pile height, semi-firm, variable compression |
| SUR-03 | Low-pile carpet | Approximately 2 mm pile height, firm, minimal compression |
| SUR-04 | Concrete | Rough surface, small surface holes ranging from 2 to 10 mm |

Surface-specific traction, rolling resistance, vibration, and localization uncertainty will be experimentally characterized after drivetrain development.

### Representative Surface Photographs

The following sanitized photographs document representative surface texture. Original room photographs and location-specific measurements are excluded from this public repository for privacy reasons.

- **SUR-01: Wood**

  ![SUR-01: Wood](../../media/photos/environment/sur-01-wood.jpg)

- **SUR-02: Medium-pile carpet**

  ![SUR-02: Medium-pile carpet](../../media/photos/environment/sur-02-medium-pile-carpet.jpg)

- **SUR-03: Low-pile carpet**

  ![SUR-03: Low-pile carpet](../../media/photos/environment/sur-03-low-pile-carpet.jpg)

- **SUR-04: Concrete**

  ![SUR-04: Concrete](../../media/photos/environment/sur-04-concrete.jpg)

## 4. Floor Transitions

Maximum measured transition height: 5 mm.

Reported horizontal gap: 0 mm.

Proposed obstacle traversal target: 10 mm.

The proposed target provides additional robustness beyond the observed transition height.

Additional rug edges and concrete joints have not been quantitatively characterized.

## 5. Slope

The intended operating environments were reported to be flat.

A nominal slope of 0 degrees is assumed for initial analysis. No calibrated slope measurements were performed.

## 6. Preliminary Geometric Analysis

Assume a rectangular chassis measuring 300 mm by 300 mm, with a centered rotation axis and no protruding components.

### Passage clearance

$$
C = \frac{W_p-W_r}{2}
$$

For the minimum measured passage width:

$$
C = \frac{609.6-300}{2}=154.8\text{ mm}
$$

### Swept turning diameter

$$
D=\sqrt{L^2+W^2}
$$

$$
D=\sqrt{300^2+300^2}=424.26\text{ mm}
$$

The remaining clearance per side during an ideal centered rotation is:

$$
C_{\mathrm{turn}}=\frac{609.6-424.26}{2}=92.67\text{ mm}
$$

Dedicated turning spaces were not measured. Turning feasibility was assessed geometrically under idealized assumptions. The preliminary chassis dimensions are geometrically compatible with the narrowest measured passage under idealized conditions.

Actual turning performance remains subject to experimental verification.

## 7. Representative Obstacles

The operating environment contains:

- Narrow furniture supports approximately 108 mm wide.
- Large rectangular and L-shaped obstacles.
- Circular obstacles approximately 318 mm in diameter.
- Movable furniture and doors.
- Moving pedestrians.
- Small rolling objects.
- Transparent and reflective surfaces.
- Low-profile obstacles and furniture overhangs.

Stairs and significant drop-offs are excluded from the intended operating area and must be treated as prohibited terrain.

## 8. Lighting Conditions

Qualitatively observed conditions include:

- Bright indoor illumination.
- Dim indoor illumination.
- Shadows.
- Reflective floor surfaces.
- Featureless walls.
- Repetitive surface textures.

Illuminance and exposure characteristics have not been quantitatively measured.

## 9. Engineering Implications

The robot should support:

- Navigation through passages approximately 600 mm wide.
- Operation on multiple rigid and compressible surfaces.
- In-place differential-drive rotation.
- Traversal of small floor-height discontinuities.
- Static and dynamic obstacle avoidance.
- Robust localization under surface-dependent odometry uncertainty.
- Perception under variable indoor lighting.
- Safe behavior around prohibited terrain.

## 10. Limitations

- Environmental dimensions were collected manually using a tape measure.
- Measurement uncertainty was not formally quantified.
- Turning calculations assume ideal centered rotation.
- No friction or rolling resistance coefficients were measured.
- No calibrated lighting measurements were performed.
- Additional transition geometries may require characterization.
- Proposed requirements have not been experimentally verified.

## 11. Conclusion

The measured operating environment supports continued development of a mobile robotic platform with an approximately 300 mm chassis. Preliminary geometric feasibility has been established, while drivetrain sizing, surface-dependent performance, perception capabilities, and navigation accuracy require further engineering analysis.

Original room photographs and location-specific measurements are excluded from this public repository for privacy reasons. Only the sanitized representative surface photographs above are included.
