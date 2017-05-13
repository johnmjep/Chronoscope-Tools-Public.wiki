The ChronoscopeDiscrete timer is optimised for scheduling discrete events.

![Chronoscope](Images/ChronoscopeDiscrete-Diagram-01.png)

You can add this timer using the component menu..

![Chronoscope](Images/ChronoscopeDiscrete-Component-Menu.png)

## Operation
This is a _scheduled_ timer, in that it does not update continually like the other two.  When you start the timer, all the events a scheduled to be executed at their given times using coroutine waits.  This means less code running perpetually.

The drawback of this is that the timer cannot be paused / resumed manually, and can only be paused by changing the Unity Time Scale to zero.. unless you set the timer **Source** to be `realTime` when even changing the Time Scale won't have any effect.

### Settings
The settings for the timer are described [here](User-Guide.Timer-Settings).

### Event Triggers
This timer can provide [Discrete](User-Guide.Continuous-and-Discrete-Events#discrete-events) events.

### Control
The timer is controlled in code, using the [`StartTimer`](API-Reference.ChronoscopeDiscrete-Class.Methods.StartTimer), [`ResetTimer`](API-Reference.ChronoscopeDiscrete-Class.Methods.ResetTimer) and [`StopTimer`](API-Reference.ChronoscopeDiscrete-Class.Methods.StopTimer) methods.  See the [API Reference](API-Reference) for more info.