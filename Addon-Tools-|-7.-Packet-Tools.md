# Packet Tools

Fika ships with great tools to send and respond to custom packets, but implementing them can be a bit cumbersome, especially if you want to avoid errors if Fika is not installed.

Leave It There's Packet Tools do all of that for you, allowing you to send and respond to simple packets without needing to go through the setup, and will not break if Fika is not installed.

### How to do it
Class name: `LITPacketTools`

[Code Documentation](https://github.com/Jehree/SPT-LeaveItThere/blob/main/LeaveItThere-Core/Addon/LITPacketRegistration.cs)

[Home Comforts SpaceHeater state packet example](https://github.com/Jehree/SPT-HomeComforts/blob/99bc93ce2c5110890022ec0ecbec5f0e5423cbb3/HomeComforts-Core/Items/SpaceHeater/SpaceHeater.cs#L108)

[Where the SpaceHeater state packet is sent](https://github.com/Jehree/SPT-HomeComforts/blob/99bc93ce2c5110890022ec0ecbec5f0e5423cbb3/HomeComforts-Core/Items/SpaceHeater/SpaceHeater.cs#L128)

[Where it is registered](https://github.com/Jehree/SPT-HomeComforts/blob/99bc93ce2c5110890022ec0ecbec5f0e5423cbb3/HomeComforts-Core/Plugin.cs#L52)

Code documentation explains it all. Make sure all of your packets implement the singleton pattern and are registered in your addon plugin's `Awake()` function the way the Space Heater example is in HomeComforts.