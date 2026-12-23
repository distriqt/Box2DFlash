# 3. API Design

## Memory Management

Box2DFlash is a direct port of C++ Box2D. To reduce garbage collection pauses and mirror the C++ architecture, bodies, fixtures, and joints are created and destroyed explicitly through factory methods rather than instantiated directly with `new`.

## Factories and Definitions

To create or destroy a `b2Body` or `b2Joint`, call the factory methods on `b2World`:

```actionscript
// Creation
var body:b2Body = world.CreateBody(def:b2BodyDef);
var joint:b2Joint = world.CreateJoint(def:b2JointDef);

// Destruction
world.DestroyBody(body:b2Body):void;
world.DestroyJoint(joint:b2Joint):void;
```

When creating a body or joint, pass a **definition** (`b2BodyDef`, `b2JointDef`, etc.) holding its configuration. Definitions keep argument lists small, provide sensible defaults, and prevent partially constructed objects.

Because fixtures belong to a body, they are created and destroyed using factory methods on `b2Body`:

```actionscript
var fixture:b2Fixture = body.CreateFixture(def:b2FixtureDef);
var fixture2:b2Fixture = body.CreateFixture2(shape:b2Shape, density:Number = 0.0);
body.DestroyFixture(fixture:b2Fixture):void;
```

Factories do **not** retain references to definitions (except `userData` references), so you can reuse a single definition object to create many bodies, fixtures, or joints.

## Units

Box2D uses floating-point arithmetic with internal tolerances tuned for **meters–kilograms–seconds (MKS)** units. Specifically, Box2D is tuned for moving objects sized between roughly **0.1 and 10 meters** (from soup cans to buses).

> **Caution:** Avoid using screen pixels directly as physics units. A 200-pixel object would be simulated as a 200-meter skyscraper, resulting in sluggish motion and poor solver behavior. Instead, choose a conversion ratio (commonly `30` pixels = `1` meter) and convert between physics coordinates and screen coordinates when rendering. `b2DebugDraw.SetDrawScale()` handles this scaling automatically for debug rendering.

## User Data

`b2Body`, `b2Fixture`, and `b2Joint` all provide a `userData:*` property (via their definitions as well as `GetUserData()` / `SetUserData()`) so you can link Box2D objects back to your game's display objects or domain models.

For example, attaching a game actor to a rigid body creates a two-way link:

```actionscript
var actor:GameActor = new GameActor();
var bodyDef:b2BodyDef = new b2BodyDef();
bodyDef.type = b2Body.b2_dynamicBody;
bodyDef.userData = actor;
actor.body = world.CreateBody(bodyDef);
```

Common uses for `userData` include:

- Syncing a Flash `Sprite` or game entity's position and rotation with its `b2Body`
- Applying damage or triggering effects on an actor from a `b2ContactListener` callback
- Identifying specific sensors or hitboxes via `fixture.GetUserData()`
- Cleaning up game references when `b2DestructionListener` reports an implicitly destroyed fixture or joint

User data is optional and untyped (`*`), so keeping the stored type consistent across bodies (or fixtures) makes callbacks much simpler to write.

---

Previous: [2. Hello Box2D](02-hello-box2d.md) | Next: [4. The World](04-the-world.md)
