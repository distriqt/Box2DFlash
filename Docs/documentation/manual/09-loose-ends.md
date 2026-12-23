# 9. Loose Ends

## World Boundaries

In Box2DFlash 2.0, worlds had a fixed bounding box (`worldAABB`) and bodies that left it became frozen, requiring a `b2BoundaryListener`.

In **Box2DFlash 2.1**, the dynamic tree broadphase removes fixed world boundaries completely — bodies are never frozen by a world edge and `b2BoundaryListener` no longer exists. Even so, you should still clean up bodies that fall far out of your playable area so they do not waste CPU cycles or lose floating-point precision.

## Implicit Destruction

Box2D does not use reference counting. When you destroy a body, it is immediately removed from the simulation, and all **fixtures**, **joints**, and **contacts** attached to that body are automatically destroyed as well. This is called **implicit destruction**. Any other bodies connected to those joints or contacts are automatically woken up.

> **Caution:** Because attached fixtures and joints are destroyed automatically when their body is destroyed, you **must** clear any stored references to those fixtures and joints. Attempting to use or call `DestroyJoint()` on an already-destroyed joint can cause errors or undefined behavior.

### `b2DestructionListener`

To safely clear orphaned references (especially when joints such as a `b2MouseJoint` are managed separately from body lifetimes), subclass `b2DestructionListener` and register it with `world.SetDestructionListener(...)`:

```actionscript
import Box2D.Dynamics.b2DestructionListener;
import Box2D.Dynamics.b2Fixture;
import Box2D.Dynamics.Joints.b2Joint;

public class MyDestructionListener extends b2DestructionListener
{
    override public function SayGoodbyeJoint(joint:b2Joint):void
    {
        // Called when a joint is about to be destroyed because one of its bodies was destroyed.
        if (mouseJoint == joint)
        {
            mouseJoint = null;
        }
    }

    override public function SayGoodbyeFixture(fixture:b2Fixture):void
    {
        // Called when a fixture is about to be destroyed because its parent body was destroyed.
    }
}
```

Register the listener during world initialization:

```actionscript
myWorld.SetDestructionListener(new MyDestructionListener());
```

---

Previous: [8. Contacts](08-contacts.md) | Next: [10. Settings](10-settings.md)
