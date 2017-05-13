Next up, we're going to use **ChronoscopeDiscrete** to sequence some falling blocks, such as those a player might have to sprint under to satisfy the cruel whim of a developer.  Let's call these 'Smashy Blocks', as such is the tragic nomenclature of our times.

For the falling blocks themselves we're going to borrow _heavily_ from the [Moving Platform](User-Guide.Examples-and-Tutorials.Moving-Platform) example you looked at earlier (you did look at that, didn't you?).  Basically, this is going to be a platform that goes up and down rather than side to side, with a sudden drop and slow rise that we'll achieve using the **EasyLerp** profile.

The only other addition at this stage will be a public method allowing us to trigger the fall from the sequence controller.

_Note: This example is available in the Chronoscope-Tools Unity Asset Package._

## The SmashyBlock.cs Script
This is going to be based so heavily on **MovingPlatform.cs** that we'll start by copying that and renaming it to **SmashyBlock.cs**.  Don't forget to rename the class inside the file to match the filename or Unity will get upset.

After we make our changes the class will look like this:

```c#
using UnityEngine;
using ChronoscopeTools;

public class SmashyBlock : MonoBehaviour
{
    [Header("Component References")]
    public Chronoscope BlockFallTimer;
    public EasyLerp BlockLerpProfile;

    [Header("GameObject References")]
    public Transform Block;
    public Transform StartPoint;
    public Transform EndPoint;
    	
    void Start ()
    {        
        BlockFallTimer.AddContinuousListener(BlockTimerContinuousListener);
    }
	
    private void BlockTimerContinuousListener(float normalisedTimerValue)
    {
        Block.position = BlockLerpProfile.Apply(StartPoint.position, EndPoint.position, normalisedTimerValue);
    }

    public void TriggerFall()
    {
        BlockFallTimer.StartTimer(true);
    }
}
```

All we've done is rename a few things to reflect that this is a **SmashyBlock** and definitely not a **MovingPlatform**, and add the public method `TriggerFall()` that will allow us to externally control the sequencing of several blocks.

## The SmashyBlock Object
* Create yourself a new scene and pull in the **MovingPlatform** object that you totally remembered to make a prefab of (I didn't!).
* Rename the parent object to '**SmashyBlock**', and swap the platform model for a block like thing of your choosing.
* Position the **StartPoint** where you want the block to start falling from and the **EndPoint** where you would like it to land.
* Remove the **MovingPlatform.cs** script from the object and add our new **SmashyBlock.cs** script.
* Plug your references into the **SmashyBlock** component and then we can move on to setting up **Chronoscope** and **EasyLerp**.

### Setting up Chronoscope and EasyLerp
This time we want a one shot action that's triggered by something else, so we'll uncheck **Loop**, **Ping Pong** and **Run On Awake**.  Everything else can stay the same for the timer.

![ChronoscopeInspector](Images/SmashyBlockExample-ChronoscopeInspector-01.png)

We'll be using a more complex lerp profile this time out to simulate a sudden drop, then a slight bounce, a pause, and finally a slow rise back to the starting point..

![EasyLerp Profile](Images/SmashyBlock-Curve-02.png)

That's our SmashyBlock object finished, drag it down to the project window to make a prefab and then make two copies in the scene, so that you've got three blocks in a row for us to sequence in a moment.  Add scenery/eye candy as desired.

Mine looks like this so far:

![Scene View](Images/SmashyBlocksExample-SceneView-01.png)

## The Sequencer Object
Create an empty GameObject and name it **SmashyBlockSequencer**, then create a new C# script named **SmashyBlockSequencer.cs**.

Paste this code into the file:

```c#
using UnityEngine;
using ChronoscopeTools;

public class SmashyBlockSequencer : MonoBehaviour
{
    public ChronoscopeDiscrete SequenceTimer;

    public SmashyBlock[] SmashyBlocks;

    [Range(0, 1)]
    public float[] SequenceTimes;
        
    void Start ()
    {
        for (int i = 0; i < SmashyBlocks.Length; i++)
        {
            SequenceTimer.AddDiscreteListener(SequenceTimes[i], SmashyBlocks[i].GetComponent<SmashyBlock>().TriggerFall);
        }
        SequenceTimer.StartTimer();
    }
}
```

We have a reference to a **ChronoscopeDiscrete** timer, an array of **SmashyBlock** and an array of `float` that we'll use to set the sequence times of the blocks.  The `Range` attribute allows us to limit the floats to between 0 and 1, it also puts a fancy slider in the inspector.

The code in the `start` method is simply a loop that adds each of the `SmashyBlock` `TriggerFall` methods as a listener at the corresponding sequence time.  Finally we start the `SequenceTimer`.

Add this script to your **SmashyBlockSequencer** object back in Unity and then add a *ChronoscopeDiscrete* component from the _Component -> Chronoscope Tools_ menu.

### Setting Up ChronoscopeDiscrete
We need a **Duration** that's longer than the time it takes for a block to fall and rise again, which we've set to 5 seconds, so I've chosen 8 seconds here.  We also want the sequence to **Loop** and since we might want to pause the sequence we'll set the **Source** to _Scaled Time_.

![ChronoscopeDiscrete Inspector](Images/SmashyBlocksExample-ChronoscopeDiscreteInspector-01.png)

### Hooking Everything Up
Plug your **SmashyBlocks** into the **SmashyBlocksSequencer** and set the Sequence Times to those shown below, then we should be done..

![SmashyBlockSequencer](Images/SmashyBlocksExample-SequencerInspector-01.png)

Press play and pat yourself on the back for surviving another criminally vague tutorial!

![SmashyBlockGif](Images/Smashy-Blocks-Gif.gif)

But wait!  Something just isn't right, and if you're thinking that we need a bit of camera shake then you're a genius!  Join me over [here](User-Guide.Examples-and-Tutorials.Camera-Shake) to see how **Chronoscope** can help with that.