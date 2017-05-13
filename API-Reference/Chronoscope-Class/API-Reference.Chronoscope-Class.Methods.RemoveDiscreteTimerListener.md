### Description
Removes a listener method at the specified normalised event time.

```c#
public bool RemoveDiscreteTimerListener(float normalisedEventTime, DiscreteListener listener)
```

### Parameters
|Parameter|Description|
|:---|:---|
|**normalisedEventTime**|The normalized (between 0 and 1) time that the listener is registered at|
|**listener**|The listener method to be removed|

### Returns
`true` if the listener was removed, `false` if it was not found.

### See Also
* [`DiscreteListener`](API-Reference.Delegates.DiscreteListener) 
* [`ActualToNormalisedTime`](API-Reference.Chronoscope-Class.Methods.ActualToNormalisedTime)