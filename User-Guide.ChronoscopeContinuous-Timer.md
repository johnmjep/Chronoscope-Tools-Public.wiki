The Chronoscope timer is optimised for [Continuous Events](User-Guide.Continuous-and-Discrete-Events#continuous-events), but can still be manually paused / resumed in the same way as [Chronoscope](User-Guide.Chronoscope-Timer).

![Chronoscope](Images/ChronoscopeContinuous-Diagram-01.png)

You can add this timer using the component menu..

![Chronoscope](Images/ChronoscopeContinuous-Component-Menu.png)

## Operation
This is a continually updated timer, it uses a coroutine that runs either every frame or after a fixed update frame (depending on the [Fixed Update](User-Guide.Timer-Settings#fixed-update) setting) and updates the timer value using the time source specified by the [Source](User-Guide.Timer-Settings#source) setting.

As it updates continually, this timer can be paused/resumed manually (i.e. by a method call rather than just by fiddling with the time scale as with ChronoscopeDiscrete).  

### Settings
The settings for the timer are described [here](User-Guide.Timer-Settings).

### Event Triggers
This timer can provide [Continuous](User-Guide.Continuous-and-Discrete-Events#continuous-events) events.

### Control
The timer is controlled in code, using the [`StartTimer`](API-Reference.Chronoscope-Class.Methods.StartTimer), [`PauseTimer`](API-Reference.Chronoscope-Class.Methods.PauseTimer), [`ResetTimer`](API-Reference.Chronoscope-Class.Methods.ResetTimer) and [`StopTimer`](API-Reference.ChronoscopeContinuous-Class.Methods.StopTimer) methods.  See the [API Reference](API-Reference) for more info.
