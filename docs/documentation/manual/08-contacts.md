# 8. Contacts

## About

Contacts (`b2Contact`) are objects managed automatically by Box2D to handle collisions between pairs of fixtures. Concrete subclasses (e.g., `b2CircleContact`, `b2PolygonContact`, `b2PolyAndCircleContact`) handle specific shape combinations internally.

### Contact Terminology

- **Contact point:** A point where two shapes touch. Box2D approximates surface contact with up to two contact points (`b2Settings.b2_maxManifoldPoints`).
- **Contact normal:** A unit vector pointing from fixture A to fixture B.
- **Manifold (`b2Manifold` / `b2WorldManifold`):** Holds the contact normal and contact points. Use `contact.GetWorldManifold(worldManifold)` to obtain points and normal in world coordinates.
- **Normal impulse:** The impulse applied along the contact normal by the solver to prevent penetration — useful for gauging impact strength (e.g. damage or collision sound volume).
- **Tangent impulse:** The solver's friction impulse along the contact tangent.
- **Contact IDs:** Geometric feature identifiers used by Box2D to match contact points across frames for warm starting.

Contacts are created as soon as two fixtures' broadphase AABBs overlap and destroyed when their AABBs separate. Therefore, a `b2Contact` in the world's contact list may exist even when the underlying shapes are not currently touching; check `contact.IsTouching()` to confirm actual contact.

## Contact Listener

In Box2DFlash 2.1, subclass `b2ContactListener` and register it with `world.SetContactListener(listener)` to receive per-contact callbacks:

```actionscript
import Box2D.Collision.b2Manifold;
import Box2D.Dynamics.b2ContactImpulse;
import Box2D.Dynamics.b2ContactListener;
import Box2D.Dynamics.Contacts.b2Contact;

public class MyContactListener extends b2ContactListener
{
    override public function BeginContact(contact:b2Contact):void
    {
        // Called when two fixtures begin to touch (including sensors).
        var fixtureA:b2Fixture = contact.GetFixtureA();
        var fixtureB:b2Fixture = contact.GetFixtureB();
    }

    override public function EndContact(contact:b2Contact):void
    {
        // Called when two fixtures cease to touch (including sensors).
    }

    override public function PreSolve(contact:b2Contact, oldManifold:b2Manifold):void
    {
        // Called before the solver runs for solid, awake contacts.
        // Call contact.SetEnabled(false) here to disable collision for this step
        // (for example, to implement one-way platforms).
    }

    override public function PostSolve(contact:b2Contact, impulse:b2ContactImpulse):void
    {
        // Called after the solver runs for touching, solid, awake contacts.
        // Inspect impulse.normalImpulses and impulse.tangentImpulses.
    }
}
```

### Important Callback Rules

- **Do not keep references to `contact`, `oldManifold`, or `impulse`:** These objects are reused by Box2D. Copy any data you need (such as bodies, fixtures, world points, or impulse values) into your own buffer.
- **Do not modify the physics world inside callbacks:** Never create or destroy bodies, fixtures, or joints inside `BeginContact`, `EndContact`, `PreSolve`, or `PostSolve` — the world is locked during `Step()`. Instead, record events or bodies to destroy in an array and process that buffer immediately after `world.Step()` returns.
- **Sensors only raise `BeginContact` and `EndContact`:** `PreSolve` and `PostSolve` are never called for sensors.
- **Continuous physics sub-stepping:** A contact may trigger callbacks more than once during a single `Step()` call.

### Safe Post-Step Destruction Pattern

```actionscript
// Collect bodies to destroy during callbacks (avoiding duplicates),
// then process the list after world.Step():
for each (var body:b2Body in bodiesToDestroy)
{
    world.DestroyBody(body);
}
bodiesToDestroy.length = 0;
```

## Contact Filtering

For filtering rules beyond `b2FilterData` categories and groups, subclass `b2ContactFilter`, override `ShouldCollide`, and register it via `world.SetContactFilter(myFilter)`. (Note: `b2World.RayCast` does not invoke `b2ContactFilter.RayCollide` in 2.1a; filter raycasts directly in your `RayCast` callback by returning `1` to ignore a fixture.)

The default `b2ContactFilter` implementation uses `b2FilterData`:

```actionscript
public class MyContactFilter extends b2ContactFilter
{
    override public function ShouldCollide(fixtureA:b2Fixture, fixtureB:b2Fixture):Boolean
    {
        var filter1:b2FilterData = fixtureA.GetFilterData();
        var filter2:b2FilterData = fixtureB.GetFilterData();

        if (filter1.groupIndex == filter2.groupIndex && filter1.groupIndex != 0)
        {
            return filter1.groupIndex > 0;
        }

        var collide:Boolean =
            (filter1.maskBits & filter2.categoryBits) != 0 &&
            (filter1.categoryBits & filter2.maskBits) != 0;
        return collide;
    }
}
```

> **Note:** For performance, `ShouldCollide` is only called when two fixtures' AABBs begin to overlap, or on the next step after `contact.FlagForFiltering()` is called with at least one parent body active and awake (note that `fixture.SetFilterData()` does not automatically flag existing contacts in 2.1a). For dynamic per-step collision checks (such as one-way platforms), use `PreSolve` with `contact.SetEnabled(false)`.

---

Previous: [7. Joints](07-joints.md) | Next: [9. Loose Ends](09-loose-ends.md)
