## Continuous Events
Continuous events are available on the Chronoscope and ChronoscopeContinuous timers.  These are events that are triggered every time the timer is updated.

A method can be hooked into the continuous events of a timer using the [`AddContinuousListener`](API-Reference.Chronoscope-Class.Methods.AddContinuousListener) method, the method must accept a single float parameter that will be used to communicate the current normalised value of the timer.

### Example
```c#
public Chronoscope myChronoscopeTimer;

void Start()
{
    myChronoscopeTimer.AddContinuousListener(ContinuousTimerListener);
    myChronoscopeTimer.Start(true);
}

// This method will be called by the timer every time it updates
void ContinuousTimerListener(float normalisedTimerValue)
{
    Debug.Log("Current Normalised Timer Value: ", normalisedTimerValue);
}
```

## Discrete Events
Discrete events are available on the Chronoscope and ChronoscopeDiscrete timers.  These are events that are triggered at a particular time.

A method can be hooked into the discrete events of a timer using the [`AddDiscreteListener`](API-Reference.Chronoscope-Class.Methods.AddDiscreteListener) method, the method must accept no parameters and a normalised time must be provided when adding the listener.

### Example
```c#
public Chronoscope myChronoscopeTimer;

void Start()
{
    // Adds the 'DiscreteListener' method to the timer at 50%
    myChronoscopeTimer.AddDiscreteListener(0.5f, DiscreteTimerListener);
    myChronoscopeTimer.Start(true);
}

// This method will be called when the timer reaches 50%
void DiscreteTimerListener()
{
    Debug.Log("Discrete Event Called!");
}
```

If you need to convert between normalised and actual time for a given timer you can use the [`ActualToNormalisedTime`](API-Reference.Chronoscope-Class.Methods.ActualToNormalisedTime) and [`NormalisedToActualTime`](API-Reference.Chronoscope-Class.Methods.NormalisedToActualTime) methods.