## Description
The Chronoscope class is a Monobehaviour component that provides [discrete](User-Guide.Continuous-and-Discrete-Events#discrete-events) event triggers.  More information about this component can be found [here](User-Guide.ChronoscopeDiscrete-Timer).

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
|[`LastNormalisedEventTime`](API-Reference.Discrete-Only-Variables.LastNormalisedEventTime)   |The normalised time of the last triggered event|
|[`Source`](API-Reference.Discrete-Only-Variables.Source)            |The time source used to update the timer|
|[`FixedUpdate`](API-Reference.Common-Variables.FixedUpdate)       |Does the timer affect physics objects|
|[`TimerDirectionFlag`](API-Reference.Common-Variables.TimerDirectionFlag)      |Current direction of the timer (see Ping-Pong)|

## Public Methods
|Name|Description|
|:---|:---|
|[`StartTimer`](API-Reference.ChronoscopeDiscrete-Class.Methods.StartTimer)|Starts the timer
|[`StopTimer`](API-Reference.ChronoscopeDiscrete-Class.Methods.StopTimer)|Stops and resets the timer
|[`ResetTimer`](API-Reference.ChronoscopeDiscrete-Class.Methods.ResetTimer)|Resets the timer
|[`AddDiscreteListener`](API-Reference.ChronoscopeDiscrete-Class.Methods.AddDiscreteListener)|Adds a listener event at a specified time
|[`RemoveDiscreteListener`](API-Reference.ChronoscopeDiscrete-Class.Methods.RemoveDiscreteListener)|Removes a listener event at the specified time
|[`RemoveAllDiscreteListeners`](API-Reference.ChronoscopeDiscrete-Class.Methods.RemoveAllDiscreteListeners)|Removes all discrete triggers listeners
|[`ActualToNormalisedTime`](API-Reference.ChronoscopeDiscrete-Class.Methods.ActualToNormalisedTime)|Helper to convert time in seconds to normalised time
|[`NormalisedToActualTime`](API-Reference.ChronoscopeDiscrete-Class.Methods.NormalisedToActualTime)|Helper to convert normalised time to seconds
