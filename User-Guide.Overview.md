The Chronoscope toolset features three timers that operate in slightly different ways, all of the timers utilise coroutines to avoid cluttering the Unity Update.

## Chronoscope
![Chronoscope](Images/Chronoscope.png)

This is the most versatile of the tools, it allows:
* Discrete Events
* Continuous Events
* Selectable Time Source
* Manual Pause & Resume

Find out more [here](User-Guide.Chronoscope-Timer).

## Chronoscope Continuous
![ChronoscopeContinuous](Images/ChronoscopeContinuous.png)

This is very similar to the standard Chronoscope but without Discrete Events, this enables it to run a little more efficiently.

## Chronoscope Discrete
![ChronoscopeDiscrete](Images/ChronoscopeDiscrete.png)

This timer is optimised to allow only DiscreteEvents, and is perhaps the least flexible.  It also has the limitation that it cannot be manually paused / resumed in code.