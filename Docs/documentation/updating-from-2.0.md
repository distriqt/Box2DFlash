# Box2DFlash 2.1a Update Notes (Updating from 2.0)

This guide summarizes the main breaking changes and new features introduced in **Box2DFlash 2.1a** compared to **2.0.x**.

## Fixtures

One of the biggest changes in 2.1 is how shapes work. Material properties of shapes — such as density, friction, restitution, sensor flag, and collision filtering — have been separated from geometric properties (radius, vertices, etc.). Material properties now live on **fixtures** (`b2Fixture` / `b2FixtureDef`), while geometry remains in **shapes** (`b2Shape`).

After creating a body, create a `b2FixtureDef` for the material properties, assign a shape to it, and call `b2Body.CreateFixture`:

```actionscript
var fd:b2FixtureDef = new b2FixtureDef();
fd.density = 1.0;
fd.shape = new b2CircleShape(5.0);
var fixture:b2Fixture = myBody.CreateFixture(fd);
```

For convenience, `b2Body.CreateFixture2` lets you skip creating a `b2FixtureDef` by passing a shape and an optional density directly:

```actionscript
var fixture:b2Fixture = myBody.CreateFixture2(new b2CircleShape(5.0), 1.0);
```

Note that `b2CircleShape` and `b2PolygonShape` are instantiated and configured directly — `b2ShapeDef`, `b2CircleDef`, and `b2PolygonDef` no longer exist. Mass properties are automatically recalculated when fixtures are added or removed (you no longer need to call `SetMassFromShapes()`).

## Body Types

In 2.0, there were two types of bodies — static and dynamic — and a body's mass determined whether it was static. In 2.1, a third type has been added, **kinematic** (`b2Body.b2_kinematicBody`), for bodies that move according to their velocity without being pushed by forces or other bodies.

Because bodies default to static (`b2Body.b2_staticBody`), you must explicitly set the body's type using `b2BodyDef.type` or `b2Body.SetType()`:

```actionscript
var bd:b2BodyDef = new b2BodyDef();
bd.type = b2Body.b2_dynamicBody;
```

## Events (Contacts)

The 2.0 collision event system (`Add`, `Persist`, `Remove`, `Result`) has been replaced. Events are no longer per-contact-point, but **per-contact** (`b2Contact`), providing a manifold (`b2Manifold` / `b2WorldManifold`) containing the contact points and normal:

- `BeginContact(contact:b2Contact)` and `EndContact(contact:b2Contact)` fire when two fixtures start and stop touching, and are the only events raised for sensors.
- `PreSolve(contact:b2Contact, oldManifold:b2Manifold)` fires before the solver runs and allows disabling a contact (enabling features like one-way platforms).
- `PostSolve(contact:b2Contact, impulse:b2ContactImpulse)` fires after the solver runs and reports the resulting normal and tangent impulses.

See [Contacts](manual/08-contacts.md) and the [API Reference](../reference/index.html) for full details.

## Initialization

Version 2.1 uses a completely rewritten dynamic tree broadphase. It is no longer necessary to specify a world bounding box (`b2AABB`) when creating a `b2World` — the world is always large enough:

```actionscript
var world:b2World = new b2World(gravity, doSleep);
```

## Game Loop

`b2World.Step` now accepts separate `velocityIterations` and `positionIterations` parameters. You should also call `b2World.ClearForces()` after stepping (allowing multiple `Step` calls per game logic tick if needed for stability), and call `b2World.DrawDebugData()` when using debug drawing:

```actionscript
world.Step(timeStep, velocityIterations, positionIterations);
world.ClearForces();
world.DrawDebugData(); // if debug drawing is enabled
```

## Lifted Restrictions

Several limitations from 2.0 have been removed:

- **No world boundaries:** The dynamic tree broadphase removes the fixed world AABB and frozen-body boundary violations (`b2BoundaryListener` is no longer needed).
- **Flexible polygons:** Polygons no longer have a hard 8-vertex limit and can be arbitrarily thin (even 2-point edge polygons via `SetAsEdge`), though they must still be convex.
- **Fewer internal limits:** Many fixed internal limits have been removed, preventing unexpected assertion failures.

## Other Notable Renames

| 2.0 API | 2.1 API |
| --- | --- |
| `b2Body.CreateShape` / `DestroyShape` / `GetShapeList` | `b2Body.CreateFixture` / `CreateFixture2` / `DestroyFixture` / `GetFixtureList` |
| `b2Body.SetMassFromShapes` / `SetMass` | Automatic on fixture creation; `ResetMassData` / `SetMassData` |
| `b2Body.SetXForm` / `GetXForm` | `b2Body.SetPositionAndAngle` / `SetTransform` / `GetTransform` |
| `b2Body.WakeUp` / `IsSleeping` / `AllowSleeping` | `b2Body.SetAwake` / `IsAwake` / `SetSleepingAllowed` |
| `b2BodyDef.isSleeping` / `isBullet` | `b2BodyDef.awake` / `bullet` |
| `b2JointDef.body1` / `body2` | `b2JointDef.bodyA` / `bodyB` |
| `b2Joint.GetBody1` / `GetBody2` / `GetAnchor1` / `GetAnchor2` | `b2Joint.GetBodyA` / `GetBodyB` / `GetAnchorA` / `GetAnchorB` |
| `b2DestructionListener.SayGoodbyeShape` | `b2DestructionListener.SayGoodbyeFixture` |
| `b2World.Query(aabb, buffer, maxCount)` | `b2World.QueryAABB(callback, aabb)` |
| `b2DebugDraw.m_sprite`, `m_drawScale`, etc. | `SetSprite()`, `SetDrawScale()`, `SetFillAlpha()`, `SetLineThickness()`, `SetFlags()` |
