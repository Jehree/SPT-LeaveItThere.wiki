# Addon Data
The Addon Data tool allows you to store additional information about an item to the `user/profiles/LeaveItThere-ItemData` files. This lets you handle persistent states between raid loads without needing to save the data somewhere yourself.

**NOTE:** These tools are likely to be updated in the future. Currently if you are using Fika, only the host's Addon Data is actually saved to the server files at the end of the raid. Auto syncing of Addon Data could come in the future, but for now if you need it to sync across all clients when using Fika, you'll have to use packets and do it manually. See the [Packet Tools](https://github.com/Jehree/SPT-LeaveItThere/wiki/Addon-Tools-%7C-Packet-Tools) as well as how [HomeComforts does it](https://github.com/Jehree/SPT-HomeComforts/blob/99bc93ce2c5110890022ec0ecbec5f0e5423cbb3/HomeComforts-Core/Items/SpaceHeater/SpaceHeater.cs#L128).

### Local Addon Data saved to a FakeItem
Located in the `FakeItem` class

See [code documentation for `GetAddonDataOrNull` and `PutAddonData`](https://github.com/Jehree/SPT-LeaveItThere/blob/7322badf9d87a9c2a3a0a1d0c4c53bac6d17ea83/LeaveItThere-Core/Components/FakeItem.cs#L313). Note that the `key` argument will be what the data is retrieved with, I recommend saving it as a constant with a unique name, i.e. "MyModName.MyItemBehavior".

Use this to save states, such as whether a lamp is switched on or off, directly to the LeaveItThere-ItemData json files so that when you re-enter a raid, it is there and available for you to implement persistence.

### Global Addon Data
Located in the singleton `Instance` property of the `LITSession` class

Same as local Addon Data on a `FakeItem`, except it is globally accessible instead of being associated with an item. [Code documentation](https://github.com/Jehree/SPT-LeaveItThere/blob/7322badf9d87a9c2a3a0a1d0c4c53bac6d17ea83/LeaveItThere-Core/Components/LITSession.cs#L229).

```C#
LITSession.Instance.PutGlobalAddonData
LITSession.Instance.GetGlobalAddonDataOrNull
```