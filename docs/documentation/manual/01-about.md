# 1. About

Box2DFlash is a 2D rigid body simulation library for games. Programmers can use it in their games to make objects move in believable ways and make the world seem more interactive. From a game's point of view, a physics engine is a system for procedural animation — rather than manually animating every actor, you let Sir Isaac Newton do the directing.

Box2DFlash is written in ActionScript 3 and resides under the `Box2D` package namespace (`Box2D.Common`, `Box2D.Collision`, `Box2D.Dynamics`). Most types defined in the engine begin with the `b2` prefix to match the C++ version.

## Prerequisites

This manual assumes you are familiar with basic physics concepts such as mass, force, torque, and impulses. If you need a refresher, the classic rigid-body dynamics tutorials by Chris Hecker and David Baraff, as well as Wikipedia's mechanics articles, provide good foundations.

Because Box2DFlash is written in ActionScript 3 (targeting Flash Player 10+ / Adobe AIR), you should also be comfortable with AS3 classes, packages, typed variables, and `Vector.<T>`.

## Core Concepts

Box2D works with several fundamental objects, introduced briefly here and covered in detail in later chapters:

- **Rigid body (`b2Body`):** A chunk of matter so rigid that the distance between any two points on it remains constant. Throughout this manual, **body** is used interchangeably with rigid body.
- **Shape (`b2Shape`):** A 2D piece of collision geometry (such as a circle or convex polygon).
- **Fixture (`b2Fixture`):** Binds a shape to a body and adds material properties (density, friction, restitution), collision filtering, and sensor behavior. Multiple fixtures can be attached to a single body.
- **Constraint:** A physical connection that removes degrees of freedom from bodies. In 2D, a body has 3 degrees of freedom (x, y, and rotation). Pinning a body to a wall (like a pendulum) constrains it so it can only rotate around the pin, removing 2 degrees of freedom.
- **Contact constraint (`b2Contact`):** A special constraint designed to prevent penetration of rigid bodies and simulate friction and restitution. Contact constraints are created and managed automatically by Box2D.
- **Joint (`b2Joint`):** A constraint used to hold two bodies together. Box2DFlash 2.1 supports distance, revolute, prismatic, pulley, gear, mouse, line, weld, and friction joints. Many joints support **limits** and **motors**.
- **Joint limit:** Restricts the range of motion of a joint (for example, an elbow's minimum and maximum angle).
- **Joint motor:** Drives the motion of connected bodies along a joint's degrees of freedom (for example, rotating a wheel or driving an arm).
- **World (`b2World`):** A physics world is a collection of bodies, fixtures, and constraints that interact together. Box2D supports creating multiple worlds, though one world per simulation is usually sufficient.

---

Next: [2. Hello Box2D](02-hello-box2d.md)
