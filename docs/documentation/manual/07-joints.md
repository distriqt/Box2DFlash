# 7. Joints

## About

Joints constrain bodies to the world or to each other — useful for ragdolls, bridges, vehicles, doors, and pulleys.

Many joints support:

- **Limits:** Restrict the joint's range of motion (angle or translation).
- **Motors:** Drive motion along the joint's degree of freedom up to a specified maximum force or torque. Motors can also simulate joint friction (by setting `motorSpeed = 0` with a small `maxMotorTorque` / `maxMotorForce`) or track a target angle/position proportionally.

## The Joint Definition

Every joint type has a definition class extending `b2JointDef`, with common properties:

- `bodyA:b2Body` and `bodyB:b2Body` — the two distinct bodies connected by the joint (one may be static)
- `collideConnected:Boolean` — defaults to `false` (connected bodies do not collide unless set to `true`)
- `userData:*` — arbitrary user data

Joint anchor points are stored in **local coordinates** on `bodyA` and `bodyB` so constraints remain valid even if body transforms drift. Most joint definitions provide an `Initialize(...)` helper that computes local anchors and reference angles from the bodies' current world positions; for production serialization/deserialization, setting the local anchors directly is even more robust.

## Joint Types

### Distance Joint (`b2DistanceJointDef`)

Maintains a constant distance (or spring-damper distance when `frequencyHz > 0`) between two anchor points on `bodyA` and `bodyB`:

```actionscript
var jointDef:b2DistanceJointDef = new b2DistanceJointDef();
jointDef.Initialize(myBodyA, myBodyB, worldAnchorOnA, worldAnchorOnB);
jointDef.collideConnected = true;
// Optional soft spring-damper behavior:
jointDef.frequencyHz = 4.0;
jointDef.dampingRatio = 0.5;
```

### Revolute Joint (`b2RevoluteJointDef`)

Forces two bodies to share a common **hinge point**, leaving one rotational degree of freedom (the **joint angle**, measured in radians). Optionally supports angular limits and a rotational motor:

```actionscript
var jointDef:b2RevoluteJointDef = new b2RevoluteJointDef();
jointDef.Initialize(myBodyA, myBodyB, myBodyA.GetWorldCenter());
jointDef.lowerAngle     = -0.5 * b2Settings.b2_pi; // -90 degrees
jointDef.upperAngle     =  0.25 * b2Settings.b2_pi; // 45 degrees
jointDef.enableLimit    = true;
jointDef.maxMotorTorque = 10.0;
jointDef.motorSpeed     = 0.0;
jointDef.enableMotor    = true;
```

> **Caution:** Always provide a sensible `maxMotorTorque` rather than an infinite value, and ensure `0` lies between `lowerAngle` and `upperAngle` when using `Initialize()` so the joint does not lurch on the first frame.

### Prismatic Joint (`b2PrismaticJointDef`)

Allows relative translation along a specified axis while locking relative rotation (one translational degree of freedom), with optional translation limits and a linear motor:

```actionscript
var worldAxis:b2Vec2 = new b2Vec2(1.0, 0.0);

var jointDef:b2PrismaticJointDef = new b2PrismaticJointDef();
jointDef.Initialize(myBodyA, myBodyB, myBodyA.GetWorldCenter(), worldAxis);
jointDef.lowerTranslation = -5.0;
jointDef.upperTranslation =  2.5;
jointDef.enableLimit      = true;
jointDef.maxMotorForce    = 1.0;
jointDef.motorSpeed       = 0.0;
jointDef.enableMotor      = true;
```

### Pulley Joint (`b2PulleyJointDef`)

Connects two bodies to ground anchors and to each other so that `lengthA + ratio * lengthB == constant`. Setting `ratio != 1` simulates a block and tackle with mechanical advantage. `maxLengthA` and `maxLengthB` prevent either rope segment from collapsing to zero length:

```actionscript
var anchorA:b2Vec2 = myBodyA.GetWorldCenter();
var anchorB:b2Vec2 = myBodyB.GetWorldCenter();
var groundAnchorA:b2Vec2 = new b2Vec2(anchorA.x, anchorA.y - 10.0);
var groundAnchorB:b2Vec2 = new b2Vec2(anchorB.x, anchorB.y - 12.0);
var ratio:Number = 1.0;

var jointDef:b2PulleyJointDef = new b2PulleyJointDef();
jointDef.Initialize(myBodyA, myBodyB, groundAnchorA, groundAnchorB, anchorA, anchorB, ratio);
jointDef.maxLengthA = 18.0;
jointDef.maxLengthB = 20.0;
```

### Gear Joint (`b2GearJointDef`)

Couples two existing revolute and/or prismatic joints (whose `bodyA` is grounded/static) so that `coordinate1 + ratio * coordinate2 == constant`:

```actionscript
var jointDef:b2GearJointDef = new b2GearJointDef();
jointDef.bodyA  = myBodyA;
jointDef.bodyB  = myBodyB;
jointDef.joint1 = myRevoluteJoint;
jointDef.joint2 = myPrismaticJoint;
jointDef.ratio  = 2.0 * b2Settings.b2_pi / myLength;
```

> **Caution:** Always destroy a `b2GearJoint` **before** destroying either of its referenced revolute/prismatic joints or attached bodies.

