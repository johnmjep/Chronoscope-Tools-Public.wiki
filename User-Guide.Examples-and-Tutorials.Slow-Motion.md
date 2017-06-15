In this example we'll use ChronoscopeContinuous to control a slow motion effect in the [**SmashyBlocks**](User-Guide.Examples-and-Tutorials.SmashyBlocks) scene.  This works by changing `Time.timeScale` over the duration of the timer.  We can make sure that the slow motion doesn't affect the timing of Chronoscope by setting our Source to use unscaled deltaTime.

## The SlowMotionController.cs Script
Create a new script called **SlowMotionController.cs** and paste in the following code, which we'll go through in a moment.

```c#
using UnityEngine;
using ChronoscopeTools;

[RequireComponent(typeof(ChronoscopeContinuous))]
public class SlowMotionController : MonoBehaviour
{
    private ChronoscopeContinuous _slowMotionTimer;

    public AnimationCurve SlowMotionProfile;
    public float MinimumTimeScale = 0.5f;

    private float _fixedDeltaTime;
	
    void Start ()
    {
        _slowMotionTimer = GetComponent<ChronoscopeContinuous>();
        _slowMotionTimer.AddContinuousListener(UpdateSlowMotion);
        _fixedDeltaTime = Time.fixedDeltaTime;
    }	
	
    void Update ()
    {
	if (Input.GetKeyDown(KeyCode.S) && !_slowMotionTimer.Running)
        {
            _slowMotionTimer.StartTimer(true);
        }
    }

    private void UpdateSlowMotion(float normalisedTime)
    {        
        Time.timeScale = MinimumTimeScale + ((1 - MinimumTimeScale) * SlowMotionProfile.Evaluate(normalisedTime));
        Time.fixedDeltaTime = _fixedDeltaTime * Time.timeScale;
    }
}
```

### Class Attributes
The `RequireComponent` attribute will ensure the **ChronoscopeContinuous** component is present on the GameObject.

### Class Variables
* `_slowMotionTimer` holds a private reference to our timer.
* `SlowMotionProfile` allows us to set up a curve int the inspector for the 'fade' in and out of the effect.
* `MinimumTimeScale` is a float that specifies how low the timeScale will go, so that we can edit it without having to fiddle with all the handles in the curve profile.
* `_fixedDeltaTime` is where we'll keep a record of the original `Time.fixedDeltaTime`, so that we can scale our physics interval relative to it.

### The `Start` Method
In the start method we grab a reference to our ***ChronoscopeContinuous*** component, add a continuous listener method (described below) and log the original value of `Time.fixedDeltaTime` so that we can scale it later.

### The `Update` Method
The code in this method is just a fudge to trigger the effect when you press 's', in reality you'd trigger it from another system.

### The `UpdateSlowMotion` Method
First we work out and apply the basic timeScale, which is done based on the `MinimumTimeScale`, the `normalisedTime` from the timer and the `SlowMotionProfile.

Secondly, we apply that timeScale to Time.fixedDeltaTime.  If we don't do this, our physics operations (or anything running from Time.fixedDeltaTime) will look very jerky.

## Setting Up The GameObject
Back in Unity, create an empty GameObject called **SlowMotionController**, and drag the **SlowMotionController.cs** script onto it.  This should automatically add a **ChronoscopeContinuous** component thanks to the `RequiresComponent` attribute.

Set the inspector up as below..

![SlowMotion-Inspector](Images/SlowMotionExample-Inspector.png)

And we're done, run the scene and when you press 's' time should slow down for a brief duration.  In my scene I've also dropped in a **MovingPlatform** from the earlier [example](User-Guide.Examples-and-Tutorials.Moving-Platform) to make it more obvious.

