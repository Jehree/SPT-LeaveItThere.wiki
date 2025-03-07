# Events
C# events guide: https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/events/

The [LITStaticEvents](https://github.com/Jehree/SPT-LeaveItThere/blob/e904a41a5d01b0dfa56e03df3a8c631ada0cbc78/LeaveItThere-Core/Addon/LITStaticEvents.cs#L9) class contains all of the static events available for subscription, as well as documentation for each one. That said, there are still some things to note about a few of them.

### [OnFakeItemInitialized](https://github.com/Jehree/SPT-LeaveItThere/blob/e904a41a5d01b0dfa56e03df3a8c631ada0cbc78/LeaveItThere-Core/Addon/LITStaticEvents.cs#L25)
This is likely the event you will use the most often. It is invoked when the item is placed, and not again until reclaimed and placed again. This is the place to add custom interactions, or add any custom components that you make that need to live on the `FakeItem`.

Note that when the item is reclaimed, the entire `FakeItem` will be destroyed, along with any component you apply to it.

[See this example](https://github.com/Jehree/SPT-LeaveItThere/blob/8770b7cd4006fb6334266b48bc304319126ef454/LeaveItThere-Core/Addon/AddonToolsExamples.cs#L13) of a simple custom interaction that adds an extra option to Grizzly Medkits when they are placed.

### [OnItemPlacedStateChanged](https://github.com/Jehree/SPT-LeaveItThere/blob/e904a41a5d01b0dfa56e03df3a8c631ada0cbc78/LeaveItThere-Core/Addon/LITStaticEvents.cs#L15C59-L15C83):
This event is similar to `OnFakeItemInitialized`, with a few key differences.

It is invoked _every single time_ the item is placed, reclaimed, or moved. It is not a good place to add any custom components, but can be useful if you need to update anything every time the item is moved.

If you only need to do something once when an item is placed, or once when an item is reclaimed, use `OnFakeItemInitialized` or `OnFakeItemReclaimed`.

### [OnLastPlacedItemSpawned](https://github.com/Jehree/SPT-LeaveItThere/blob/8770b7cd4006fb6334266b48bc304319126ef454/LeaveItThere-Core/Addon/LITStaticEvents.cs#L51)
Item spawning should always be done by the time `GameWorld.OnGameStarted` runs, but if you need to run code before then, you can use this event. This is [used by Home Comforts to teleport the player](https://github.com/Jehree/SPT-HomeComforts/blob/99bc93ce2c5110890022ec0ecbec5f0e5423cbb3/HomeComforts-Core/Items/Safehouse/SafehouseSession.cs#L113) to a safehouse, for example, because I wanted that to be done before the raid countdown finishes.

### Non Static Events
`FakeItem` has [`OnSpawned` and `OnPlacedStateChanged`](https://github.com/Jehree/SPT-LeaveItThere/blob/3e231d758ee9822c0f9cdd8cd78e4c4f012d6a0f/LeaveItThere-Core/Components/FakeItem.cs#L38) events that are non static. They can be subscribed to in `OnFakeItemInitialized` if you'd like a local event subscription that is only invoked on a specific item, rather than for any `FakeItem`.

### The Rest
...should be explained well enough by their documentation in the code!