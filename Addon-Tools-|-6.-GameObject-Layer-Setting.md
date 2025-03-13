# Collision / Layer Setting
[Leave It There's code that implements this feature](https://github.com/Jehree/SPT-LeaveItThere/blob/7322badf9d87a9c2a3a0a1d0c4c53bac6d17ea83/LeaveItThere-Core/Components/FakeItem.cs#L144)

By default, the collision settings for a placed item are as follows:

If collision is disabled, the root object is on the `Interactive` layer, and all of it's descendant objects are on the `Loot` layer.

If collision is enabled, the root object is on the `Interactive` layer, and all of it's descendant objects are on the `Default` layer. It also will cut the nav mesh to block bot pathing.

If you're creating an addon mod or a custom item using the SDK, you can add the following snippets to the GameObject's name to trigger these effects:
* "LITSetLayer01"
    * `01` can be replaced with any layer number you need (it must be 2 digits, single digit numbers must start with 0).
    * The layer number represents the layer that the _descendant object_ will be while the collision is _enabled_ instead of the `Default` layer.
    * Use this to set certain objects to layers that block bullets, etc., if needed.
* "LITKeepLayer"
    * This will cause the object to be completely ignored when layer setting happens. This is useful if you need an object to ALWAYS have, for example, the `Interactive` layer, even when the object has collision enabled.

More considerations:
* The snippets just need to be _somewhere_ in the game object name. (ex. `"some_objectLITSetLayer03yadayada"`).
* They are case sensitive.
* They will _only_ work on descendant objects (children, grandchildren, etc.), not the root object.

### "LITRemoveRootCollider" snippet added in Leave It There 1.6.0
Add "LITRemoveRootCollider" to the root game object name to have it's root collider removed without needing an addon plugin that does what is explained below.

### Addon Flag that is useful alongside this feature: `RemoveRootCollider`
By default, Tarkov adds a generously sized `Interactive` layer collider to the root game object of loot items to facilitate interaction. In most cases, this is desired, but in cases of more complex geometry (like shelves), it may be necessary to set the `Interactive` collider manually.

If you need to do this, when setting up your custom item in the SDK, give it a child object on the `Interactive` layer with a box collider (or set of box colliders) that define the interaction area (where the player will need to aim to get the interaction pop-up to occur). It MUST be a child object, not a collider on the root object.

Make sure the game object's name includes "LITKeepLayer".

In your addon plugin, inside a `OnFakeItemInitialized` subscription, set the `RemoveRootCollider` Addon Flag to true.
```
fakeItem.Flags.RemoveRootCollider = true;
```
