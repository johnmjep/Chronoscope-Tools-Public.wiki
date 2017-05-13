What we'll do here is use **ChronoscopeContinuous** to help us apply some camera shake to our [Smashy Blocks](User-Guide.Examples-and-Tutorials.SmashyBlocks).

## The Camera Dolly
Start by creating an empty game object called '**CameraDolly**'.  A camera dolly is a device used for smoothly moving a camera.

_Smooth!?  But I thought we were trying to shake it!?_

We want our camera shake to be _relative_ to the position the camera _should_ be in.  We don't, for example, want it to gradually shake itself off into the sky.  Also, if we want our camera to be moving while we shake it - to follow a character for example - then we'll need a point of reference that isn't rattling.  Enter the dolly..

Drag your camera onto the **CameraDolly** object to make it a child, now when you want to move the camera around the scene you should move the dolly instead.

## How will this work?
The basic procedure is to move the camera on it's X and Y axis by a random amount (within a certain distance) every frame, to give the impression that it's shaking.  Unity has a handy function to help us with this called `Random.insideUnitCircle`.

## The **CameraShake** Script
Create a new C# script called **CameraShake.cs**, and paste the following code in..

```c#
using UnityEngine;
using ChronoscopeTools;
```

Nothing fancy here, just the standard UnityEngine and ChronoscopeTools required for interfacing with ChronoscopeContinuous.

```c#
[RequireComponent(typeof(ChronoscopeContinuous))]
public class CameraShake : MonoBehaviour
{    
    private float _magnitude = 1;
    
    public AnimationCurve ShakeFalloff;
    private ChronoscopeContinuous _shakeTimer;
```

The `RequireComponent` attribute will ensure that a **ChronoscopeContinuous** component is present on the GameObject when this script is added, allowing us to grab a reference to it in code without worrying that the developer forgot to include it.

The `_magnitude` variable to hold the magnitude of the camera shake for the duration of the effect.  
The `ShakeFalloff` will be an animation curve (I like animation curves) that will control the way the shake decays over time.

The `_shakeTimer` is a reference to our timer.  We've made it private this time as we're going to set our reference in code and no one should be accessing it externally through this class.

```c#
void Awake()
{        
    _shakeTimer = GetComponent<ChronoscopeContinuous>();
    _shakeTimer.AddContinuousListener(UpdateShake);
}

private void UpdateShake(float normalisedTime)
{
    ApplyShakeOffset(GetShakeOffset(_magnitude * ShakeFalloff.Evaluate(normalisedTime)));
}
```

In the `Awake` method we find our **ChronoscopeContinuous** component and add the `UpdateShake` method as a listener.  We don't start the timer, otherwise that camera would never stop a-shaking.

The `UpdateShake` method calls some methods described below.  Ultimately, it gets a `Vector2` offset from `GetShakeOffset`, and then passes that to `ApplyShakeOffset` which - you guessed it - applies the offset to the camera position.

```c#
public void StartShake(float magnitude, float duration)
{ 
    _magnitude = magnitude;
    _shakeTimer.Duration = duration;
    _shakeTimer.StartTimer(true);
}
```

The aptly named `StartShake` method triggers a camera shake for the specified duration and magnitude.  We use the values to set up the timer before starting it.

```c#
private Vector2 GetShakeOffset(float magnitude)
{
    return (Random.insideUnitCircle * magnitude);
}
```	

`GetShakeOffset` uses Unity's `Random.insideUnitCircle` to give us a Vector2 that we can use to offset the camera position, we multiply that by our magnitude (which will typically be quite small, as jumping the camera around by a full unit might induce a seizure).

```c#
private void ApplyShakeOffset(Vector2 offset)
{
    // Copy the parent position
    Vector3 newPosition = transform.parent.position;

    // Add the x & y offset to it
    newPosition.x += offset.x;
    newPosition.y += offset.y;

    // Set the position to the newPosition
    transform.position = newPosition;
}
```

Finally, we have the `ApplyShakeOffset` method, this copies the parent location (so that we're moving relative to that), adds an X and Y offset  to the copy using our offset, and then sets the camera position to the new position.

## Setting Up the Components
Drag your new CameraShake script onto your camera, if all works as expected it should automatically create a ChronoscopeContinuous component thanks to the `RequiresComponent` attribute.

Set the components up as shown below, we don't need to do much with Chronoscope as we're sorting it out in code.

![CameraShakeInspector](Images/CameraShakeExample-CameraInspector.png)

## Triggering the Shake
The last step is to trigger the camera shake when our blocks hit the ground.  To do that we'll make the following changes to the **SmashyBlock.cs** script:

Add this class level variable to hold a reference to our **CameraShake** component:

```c#
private CameraShake mainCameraShaker;
```

In `Start()` add the following lines:

```c#
mainCameraShaker = GameObject.FindGameObjectWithTag("MainCamera").GetComponent<CameraShake>();
BlockFallTimer.AddDiscreteListener(0.013f, BlockTimerFallListener);
```

0.013f is the normalised time where our block hits the ground, which I took from the EasyLerp profile.  `BlockTimerFallListener` is a reference to the method below:

```c#
private void BlockTimerFallListener()
{
    mainCameraShaker.StartShake(0.06f, 0.5f);
}
```

I arrived at a magnitude of 0.06 and a duration of 0.5s by experimentation.  That should be everything set up now, press play and prepare to be shaken.  Notice how much a little shake adds to the sense of weight?

![CameraShakeGif](Images/Camera-Shake-Gif.gif)



