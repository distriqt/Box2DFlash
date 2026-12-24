# 2. Hello Box2D

This walkthrough creates a large static ground box and a small dynamic box that falls under gravity. It produces text output via `trace()` so you can focus purely on the physics setup without graphics code.

## Creating a World

Every Box2D program begins by creating a `b2World` object, which manages bodies, joints, and simulation stepping.

Define a gravity vector and specify whether bodies are allowed to sleep when they come to rest (sleeping bodies consume very little CPU):

```actionscript
import Box2D.Common.Math.b2Vec2;
import Box2D.Dynamics.b2World;

var gravity:b2Vec2 = new b2Vec2(0.0, 10.0); // positive Y points downward in Flash coordinates
var doSleep:Boolean = true;
var world:b2World = new b2World(gravity, doSleep);
```

In Box2DFlash 2.1, the dynamic tree broadphase automatically expands to fit all bodies, so you do **not** need to pass a world bounding box (`b2AABB`) to `b2World`.

## Creating a Ground Box

Bodies are built using these steps:

1. Define a body (`b2BodyDef`) with a type, position, damping, etc.
2. Create the body via `world.CreateBody(bodyDef)`.
3. Create a shape (`b2PolygonShape` or `b2CircleShape`) defining the collision geometry.
4. Define a fixture (`b2FixtureDef`) with the shape and material properties (friction, density, restitution).
5. Attach the fixture to the body via `body.CreateFixture(fixtureDef)` (or the shortcut `body.CreateFixture2(shape, density)`).

First, create the ground body definition and body. Bodies default to `b2Body.b2_staticBody`, which are immovable and do not collide with other static bodies:

```actionscript
var groundBodyDef:b2BodyDef = new b2BodyDef();
groundBodyDef.type = b2Body.b2_staticBody;
groundBodyDef.position.Set(0.0, 10.0);

var groundBody:b2Body = world.CreateBody(groundBodyDef);
```

Next, create a ground polygon shape using `SetAsBox`, which takes the **half-width** and **half-height** centered on the body's origin. Here the box is 100 meters wide and 20 meters tall:

```actionscript
var groundBox:b2PolygonShape = new b2PolygonShape();
groundBox.SetAsBox(50.0, 10.0);

groundBody.CreateFixture2(groundBox, 0.0);
```

Box2D does not keep references to `b2BodyDef` or `b2FixtureDef` — it copies their values into internal structures, so definitions can be reused freely. Every fixture must belong to a parent body, even static ones, though you may attach multiple static fixtures to a single static body.

## Creating a Dynamic Body

Creating a dynamic body follows the same pattern, with two key additions: set `bodyDef.type = b2Body.b2_dynamicBody`, and give the fixture a non-zero `density` so Box2D computes its mass and rotational inertia automatically:

```actionscript
var bodyDef:b2BodyDef = new b2BodyDef();
bodyDef.type = b2Body.b2_dynamicBody;
bodyDef.position.Set(0.0, -4.0);

var body:b2Body = world.CreateBody(bodyDef);

var dynamicBox:b2PolygonShape = new b2PolygonShape();
dynamicBox.SetAsBox(1.0, 1.0);

var fixtureDef:b2FixtureDef = new b2FixtureDef();
fixtureDef.shape = dynamicBox;
fixtureDef.density = 1.0;
fixtureDef.friction = 0.3;

body.CreateFixture(fixtureDef);
```

When `CreateFixture` is called on a dynamic body, Box2D automatically updates the body's mass properties from all attached fixtures.

## Simulating the World

Box2D advances physics in discrete time steps using an **integrator** and a **constraint solver**:

- **Time step (`dt`):** Use a fixed time step — `1.0 / 60.0` (60 Hz) is recommended, and generally no larger than `1.0 / 30.0`. Avoid varying the time step with frame rate fluctuations.
- **Velocity & position iterations:** The constraint solver sweeps over contacts and joints multiple times per step. In 2.1, velocity and position iterations are configured independently. Good starting values are `velocityIterations = 8` (or `10`) and `positionIterations = 3` (or `8`). More iterations improve accuracy at the cost of CPU time.
- **Clearing forces:** Call `world.ClearForces()` after stepping so forces applied during the frame do not persist into subsequent steps.

```actionscript
var timeStep:Number = 1.0 / 60.0;
var velocityIterations:int = 8;
var positionIterations:int = 3;

for (var i:int = 0; i < 60; ++i)
{
    world.Step(timeStep, velocityIterations, positionIterations);
    world.ClearForces();

    var position:b2Vec2 = body.GetPosition();
    var angle:Number = body.GetAngle();
    trace(position.x + ", " + position.y + ", " + angle);
}
```

In a real Flash or AIR application, call `world.Step(...)`, `world.ClearForces()`, and optionally `world.DrawDebugData()` inside your `Event.ENTER_FRAME` handler. See `Examples/HelloWorld.as` in the repository for a full visual Flash/AIR example.

## The Testbed

Once you are comfortable with Hello World, explore the Testbed in `Examples/TestBed/`. It demonstrates:

- Mouse picking of dynamic bodies using `b2MouseJoint`
- Debug drawing with `b2DebugDraw`
- Working examples of bridges, ragdolls, raycasting, one-way platforms, buoyancy controllers, gears, pulleys, breakable bodies, and continuous collision detection

---

Previous: [1. About](01-about.md) | Next: [3. API Design](03-api-design.md)
