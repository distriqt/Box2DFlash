# 11. Rendering

## Debug Drawing

> **Note:** Debug drawing is intended for development and troubleshooting rather than final production art.

`b2DebugDraw` renders the physics world directly into a Flash `Sprite`. You can enable any combination of the following flags:

- `b2DebugDraw.e_shapeBit` — fixture shape outlines and fills
- `b2DebugDraw.e_jointBit` — joint connections
- `b2DebugDraw.e_aabbBit` — broadphase axis-aligned bounding boxes (AABBs)
- `b2DebugDraw.e_pairBit` — broadphase potential contact pairs
- `b2DebugDraw.e_centerOfMassBit` — body center-of-mass transforms
- `b2DebugDraw.e_controllerBit` — controllers (e.g., buoyancy fluid surface)

### Setting Up `b2DebugDraw`

Configure `b2DebugDraw` using its setter methods and pass it to `world.SetDebugDraw()`:

```actionscript
import flash.display.Sprite;
import Box2D.Dynamics.b2DebugDraw;

var debugSprite:Sprite = new Sprite();
addChild(debugSprite);

var debugDraw:b2DebugDraw = new b2DebugDraw();
debugDraw.SetSprite(debugSprite);
debugDraw.SetDrawScale(30.0); // 30 pixels per meter
debugDraw.SetFillAlpha(0.3);
debugDraw.SetLineThickness(1.0);
debugDraw.SetFlags(b2DebugDraw.e_shapeBit | b2DebugDraw.e_jointBit);

m_world.SetDebugDraw(debugDraw);
```

Then call `m_world.DrawDebugData()` in your game loop after `m_world.Step()` and `m_world.ClearForces()`:

```actionscript
m_world.Step(timeStep, velocityIterations, positionIterations);
m_world.ClearForces();
m_world.DrawDebugData();
```

## Drawing Sprites

For production graphics, store your `DisplayObject` / `Sprite` (or game entity) in `bodyDef.userData` and synchronize each display object's position and rotation from its `b2Body` after each physics step, converting meters to pixels and radians to degrees:

```actionscript
const PIXELS_PER_METER:Number = 30.0;
const RAD_TO_DEG:Number = 180.0 / Math.PI;

for (var b:b2Body = m_world.GetBodyList(); b; b = b.GetNext())
{
    var sprite:Sprite = b.GetUserData() as Sprite;
    if (sprite)
    {
        var pos:b2Vec2 = b.GetPosition();
        sprite.x = pos.x * PIXELS_PER_METER;
        sprite.y = pos.y * PIXELS_PER_METER;
        sprite.rotation = b.GetAngle() * RAD_TO_DEG;
    }
}
```

Ensure each sprite's registration point aligns with its `b2Body` origin (for example, centered for a box created with `SetAsBox`). See `Examples/HelloWorld.as` for a complete working example.

---

Previous: [10. Settings](10-settings.md) | Back to [User Manual Index](index.md)
