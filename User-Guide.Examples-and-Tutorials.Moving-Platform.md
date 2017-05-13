In this example we'll use a **Chronoscope** timer and **EasyLerp** to control a moving platform (or anything that moves between two points really).

_Note: The completed scene and all the assets I used are available in the Chronoscope Asset Package._

## Setting Up The Scene
* Create a scene for yourself and create an empty GameObject called '**MovingPlatform**'.
* Next add a Cube (or any model you wish) as a child of this and rename it '**PlatformModel**'
* Add two empty GameObjects as children of **MovingPlatform** and rename them to '**StartPoint**' and '**EndPoint**'.
* Place the **StartPoint** and **EndPoint** objects where you would like you platform to move from and to.
* You can add any extra scenery as you wish, I've added a floor and some blocks for the platform to move between.

We should have something like this now..

![MovingPlatformExample-ScenView-01](Images/MovingPlatformExample-SceneView-01.png)

..ok, so I constructed my platform from four smaller cubes and shoved them under '**PlatformModel**' as it looked a bit better in the scene and I'm too lazy to knock up a quick platform model, but the principle is the same!

Next, we'll write a quick script to bring everything together, create a C# script and name it **MovingPlatform.cs**.

## The (Very Short) MovingPlatform Script
To allow us to interface with **Chronoscope** we need to include the namespace, as follows

```c#
using ChronoscopeTools;
```

Within the class we need to declare a few public variables so that we can reference our objects and components in the inspector:

```c#
[Header("Component References")]
public Chronoscope PlatformMovementTimer;
public EasyLerp PlatformLerpProfile;

[Header("GameObject References")]
public Transform Platform;
public Transform StartPoint;
public Transform EndPoint;
```

The `Header` attributes just help to keep everything neat in the inspector.

Next we need a method to handle the continuous events from the **Chronoscope** timer, which must accept a single float value and return void..

```c#
private void PlatformTimerContinuousListener(float normalisedTimerValue)
{
    Platform.position = PlatformLerpProfile.Apply(StartPoint.position, EndPoint.position, normalisedTimerValue);
}
```

This uses the **EasyLerp** `Apply` method to find the spot between the start and end points where the platform currently needs to be.

Finally, we need to hook this method into the timer as follows..

```c#
void Start ()
{
    PlatformMovementTimer.AddContinuousListener(PlatformTimerContinuousListener);	
}
```

And that's all the scripting we need here!  The full class looks like this:

```c#
using UnityEngine;
using ChronoscopeTools;

public class MovingPlatform : MonoBehaviour
{
    [Header("Component References")]
    public Chronoscope PlatformMovementTimer;
    public EasyLerp PlatformLerpProfile;

    [Header("GameObject References")]
    public Transform Platform;
    public Transform StartPoint;
    public Transform EndPoint;
    	
    void Start ()
    {
        PlatformMovementTimer.AddContinuousListener(PlatformTimerContinuousListener);	
    }
	
    private void PlatformTimerContinuousListener(float normalisedTimerValue)
    {
        Platform.position = PlatformLerpProfile.Apply(StartPoint.position, EndPoint.position, normalisedTimerValue);
    }
}
```

## Setting Up Chronoscope
Drag and drop the **MovingPlatform.cs** script onto your **MovingPlatform** GameObject, then add a **Chronoscope** and **EasyLerp** using the _Component -> Chronoscope Tools_ menu.

We want the platform to move relatively slowly, so we'll set the **Duration** to 5 seconds.  We also want the platform to move backwards and forwards perpetually, so we'll enable **Loop** and **Ping Pong**.  As this is a platform, it's likely that we're affecting the physics simulations, so we'll check **Fixed Update** and set the **Source** to _Fixed Delta Time_.

![MovingPlatformExample-ScenView-01](Images/MovingPlatformExample-ChronoscopeInspector-01.png)

## Setting Up EasyLerp
Click on the **Profile** property, this will open up the Unity curve editor allowing us to edit our lerp profile.

We want the platform to look like it's got a bit of weight, so we'll ease in and out of the curve at each end.  We also want it to pause at each end point, so we'll add a flat section at each end where the platform is stationary.

![MovingPlatformExample-ScenView-01](Images/MovingPlatformExample-EasyLerpCurve-01.png)

## Hooking Everything Up
The final stage is to plug all your references in to the **MovingPlatform** component, so it looks like the image below

![MovingPlatformExample-ScenView-01](Images/MovingPlatformExample-CompleteInspector-01.png)

That's everything, click play and prepare to be stunned be your Mad Platform-Moving Skillz!  You can drag the start / end point wherever you like and the platform will happily oscillate between them.

![MovingPlatformGIF](Images/Moving-Platform-GIF.gif)

If you've made it this far without becoming incandescent with rage, you can carry on to the [the next example](User-Guide.Examples-and-Tutorials.SmashyBlocks) where we'll re-purpose our Moving Platform as a sequence of falling blocks.