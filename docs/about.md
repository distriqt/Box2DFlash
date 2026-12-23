# About Box2DFlash

Box2DFlash (also known as Box2DAS3) is an ActionScript 3 port of [Box2D](https://box2d.org/), an open-source 2D physics engine created by Erin Catto. It is primarily designed around rigid bodies and joints, and supports a wide range of features including raycasting, sensors, controllers, collision filtering, and continuous collision detection (CCD).

Version **2.1** introduces major API improvements and new features over 2.0, including:

- Unlimited world size via a dynamic tree broadphase
- Separation of collision geometry (`b2Shape`) and material properties (`b2Fixture`)
- Explicit body types: static, kinematic, and dynamic
- One-way collisions via `PreSolve` contact callbacks
- A redesigned per-contact event system (`BeginContact`, `EndContact`, `PreSolve`, `PostSolve`)
- Additional joint types (`b2LineJoint`, `b2WeldJoint`, `b2FrictionJoint`) and lifted polygon vertex limits

## Getting Started

1. Install the Box2DFlash SWC or source package (or build from `Source/`), and explore the examples and testbed in `Examples/` to see how the engine is wired up.
2. Read the [Box2DFlash 2.1 User Manual](documentation/manual/index.md) to learn the core concepts and APIs—start with [Hello Box2D](documentation/manual/02-hello-box2d.md).
3. If you are migrating from an earlier release, review the [Updating from 2.0 Guide](documentation/updating-from-2.0.md).
4. Browse the [API Reference](reference/index.html) for detailed class and method documentation.
5. If you run into issues, check the [FAQs](faqs.md). Because Box2DFlash closely mirrors C++ Box2D, general Box2D articles and discussions apply directly as well.
