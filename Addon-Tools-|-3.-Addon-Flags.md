# Addon Flags
[Code Documentation](https://github.com/Jehree/SPT-LeaveItThere/blob/7322badf9d87a9c2a3a0a1d0c4c53bac6d17ea83/LeaveItThere-Core/Components/FakeItem.cs#L18)

Addon flags are a set of a few settings you can set on a `FakeItem` to tweak how Leave It There treats them. Code documentation is mostly self explanatory.

Set them inside a `OnFakeItemInitialized` event subscription:
```
fakeItem.Flags.MoveModeDisabled = true;
```
