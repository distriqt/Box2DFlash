# 4. The World

## About

The `b2World` class contains all bodies, fixtures, joints, contacts, and controllers. It drives the physics simulation and provides spatial queries such as AABB queries, point/shape queries, and raycasts. Most high-level interaction with Box2D goes through `b2World`.

## Creating and Destroying a World

Creating a world requires a gravity vector and a boolean controlling whether bodies are allowed to sleep:

```actionscript
var gravity:b2Vec2 = new b2Vec2(0.0, 10.0);
var doSleep:Boolean = true;
var myWorld:b2World = new b2World(gravity, doSleep);
```

Unlike Box2DFlash 2.0, version 2.1 uses a dynamic tree broadphase (`b2DynamicTreeBroadPhase`) with no fixed world boundary. However, if bodies fall endlessly into empty space, your application should still detect and destroy them to save CPU time and avoid floating-point precision loss.

When `myWorld` is no longer referenced, it is reclaimed by the ActionScript garbage collector.

## Using a World

`b2World` exposes factories for bodies (`CreateBody` / `DestroyBody`), joints (`CreateJoint` / `DestroyJoint`), and controllers (`AddController` / `RemoveController`), as well as configuration methods:

- `SetGravity(gravity:b2Vec2)` / `GetGravity():b2Vec2`
- `SetContactListener(listener:b2ContactListener)`
- `SetContactFilter(filter:b2ContactFilter)`
- `SetDestructionListener(listener:b2DestructionListener)`
- `SetDebugDraw(debugDraw:b2DebugDraw)`
- `SetWarmStarting(flag:Boolean)` / `SetContinuousPhysics(flag:Boolean)`
- `GetGroundBody():b2Body` — returns a shared static body useful when anchoring joints to the world
- `IsLocked():Boolean` — returns `true` during a `Step()` call (while locked, bodies, fixtures, and joints cannot be created or destroyed)

## Simulation

Advance the simulation by calling `Step()` with a time step and separate velocity and position iteration counts, followed by `ClearForces()`:

```actionscript
var timeStep:Number = 1.0 / 60.0;
var velocityIterations:int = 8;
var positionIterations:int = 3;

myWorld.Step(timeStep, velocityIterations, positionIterations);
myWorld.ClearForces();
```

After `Step()`, inspect your bodies to update display object positions and rotations. Note the ordering in your game loop: bodies created *before* `Step()` will participate in collisions on that frame.

Use a fixed time step no larger than `1.0 / 30.0` (`1.0 / 60.0` is ideal). Do not trade a small time step for extra iterations — 60 Hz with 8 velocity iterations produces a better simulation than 30 Hz with 16 iterations.

## Exploring the World

You can traverse all bodies, joints, or contacts in the world via their linked lists (`GetBodyList()`, `GetJointList()`, `GetContactList()`).

For example, waking every body in the world:

```actionscript
for (var b:b2Body = myWorld.GetBodyList(); b; b = b.GetNext())
{
    b.SetAwake(true);
}
```

### Safely Destroying Bodies While Iterating

Do **not** call `DestroyBody(b)` and then call `b.GetNext()`, because destroying `b` invalidates its `next` link:

```actionscript
// BROKEN — do not do this
for (var b:b2Body = myWorld.GetBodyList(); b; b = b.GetNext())
{
    var myActor:GameActor = b.GetUserData() as GameActor;
    if (myActor && myActor.isDead)
    {
        myWorld.DestroyBody(b); // ERROR: b.GetNext() is now invalid
    }
}
```

Instead, advance to the next node *before* destroying the current body:

```actionscript
var node:b2Body = myWorld.GetBodyList();
while (node)
{
    var b:b2Body = node;
    node = node.GetNext();

    var myActor:GameActor = b.GetUserData() as GameActor;
    if (myActor && myActor.isDead)
    {
        myWorld.DestroyBody(b);
    }
}
```

If destroying one body can trigger game logic that destroys other bodies in the list, either collect bodies into an array first and destroy them in a separate pass, or restart traversal from `myWorld.GetBodyList()` whenever another body is removed.

## Spatial Queries and Raycasting

### AABB Queries

`QueryAABB` uses the broadphase to find all fixtures whose AABBs overlap a given world-space `b2AABB`. In 2.1, queries use a callback function that receives each overlapping `b2Fixture` and returns `true` to continue searching or `false` to stop early:

```actionscript
var aabb:b2AABB = new b2AABB();
aabb.lowerBound.Set(-1.0, -1.0);
aabb.upperBound.Set(1.0, 1.0);

myWorld.QueryAABB(function(fixture:b2Fixture):Boolean
{
    fixture.GetBody().SetAwake(true);
    return true; // return false to stop the query
}, aabb);
```

Because broadphase AABBs are approximate, call `fixture.TestPoint(p)` or `b2Shape.TestOverlap(...)` inside the callback if you need exact geometric overlap.

### Point and Shape Queries

Box2DFlash 2.1 also includes convenience query methods:

- `myWorld.QueryPoint(callback:Function, p:b2Vec2):void` — invokes `callback(fixture:b2Fixture):Boolean` for each fixture containing point `p`.
- `myWorld.QueryShape(callback:Function, shape:b2Shape, transform:b2Transform = null):void` — invokes `callback(fixture:b2Fixture):Boolean` for each fixture overlapping `shape`.

### Raycasting

You can cast a ray between two world points to detect intersecting fixtures:

- `myWorld.RayCast(callback:Function, point1:b2Vec2, point2:b2Vec2):void` — calls `callback(fixture:b2Fixture, point:b2Vec2, normal:b2Vec2, fraction:Number):Number`. Return `0` to terminate immediately, `fraction` to clip the ray to this hit (finding the closest hit), or `1` to continue with the original ray (ignoring this fixture without clipping). To filter fixtures during a raycast, check the fixture inside this callback and return `1` to skip it.
- `myWorld.RayCastOne(point1:b2Vec2, point2:b2Vec2):b2Fixture` — returns the closest fixture hit by the ray (or `null`).
- `myWorld.RayCastAll(point1:b2Vec2, point2:b2Vec2):Vector.<b2Fixture>` — returns all fixtures hit by the ray.

---

Previous: [3. API Design](03-api-design.md) | Next: [5. Bodies](05-bodies.md)
