# Frequently Asked Questions

## General

### Who makes Box2DFlash?

Box2DFlash v2.1a was maintained by Boris the Brave, building on the work of Erin Catto (the original creator of Box2D) as well as Matt Bush and John Nesky for their foundational ActionScript 3 porting work.

### There are a lot of Box2D projects — what is what?

Box2D is very popular and straightforward to port, so several 2D physics libraries in the Flash/ActionScript ecosystem share its name or lineage:

- **Box2DFlash** (this project, also referred to as **Box2DAS3** or **Box2DFlashAS3**) is the primary AS3 port that has tracked the C++ Box2D releases since v1.4.2. Its original source repository is `box2dflash` on SourceForge.
- Other engines labeled Box2D (such as older Google Code mirrors) are separate projects in varying stages of maintenance.
- Related libraries in the same family include the Alchemy-based port used in the World Construction Kit (WCK) and Haxe-based libraries such as Physaxe and Motor2.

### How can I help?

Contributions such as bug reports, documentation improvements, and patches are always welcome.

---

## Troubleshooting

### Why is the API so strange?

Box2DFlash is a direct port of C++ Box2D and intentionally keeps the API largely identical to the C++ version. As a result, some patterns differ from typical ActionScript 3 conventions (such as factory `Create*`/`Destroy*` methods, linked-list traversal with `GetNext()`, and pre-allocated or reused objects to minimize garbage collection).

### Why aren't my bodies moving?

Here are the most common causes:

- **No forces or gravity:** Confirm you are applying gravity (in `b2World`) or calling `ApplyForce`, `ApplyImpulse`, or `SetLinearVelocity`.
- **Body type is static:** In 2.1, bodies default to `b2Body.b2_staticBody`. You must explicitly set `bodyDef.type = b2Body.b2_dynamicBody` (or call `body.SetType(b2Body.b2_dynamicBody)`) for a body to move dynamically.
- **Zero density / mass:** Dynamic bodies need at least one fixture with a positive `density` (or explicit mass data via `SetMassData`) to respond normally to forces and collisions.
- **The body is asleep:** In some cases you may need to wake a body manually using `body.SetAwake(true)` (see [Bodies — Sleep Parameters](documentation/manual/05-bodies.md#sleep-parameters)).
- **Graphics aren't synced to physics:** Make sure you are updating your display objects from `body.GetPosition()` and `body.GetAngle()` each frame, or enable `b2DebugDraw` (`world.DrawDebugData()`) to verify the physics simulation directly.
- **Incorrect pixel-to-meter scale:** Remember the difference between screen pixels and Box2D meters (commonly 30 pixels = 1 meter). Keep moving shapes roughly between `0.1` and `10` meters (the range Box2D is tuned for).
- **Force magnitude vs. mass:** Check that the force or impulse you are applying is large enough relative to the body's mass to produce visible acceleration.

### Why are my bodies behaving strangely?

Box2D is designed for games and real-time performance rather than exact engineering simulation. Follow these guidelines for stable behavior:

- Avoid resting a very heavy body on top of a tiny one, or passing very large forces through a small body.
- Avoid overly long chains of joints or very tall stacks of bodies.
- Avoid fighting the solver every frame (for example, manually teleporting body positions or resizing shapes continuously).
- If stability is still an issue, increase the `velocityIterations` and `positionIterations` passed to `world.Step(...)` — this improves simulation accuracy at the cost of CPU time.

### I'm getting compiler errors about angle brackets (`<` / `>`)!

Box2DFlash 2.1 uses ActionScript 3 `Vector.<T>` types introduced in Flash Player 10. Compiler errors on `<` / `>` mean you are compiling against an older Flash 9 target/compiler. Update your target player / AIR SDK version (Flash Player 10+ or Adobe AIR) or use a Flash 9-compatible release.
