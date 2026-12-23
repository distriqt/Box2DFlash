# 6. Shapes and Fixtures

## About

In Box2DFlash 2.1, collision geometry and physical material properties are separated into two concepts:

- **Shapes (`b2Shape`):** Pure 2D collision geometry (`b2CircleShape`, `b2PolygonShape`) that exists independently of any body or world.
- **Fixtures (`b2Fixture`):** Attach a shape to a `b2Body` and define its material properties (density, friction, restitution), collision filtering (`b2FilterData`), sensor flag, and `userData`.

A single body can own multiple fixtures (compound shapes), and a single `b2Shape` instance can be reused across multiple `b2FixtureDef` calls because Box2D clones the shape when creating a fixture.

## Fixture Definitions

Configure material properties and attach a shape using `b2FixtureDef`:

```actionscript
var fixtureDef:b2FixtureDef = new b2FixtureDef();
fixtureDef.shape = myShape;
fixtureDef.density = 1.0;
fixtureDef.friction = 0.3;
fixtureDef.restitution = 0.1;
```

## Friction and Restitution

**Friction** makes objects slide against each other realistically using Coulomb friction (proportional to the normal force). Values are typically in `[0, 1]`, where `0` disables friction and `1` produces strong friction. When two fixtures collide, Box2D combines their friction values using `b2Settings.b2MixFriction`:

```actionscript
var friction:Number = Math.sqrt(fixtureA.GetFriction() * fixtureB.GetFriction());
```

**Restitution** controls bounciness, typically in `[0, 1]`. A value of `0` is inelastic (no bounce), while `1` is perfectly elastic. Box2D combines restitution values using `b2Settings.b2MixRestitution`:

```actionscript
var restitution:Number = Math.max(fixtureA.GetRestitution(), fixtureB.GetRestitution());
```

Because Box2D uses an iterative solver, restitution across simultaneous multiple contacts is approximate, and very low-velocity impacts are treated as inelastic (controlled by `b2Settings.b2_velocityThreshold`) to prevent jitter.

## Density

Box2D computes a dynamic body's mass and rotational inertia from the area and `density` of its attached fixtures. Setting densities on fixtures (rather than manually overriding mass data) generally yields better-tuned, more consistent simulations.

## Filtering

Collision filtering prevents specific fixtures from colliding — for instance, allowing a character to overlap a vehicle while both collide with the ground. Filtering is configured through `fixtureDef.filter` (`b2FilterData`), which supports both **category/mask bits** and **group indices**.

### Category and Mask Bits

Box2D supports 16 collision categories (`categoryBits` and `maskBits` are 16-bit unsigned bitmasks). Two fixtures collide only if each fixture's `maskBits` includes the other's `categoryBits`:

```actionscript
playerFixtureDef.filter.categoryBits  = 0x0002;
monsterFixtureDef.filter.categoryBits = 0x0004;
playerFixtureDef.filter.maskBits      = 0x0004; // players collide with monsters, not other players
monsterFixtureDef.filter.maskBits     = 0x0002; // monsters collide with players, not other monsters
```

### Group Index

`groupIndex` lets related fixtures always collide (same positive index) or never collide (same negative index), taking precedence over category/mask bits:

```actionscript
fixture1Def.filter.groupIndex = 2;  // fixture1 and fixture2 always collide
fixture2Def.filter.groupIndex = 2;
fixture3Def.filter.groupIndex = -8; // fixture3 and fixture4 never collide
fixture4Def.filter.groupIndex = -8;
```

When two fixtures have different group indices (or `0`), Box2D falls back to category/mask filtering.

### Built-in Filtering Rules

- Fixtures on static bodies never collide with fixtures on other static bodies.
- Fixtures on the same body never collide with each other.
- Bodies connected by a joint do not collide unless `jointDef.collideConnected = true`.

To update filtering on an existing fixture at runtime, call `fixture.SetFilterData(filter)`. In Box2DFlash 2.1a, `SetFilterData()` does **not** automatically flag existing overlapping contacts on attached fixtures, so existing contacts keep their previous filtering state until you explicitly call `contact.FlagForFiltering()` on each affected contact in `body.GetContactList()` (with at least one parent body active and awake).

## Sensors

