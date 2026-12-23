# 5. Bodies

## About

Bodies have position, angle, and velocity, and respond to forces, torques, and impulses. Bodies carry **fixtures** (and their shapes) and move them through the world. In Box2D, bodies are always **rigid bodies** — two fixtures attached to the same body never move relative to each other.

You will typically keep references to bodies you create so you can read their transforms to update display objects and destroy them when they are no longer needed.

## Body Definition

Before creating a body, configure a `b2BodyDef`. Box2D copies the data out of the definition and does not keep a reference to it, so you can reuse a `b2BodyDef` to create multiple bodies.

## Body Types

Box2DFlash 2.1 supports three body types, set via `bodyDef.type` (or changed at runtime via `body.SetType(type)`):

- **`b2Body.b2_staticBody` (default):** Zero mass, zero velocity (may be moved manually). Static bodies do not respond to forces or collisions and never collide with other static or kinematic bodies.
- **`b2Body.b2_kinematicBody`:** Zero mass, non-zero velocity set by the user (e.g. moving platforms). Kinematic bodies move according to their velocity, are not affected by forces or dynamic bodies, and collide only with dynamic bodies.
- **`b2Body.b2_dynamicBody`:** Positive mass, non-zero velocity determined by forces and collisions. Dynamic bodies collide with static, kinematic, and other dynamic bodies.

```actionscript
var bodyDef:b2BodyDef = new b2BodyDef();
bodyDef.type = b2Body.b2_dynamicBody;
```

## Mass Properties

You can establish a dynamic body's mass properties in two ways:

1. **Recommended — via fixture densities:** Give fixtures a positive `density`. Whenever a fixture is created or destroyed on a dynamic body, Box2D automatically recomputes the body's mass, center of mass, and rotational inertia.
2. **Explicitly — via `SetMassData()`:** Override mass, local center of mass, and rotational inertia directly after creating the body (see [Mass Data](#mass-data)).

## Position and Angle

Initialize the body's position and angle in `b2BodyDef` rather than creating it at the origin and teleporting it afterwards:

```actionscript
bodyDef.position.Set(0.0, 2.0);               // body origin in world coordinates
bodyDef.angle = 0.25 * b2Settings.b2_pi;      // angle in radians
```

A body has two distinct reference points:

- **Body origin:** Fixtures and joints are attached relative to the origin, and `bodyDef.position` / `body.GetPosition()` refer to this point.
- **Center of mass:** Computed from the mass distribution of attached fixtures (or set via `b2MassData`). Internal dynamics and `GetLinearVelocity()` operate on the center of mass.

Changing mass properties may shift the center of mass, but the body's origin and attached fixture/joint locations do not move.

## Damping

Damping continuously reduces a body's linear or angular velocity, simulating air resistance or drag. Unlike friction, damping applies even when the body is not touching anything and is very cheap to simulate, though it is not a replacement for contact friction.

Damping values range from `0` (no damping) to infinity; typical values are between `0.0` and `1.0`:

```actionscript
bodyDef.linearDamping = 0.0;
bodyDef.angularDamping = 0.1;
```

You can also adjust damping at runtime using `SetLinearDamping()` and `SetAngularDamping()`.

## Sleep Parameters

Simulating resting bodies wastes CPU. When Box2D detects that a body (or island of bodies) has come to rest, it puts the body to sleep. Sleeping bodies automatically wake up if hit by an awake body, if an attached joint or contact is destroyed, or if a force/impulse is applied.

```actionscript
bodyDef.allowSleep = true;
bodyDef.awake = true; // set to false to spawn asleep
```

You can also set `bodyDef.fixedRotation = true` to prevent a body from rotating (useful for platformer characters) and `bodyDef.active = false` to spawn a body completely excluded from simulation and collisions.

## Bullets

Fast-moving bodies can travel a long distance in a single time step and pass through thin obstacles — an artifact called **tunneling**.

By default, Box2D uses continuous collision detection (CCD) to prevent dynamic bodies from tunneling through static bodies, sweeping shapes to compute the time of impact (TOI). To keep performance high, CCD is not performed between pairs of dynamic bodies unless at least one is marked as a **bullet**:

```actionscript
bodyDef.bullet = true;
```

The `bullet` flag only affects dynamic bodies. Reserve it for fast-moving projectiles or critical high-speed objects, as CCD is more expensive than standard discrete collision detection.

## Body Factory

Create and destroy bodies through `b2World`:

```actionscript
var dynamicBody:b2Body = myWorld.CreateBody(bodyDef);
// ... use dynamicBody ...
myWorld.DestroyBody(dynamicBody);
dynamicBody = null;
```

When you destroy a body, all of its attached fixtures, joints, and contacts are destroyed automatically (see [Implicit Destruction](09-loose-ends.md#implicit-destruction)).

If you need a static body solely to anchor a joint to the world, you can use `myWorld.GetGroundBody()`:

```actionscript
var ground:b2Body = myWorld.GetGroundBody();
```

## Using a Body

### Mass Data

You can inspect or override a body's mass properties at runtime:

```actionscript
var mass:Number = body.GetMass();
var inertia:Number = body.GetInertia();
var localCenter:b2Vec2 = body.GetLocalCenter();

var massData:b2MassData = new b2MassData();
body.GetMassData(massData);

// Override explicitly:
massData.mass = 2.0;               // kg
massData.center.SetZero();         // local center of mass
massData.I = 3.0;                  // rotational inertia in kg*m^2
body.SetMassData(massData);

// Recompute from attached fixtures:
body.ResetMassData();
```

### State Information

```actionscript
body.SetType(b2Body.b2_dynamicBody);
body.GetType():uint;

body.SetBullet(flag:Boolean):void;
body.IsBullet():Boolean;

body.SetAwake(flag:Boolean):void;
body.IsAwake():Boolean;

body.SetSleepingAllowed(flag:Boolean):void;
body.IsSleepingAllowed():Boolean;

body.SetFixedRotation(fixed:Boolean):void;
body.IsFixedRotation():Boolean;

body.SetActive(flag:Boolean):void;
body.IsActive():Boolean;
```

### Position and Velocity

```actionscript
body.SetPositionAndAngle(position:b2Vec2, angle:Number):void;
body.SetTransform(xf:b2Transform):void;
body.GetTransform():b2Transform;

body.GetPosition():b2Vec2;
body.SetPosition(position:b2Vec2):void;
body.GetAngle():Number;
body.SetAngle(angle:Number):void;
body.GetWorldCenter():b2Vec2;

body.SetLinearVelocity(v:b2Vec2):void;
body.GetLinearVelocity():b2Vec2;
body.SetAngularVelocity(omega:Number):void;
body.GetAngularVelocity():Number;
```

### Forces and Impulses

Forces and impulses are applied at a world-space point; applying them off-center produces torque around the center of mass:

```actionscript
body.ApplyForce(force:b2Vec2, point:b2Vec2):void;
body.ApplyTorque(torque:Number):void;
body.ApplyImpulse(impulse:b2Vec2, point:b2Vec2):void;
```

Applying a force, torque, or impulse automatically wakes the body. If you are applying a continuous force and do not want to wake sleeping bodies, check `IsAwake()` first:

```actionscript
if (myBody.IsAwake())
{
    myBody.ApplyForce(myForce, myPoint);
}
```

### Coordinate Transformations

Convert points and direction vectors between local body coordinates and world coordinates:

```actionscript
body.GetWorldPoint(localPoint:b2Vec2):b2Vec2;
body.GetWorldVector(localVector:b2Vec2):b2Vec2;
body.GetLocalPoint(worldPoint:b2Vec2):b2Vec2;
body.GetLocalVector(worldVector:b2Vec2):b2Vec2;

body.GetLinearVelocityFromWorldPoint(worldPoint:b2Vec2):b2Vec2;
body.GetLinearVelocityFromLocalPoint(localPoint:b2Vec2):b2Vec2;
```

### Lists

Iterate over a body's fixtures, joints, contacts, or controllers:

```actionscript
for (var f:b2Fixture = body.GetFixtureList(); f; f = f.GetNext())
{
    var data:MyFixtureData = f.GetUserData() as MyFixtureData;
    // ...
}
```

Similarly, `body.GetJointList()` returns a `b2JointEdge` linked list and `body.GetContactList()` returns a `b2ContactEdge` linked list.

---

Previous: [4. The World](04-the-world.md) | Next: [6. Shapes and Fixtures](06-shapes-and-fixtures.md)
