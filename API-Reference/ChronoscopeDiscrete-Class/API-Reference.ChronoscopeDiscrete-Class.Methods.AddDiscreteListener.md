### Description
Adds a listener method at the specified normalised event time.

```c#
public void AddDiscreteListener(float normalisedEventTime, DiscreteListener listener)
```

### Parameters
|Parameter|Description|
|:---|:---|
|**normalisedEventTime**|The normalised (between 0 and 1) time that the listener should be triggered at|
|**listener**|The listener method to be triggered|

### See Also
* [`DiscreteListener`](API-Reference.Delegates.DiscreteListener) 
* [`ActualToNormalisedTime`](API-Reference.ChronoscopeDiscrete-Class.Methods.ActualToNormalisedTime)