A **sensor** detects overlaps (triggering `BeginContact` and `EndContact` on `b2ContactListener`) without generating any collision response. Sensors can be attached to static, kinematic, or dynamic bodies, and mixed freely with solid fixtures on the same body:

```actionscript
myFixtureDef.isSensor = true;
```

You can also toggle sensor state at runtime with `fixture.SetSensor(true)`.

## Circle Shapes

`b2CircleShape` defines a circle with a radius and an optional local offset relative to the body's origin:

```actionscript
var circle:b2CircleShape = new b2CircleShape(1.5);
circle.SetLocalPosition(new b2Vec2(1.0, 0.0));
```

## Polygon Shapes

`b2PolygonShape` represents a **convex** polygon (or a 2-vertex edge segment). In Box2DFlash 2.1, there is no hard 8-vertex cap and polygons can be arbitrarily thin, though vertices must still form a convex hull without overlapping points.

Vertices are specified in local body coordinates in **counter-clockwise** order in a right-handed coordinate system (which appears clockwise in Flash's Y-down screen space). Box2D closes the polygon loop automatically.

### Arbitrary Polygons

Use `SetAsArray` / `AsArray` or `SetAsVector` / `AsVector`:

```actionscript
var vertices:Array = [
    new b2Vec2(-1.0, 0.0),
    new b2Vec2(1.0, 0.0),
    new b2Vec2(0.0, 2.0)
];
var triangle:b2PolygonShape = new b2PolygonShape();
triangle.SetAsArray(vertices, vertices.length);
```

### Boxes and Edges

Convenience helpers construct axis-aligned boxes, oriented boxes, or single edges:

```actionscript
var hx:Number = 1.0; // half-width
var hy:Number = 2.0; // half-height

// Axis-aligned box centered at the body origin
var alignedBox:b2PolygonShape = b2PolygonShape.AsBox(hx, hy);

// Oriented box offset from the body origin
var center:b2Vec2 = new b2Vec2(-1.5, 0.0);
var angle:Number = 0.5 * b2Settings.b2_pi;
var orientedBox:b2PolygonShape = b2PolygonShape.AsOrientedBox(hx, hy, center, angle);

// Two-point edge
var edge:b2PolygonShape = b2PolygonShape.AsEdge(new b2Vec2(-5.0, 0.0), new b2Vec2(5.0, 0.0));
```

## Fixture Factory

Create fixtures via `b2Body.CreateFixture` or the shorthand `b2Body.CreateFixture2`:

```actionscript
var circle:b2CircleShape = new b2CircleShape(3.0);

var fixtureDef:b2FixtureDef = new b2FixtureDef();
fixtureDef.shape = circle;
fixtureDef.density = 2.5;

var myFixture:b2Fixture = myBody.CreateFixture(fixtureDef);

// Shorthand when default friction/restitution are sufficient:
var quickFixture:b2Fixture = myBody.CreateFixture2(circle, 2.5);
```

Adding or removing a fixture automatically updates a dynamic body's mass data (no separate `SetMassFromShapes()` call is required). To remove a fixture (e.g., for breakable objects), call:

```actionscript
myBody.DestroyFixture(myFixture);
```

You do not need to destroy fixtures manually before destroying their parent body — destroying the body automatically destroys all of its fixtures.

## Using Shapes and Fixtures

Useful runtime methods on `b2Fixture`:

- `fixture.GetType():int` — returns the underlying shape type (`b2Shape.e_circleShape`, `b2Shape.e_polygonShape`, etc.)
- `fixture.GetShape():b2Shape` — accesses the fixture's geometry
- `fixture.GetBody():b2Body` — returns the owning body
- `fixture.TestPoint(p:b2Vec2):Boolean` — tests whether a world-space point lies inside the fixture
- `fixture.RayCast(output:b2RayCastOutput, input:b2RayCastInput):Boolean` — casts a ray against this fixture
- `fixture.GetAABB():b2AABB` — returns the fixture's world-space AABB
- `fixture.GetDensity()` / `SetDensity()`, `GetFriction()` / `SetFriction()`, `GetRestitution()` / `SetRestitution()`

---

Previous: [5. Bodies](05-bodies.md) | Next: [7. Joints](07-joints.md)
