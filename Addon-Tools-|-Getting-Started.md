# Getting Started
Before making a Leave It There addon, you should be familiar with at least the basics of C# and SPT client modding. See my [my client modding guide](https://hub.sp-tarkov.com/doc/entry/89-client-modding-quick-start-guide/).

### Referencing Leave It There
Once you have a solution created for your client mod, you'll need to add a reference to LeaveItThere.dll. The release also includes a .xml file containing all the code documentation so that you'll be able to see it in your project. You shouldn't need to reference the .xml file directly, just make sure it is in the same folder as `LeaveItThere.dll`.

I recommend making your reference a relative path:
```xml
<Reference Include="LeaveItThere">
      <HintPath>..\..\..\BepInEx\plugins\LeaveItThere\LeaveItThere.dll</HintPath>
</Reference>
```

note that each `..\` backs up one folder from your mod project's folder path.

Once you have a reference to `LeaveItThere.dll`, you can start interacting with the tools from within your own mod. If you're having trouble getting the reference to work correctly, join the discord and ask for help in the #mod-development channel.

### What's Next?
The majority of the tools live inside the `LeaveItThere.Addon` namespace. You will likely also be working with the `FakeItem` class often, because that is the controller component that lives on the item you see in the world when it is placed.

_A note about how Leave It There works:_ When an item is placed, the _real_ loot item is hidden under the map and a `FakeItem` is created. The `FakeItem` is what you see where the item is placed, and it is where all the custom interactions and functionality live. When you reclaim the item, the `FakeItem` is destroyed and the real one is moved to its position so that you can pick it up.

To get started, take a peak at the `IAmHost` and `GetRaidId` functions. Their code documentation explains their purpose!
[LITFikaTools](https://github.com/Jehree/SPT-LeaveItThere/blob/e904a41a5d01b0dfa56e03df3a8c631ada0cbc78/LeaveItThere-Core/Addon/LITFikaTools.cs#L13)

See the other Addon Tools documentation pages for more information.