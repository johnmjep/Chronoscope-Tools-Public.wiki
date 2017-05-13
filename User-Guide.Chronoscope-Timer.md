The Chronoscope timer is the most versatile of the tools, it provides everything that the ChronoscopeContinuous and ChronoscopeDiscrete timers offer but as a consequence doesn't run quite as efficiently.

![Chronoscope](Images/ChronoscopeDiagram-01.png)

You can add this timer using the component menu..

![ChronoscopeMenu](Images/Chronoscope-Component-Menu.png)

## Operation
This is a continually updated timer, it uses a coroutine that runs either every frame or after a fixed update frame (depending on the [Fixed Update](User-Guide.Timer-Settings#fixed-update) setting) and updates the timer value using the time source specified by the [Source](User-Guide.Timer-Settings#source) setting.

As it updates continually, this timer can be paused/resumed manually (i.e. by a method call rather than just by fiddling with the time scale as with ChronoscopeDiscrete).  

### Settings
The settings for the timer are described [here](User-Guide.Timer-Settings).

### Event Triggers
This timer can provide both [Discrete](User-Guide.Continuous-and-Discrete-Events#discrete-events) and [Continuous](User-Guide.Continuous-and-Discrete-Events#continuous-events) events.

### Control
The timer is controlled in code, using the [`StartTimer`](API-Reference.Chronoscope-Class.Methods.StartTimer), [`PauseTimer`](API-Reference.Chronoscope-Class.Methods.PauseTimer), [`ResetTimer`](API-Reference.Chronoscope-Class.Methods.ResetTimer) and [`StopTimer`](API-Reference.Chronoscope-Class.Methods.StopTimer) methods.  See the [API Reference](API-Reference) for more info.
