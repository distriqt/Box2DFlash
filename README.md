# Box2DFlash

**Box2DFlash** (v2.1a) is an open-source ActionScript 3 port of Erin Catto's 2D rigid-body physics engine [Box2D](https://box2d.org/), packaged for Adobe AIR and ActionScript 3 projects via [apm (AIR Package Manager)](https://github.com/airsdk/apm).

## Features

- **Rigid bodies:** Static, kinematic, and dynamic bodies with automatic sleeping and continuous collision detection (CCD)
- **Shapes & fixtures:** Circles, convex polygons, oriented boxes, and edges with configurable density, friction, restitution, sensors, and collision filtering
- **Joints:** Distance, revolute, prismatic, pulley, gear, mouse, line, weld, and friction joints (with limits and motors)
- **Contacts & queries:** Per-contact event listener (`BeginContact`, `EndContact`, `PreSolve`, `PostSolve`), AABB/point/shape queries, and raycasting
- **Unlimited world size:** Dynamic tree broadphase with no fixed world boundary
- **Debug rendering:** Built-in `b2DebugDraw` for visualizing shapes, joints, AABBs, and centers of mass

## Installation

### Using `apm` (Recommended)

Install the precompiled **SWC** package:

```bash
apm install box2dflash
```

Or install the **ActionScript source** variant (placed in your project's `libs_src/` directory):

```bash
apm install box2dflash-source
```

### Manual Installation

Download `box2dflash.swc` (or a `.airpackage`) from [GitHub Releases](https://github.com/distriqt/Box2DFlash/releases), or add the `Source/` directory directly to your ActionScript source path.

> **Requirement:** Targets Flash Player 10+ / Adobe AIR (uses `Vector.<T>`).

## Quick Start

```actionscript
import Box2D.Collision.Shapes.b2PolygonShape;
import Box2D.Common.Math.b2Vec2;
import Box2D.Dynamics.b2Body;
import Box2D.Dynamics.b2BodyDef;
import Box2D.Dynamics.b2FixtureDef;
import Box2D.Dynamics.b2World;

// 1. Create the physics world (gravity in m/s^2, allow sleeping)
var world:b2World = new b2World(new b2Vec2(0.0, 10.0), true);

// 2. Create a static ground box (dimensions are half-width / half-height in meters)
var groundDef:b2BodyDef = new b2BodyDef();
groundDef.position.Set(0.0, 10.0);
var groundBody:b2Body = world.CreateBody(groundDef);
groundBody.CreateFixture2(b2PolygonShape.AsBox(50.0, 1.0), 0.0);

// 3. Create a dynamic falling box
var bodyDef:b2BodyDef = new b2BodyDef();
bodyDef.type = b2Body.b2_dynamicBody;
bodyDef.position.Set(0.0, 0.0);
var body:b2Body = world.CreateBody(bodyDef);

var fixtureDef:b2FixtureDef = new b2FixtureDef();
fixtureDef.shape = b2PolygonShape.AsBox(1.0, 1.0);
fixtureDef.density = 1.0;
fixtureDef.friction = 0.3;
body.CreateFixture(fixtureDef);

// 4. Step the simulation in your game loop (e.g. Event.ENTER_FRAME)
world.Step(1.0 / 60.0, 8, 3);
world.ClearForces();
```

Box2D is tuned for **MKS units** (meters, kilograms, seconds) with moving objects sized roughly between `0.1` and `10` meters. Convert between meters and screen pixels (commonly `30` pixels = `1` meter) when rendering display objects. See [Examples/HelloWorld.as](Examples/HelloWorld.as) and [Examples/TestBed/](Examples/TestBed) for complete examples.

## Documentation

- [Documentation Overview](docs/index.md)
- [About Box2DFlash](docs/about.md)
- [User Manual (v2.1)](docs/documentation/manual/index.md)
- [Updating from 2.0 Guide](docs/documentation/updating-from-2.0.md)
- [FAQs](docs/faqs.md)
- [API Reference (ASDoc)](docs/reference/index.html)

## Building from Source

Requires [Apache Ant](https://ant.apache.org/), an [Adobe AIR SDK](https://airsdk.harman.com/) (`AIR_HOME` environment variable), and [apm](https://github.com/airsdk/apm).

```bash
# One-time setup on a clean Ant install (downloads ant-contrib)
ant bootstrap

# Compile dist/box2dflash.swc
ant swc

# Build both SWC and source AIR packages into dist/
ant

# Remove generated build outputs
ant clean
```

## Credits

- **Box2D (C++):** Erin Catto ([box2d.org](https://box2d.org/))
- **Box2DFlash (AS3):** Matthew Bush, John Nesky, and Boris the Brave (v2.1 alpha, 28 Mar 2010 — [SourceForge](https://sourceforge.net/projects/box2dflash/))

## License

Box2DFlash is distributed under the **zlib license**. See [LICENSE](LICENSE) for full details.