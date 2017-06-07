## Description
The ChronoscopeContinuous class is a Monobehaviour component that provides [continuous](User-Guide.Continuous-and-Discrete-Events#continuous-events) event triggers.  More information about this component can be found [here](User-Guide.ChronoscopeContinuous-Timer).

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
|[`StartTimer`](API-Reference.ChronoscopeContinuous-Class.Methods.StartTimer)|Starts/Resumes the timer
|[`PauseTimer`](API-Reference.ChronoscopeContinuous-Class.Methods.PauseTimer)|Pauses the timer (without resetting it)
|[`StopTimer`](API-Reference.ChronoscopeContinuous-Class.Methods.StopTimer)|Stops and resets the timer
|[`ResetTimer`](API-Reference.ChronoscopeContinuous-Class.Methods.ResetTimer)|Resets the timer
|[`AddContinuousListener`](API-Reference.ChronoscopeContinuous-Class.Methods.AddContinuousListener)|Adds a continuous listeners
|[`RemoveContinuousListener`](API-Reference.ChronoscopeContinuous-Class.Methods.RemoveContinuousListener)|Removes a continuous listener
|[`RemoveAllContinuousListeners`](API-Reference.ChronoscopeContinuous-Class.Methods.RemoveAllContinuousListeners)|Removes all continuous listeners
|[`ActualToNormalisedTime`](API-Reference.ChronoscopeContinuous-Class.Methods.ActualToNormalisedTime)|Helper to convert time in seconds to normalised time
|[`NormalisedToActualTime`](API-Reference.ChronoscopeContinuous-Class.Methods.NormalisedToActualTime)|Helper to convert normalised time to seconds
