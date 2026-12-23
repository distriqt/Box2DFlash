# 10. Settings

## About

Global engine constants, tolerances, and mixing functions live in `Box2D.Common.b2Settings`. Because Box2D operates on floating-point numbers, these tolerances keep the solver stable and performant.

## Tolerances

The tolerances in `b2Settings` are tuned for MKS (meters–kilograms–seconds) units (see [API Design — Units](03-api-design.md#units)). Key settings include:

| Setting | Default | Description |
| --- | --- | --- |
| `b2_linearSlop` | `0.005` m | Small length tolerance used for collision and constraint solving |
| `b2_angularSlop` | `2°` (radians) | Small angular tolerance used for constraint solving |
| `b2_polygonRadius` | `2 * b2_linearSlop` | Skin radius around polygon/edge shapes for continuous collision |
| `b2_velocityThreshold` | `1.0` m/s | Minimum relative velocity for elastic bounce (slower impacts are inelastic) |
| `b2_maxLinearCorrection` | `0.2` m | Maximum linear position correction per step to prevent overshoot |
| `b2_maxAngularCorrection` | `8°` (radians) | Maximum angular position correction per step |
| `b2_maxTranslation` | `2.0` m | Maximum linear displacement per time step |
| `b2_maxRotation` | `0.5 * π` | Maximum angular displacement per time step |
| `b2_timeToSleep` | `0.5` s | Duration a body must remain still before sleeping |
| `b2_linearSleepTolerance` | `0.01` m/s | Maximum linear speed for a body to be eligible to sleep |
| `b2_angularSleepTolerance` | `2° / s` | Maximum angular speed for a body to be eligible to sleep |

`b2Settings` also defines `b2MixFriction(friction1, friction2)` and `b2MixRestitution(restitution1, restitution2)`, which you can customize if you are building Box2DFlash from source.

## Assertions

`b2Settings.b2Assert(condition:Boolean)` throws `"Assertion Failed"` if violated. In performance-critical paths, many internal assert calls are commented out in release builds of Box2DFlash.

---

Previous: [9. Loose Ends](09-loose-ends.md) | Next: [11. Rendering](11-rendering.md)