### Mouse Joint (`b2MouseJointDef`)

Pulls a point on a dynamic body toward a target world coordinate using a damped spring — commonly used for interactive dragging. Set `bodyA = world.GetGroundBody()`, `bodyB = draggedBody`, `target`, `maxForce`, `frequencyHz`, and `dampingRatio`, then update `mouseJoint.SetTarget(newTarget)` each frame.

### Line Joint (`b2LineJointDef`)

New in 2.1 — similar to a prismatic joint with translation along an axis (plus optional limits and motor), except the bodies remain free to rotate relative to each other (useful for wheel suspension).

### Weld Joint (`b2WeldJointDef`)

New in 2.1 — glues two bodies together at an anchor point so they do not move or rotate relative to each other (useful for breakable structures made of separate bodies). Note that because Box2D is an iterative solver, long chains of welded bodies may still flex slightly; for completely rigid compound objects, prefer attaching multiple fixtures to a single `b2Body`.

### Friction Joint (`b2FrictionJointDef`)

New in 2.1 — applies top-down linear and angular friction between two bodies (commonly between a dynamic body and `world.GetGroundBody()` for top-down games) controlled by `maxForce` and `maxTorque`.

## Joint Factory

Always create and destroy joints through `b2World` rather than instantiating them directly with `new`:

```actionscript
var jointDef:b2RevoluteJointDef = new b2RevoluteJointDef();
jointDef.Initialize(myBodyA, myBodyB, myBodyA.GetWorldCenter());

var joint:b2RevoluteJoint = myWorld.CreateJoint(jointDef) as b2RevoluteJoint;
// ... use joint ...
myWorld.DestroyJoint(joint);
joint = null;
```

> **Caution:** Joints are automatically destroyed when either attached body is destroyed. Nullify stored references (or listen via `b2DestructionListener.SayGoodbyeJoint`) so you do not access or destroy an orphaned joint. See [Implicit Destruction](09-loose-ends.md#implicit-destruction).

## Using Joints

### Common `b2Joint` Methods

```actionscript
joint.GetBodyA():b2Body;
joint.GetBodyB():b2Body;
joint.GetAnchorA():b2Vec2;
joint.GetAnchorB():b2Vec2;
joint.GetUserData():*;
joint.SetUserData(data:*):void;
joint.IsActive():Boolean;

// Reaction force (Newtons) and torque (N*m) applied to bodyB at the anchor;
// pass inv_dt = 1.0 / timeStep:
joint.GetReactionForce(inv_dt:Number):b2Vec2;
joint.GetReactionTorque(inv_dt:Number):Number;
```

### Distance Joint Methods

```actionscript
distanceJoint.GetLength():Number;
distanceJoint.SetLength(length:Number):void;
distanceJoint.GetFrequency():Number;
distanceJoint.SetFrequency(hz:Number):void;
distanceJoint.GetDampingRatio():Number;
distanceJoint.SetDampingRatio(ratio:Number):void;
```

### Revolute Joint Methods

```actionscript
revoluteJoint.GetJointAngle():Number;
revoluteJoint.GetJointSpeed():Number;
revoluteJoint.GetMotorTorque():Number;
revoluteJoint.SetMotorSpeed(speed:Number):void;
revoluteJoint.SetMaxMotorTorque(torque:Number):void;
revoluteJoint.EnableLimit(flag:Boolean):void;
revoluteJoint.SetLimits(lower:Number, upper:Number):void;
revoluteJoint.EnableMotor(flag:Boolean):void;
```

For example, tracking a target angle with a proportional motor controller:

```actionscript
var angleError:Number = myJoint.GetJointAngle() - angleTarget;
var gain:Number = 0.1;
myJoint.SetMotorSpeed(-gain * angleError);
```

Keep `gain` modest to avoid instability.

### Prismatic & Line Joint Methods

```actionscript
prismaticJoint.GetJointTranslation():Number;
prismaticJoint.GetJointSpeed():Number;
prismaticJoint.GetMotorForce():Number;
prismaticJoint.SetMotorSpeed(speed:Number):void;
prismaticJoint.SetMaxMotorForce(force:Number):void;
prismaticJoint.EnableLimit(flag:Boolean):void;
prismaticJoint.SetLimits(lower:Number, upper:Number):void;
prismaticJoint.EnableMotor(flag:Boolean):void;
```

### Pulley, Gear, Mouse, and Friction Joint Methods

- **Pulley:** `GetGroundAnchorA()`, `GetGroundAnchorB()`, `GetLength1()`, `GetLength2()`, `GetRatio()`
- **Gear:** `GetRatio()`, `SetRatio(ratio:Number)`
- **Mouse:** `GetTarget()`, `SetTarget(target:b2Vec2)`, `GetMaxForce()`, `SetMaxForce(maxForce:Number)`, `GetFrequency()`, `SetFrequency(hz:Number)`, `GetDampingRatio()`, `SetDampingRatio(ratio:Number)`
- **Friction:** `GetMaxForce()`, `SetMaxForce(force:Number)`, `GetMaxTorque()`, `SetMaxTorque(torque:Number)`

---

Previous: [6. Shapes and Fixtures](06-shapes-and-fixtures.md) | Next: [8. Contacts](08-contacts.md)
