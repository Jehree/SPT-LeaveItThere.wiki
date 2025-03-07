# Packet Tools
[Code Documentation](https://github.com/Jehree/SPT-LeaveItThere/blob/main/LeaveItThere-Core/Addon/LITPacketRegistration.cs)

[Home Comforts SpaceHeater state packet example](https://github.com/Jehree/SPT-HomeComforts/blob/99bc93ce2c5110890022ec0ecbec5f0e5423cbb3/HomeComforts-Core/Items/SpaceHeater/SpaceHeater.cs#L108)

Code documentation explains it all. Make sure all of your packets implement the singleton pattern and are registered in your addon plugin's `Awake()` function the way the Space Heater example is in HomeComforts.