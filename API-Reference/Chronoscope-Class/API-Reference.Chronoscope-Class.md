## Description
The Chronoscope class is a Monobehaviour component that provides [continuous](User-Guide.Continuous-and-Discrete-Events#continuous-events) and [discrete](User-Guide.Continuous-and-Discrete-Events#discrete-events) event triggers.  More information about this component can be found [here](User-Guide.Chronoscope-Timer).

## Variables
|Name|Description|
|:--------------------|:---|
|[`Name`](API-Reference.Common-Variables.Name)              |Descriptive name of the timer|
|[`Running`](API-Reference.Common-Variables.Running)           |Timer running flag|
|[`Loop`](API-Reference.Common-Variables.Loop)              |Loop setting|
|[`PingPong`](API-Reference.Common-Variables.PingPong)          |Ping-Pong setting|
|[`RunOnAwake`](API-Reference.Common-Variables.RunOnAwake)        |Will the timer run automatically on start|
|[`Duration`](API-Reference.Common-Variables.Duration)          |The duration in seconds of the timer|
|[`Value`](API-Reference.Continuous-Only-Variables.Value)             |The current value of the timer in seconds|
|[`NormalisedValue`](API-Reference.Continuous-Only-Variables.NormalisedValue)   |The normalised value of the timer|
|[`Source`](API-Reference.Continuous-Only-Variables.Source)            |The time source used to update the timer|
|[`FixedUpdate`](API-Reference.Common-Variables.FixedUpdate)       |Does the timer affect physics objects|
|[`TimerDirectionFlag`](API-Reference.Common-Variables.TimerDirectionFlag)      |Current direction of the timer (see Ping-Pong)|

## Public Methods
|Name|Description|
|:---|:---|
|[`StartTimer`](API-Reference.Chronoscope-Class.Methods.StartTimer)|Starts/Resumes the timer
|[`PauseTimer`](API-Reference.Chronoscope-Class.Methods.PauseTimer)|Pauses the timer (without resetting it)
|[`StopTimer`](API-Reference.Chronoscope-Class.Methods.StopTimer)|Stops and resets the timer
|[`ResetTimer`](API-Reference.Chronoscope-Class.Methods.ResetTimer)|Resets the timer
|[`AddDiscreteListener`](API-Reference.Chronoscope-Class.Methods.AddDiscreteListener)|Adds a listener event at a specified time
|[`RemoveDiscreteListener`](API-Reference.Chronoscope-Class.Methods.RemoveDiscreteListener)|Removes a listener event at the specified time
|[`RemoveAllDiscreteListeners`](API-Reference.Chronoscope-Class.Methods.RemoveAllDiscreteListeners)|Removes all discrete triggers listeners
|[`AddContinuousListener`](API-Reference.Chronoscope-Class.Methods.AddContinuousListener)|Adds a continuous listeners
|[`RemoveContinuousListener`](API-Reference.Chronoscope-Class.Methods.RemoveContinuousListener)|Removes a continuous listener
|[`RemoveAllContinuousListeners`](API-Reference.Chronoscope-Class.Methods.RemoveAllContinuousListeners)|Removes all continuous listeners
|[`ActualToNormalisedTime`](API-Reference.Chronoscope-Class.Methods.ActualToNormalisedTime)|Helper to convert time in seconds to normalised time
|[`NormalisedToActualTime`](API-Reference.Chronoscope-Class.Methods.NormalisedToActualTime)|Helper to convert normalised time to seconds
