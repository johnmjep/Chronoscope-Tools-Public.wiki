The settings available in the inspector are described below.

## Name
This is a descriptive name for the timer, useful for keeping things obvious and finding a particular timer when more than one is present on a GameObject.

## Duration
The duration in seconds that the timer will run for.

## Loop
When **Loop** is selected, the timer will automatically restart once it has finished.

## Ping-Pong
When **Ping-Ping** is selected, once the timer has reached it's end it will count backwards to the start.

## Optimise
This setting tells the timer to optimise the **Loop** and **Ping-Pong** settings when it is enabled, so that it doesn't waste time figuring out what to do every time it finishes.  The downside to this is that any changes made in the editor at runtime won't have any effect.

## Run On Awake
This setting determines whether the timer will start automatically when the GameObject is enabled, or if it needs to be started in code.

## Fixed Update
If your timer is affecting any physics objects then this setting should be used.  It will limit the timer to only updating after a fixed update frame.

## Source
This determines which of Unity's time sources is used to update the value of the timer, and the available options differ depending on the timer type.

#### Chronoscope & ChronoscopeContinuous
These have the most options available, refer to [`TimerSourceEnum`](API-Reference.Enums.TimerSourceEnum) in the [API Reference](API-Reference).

#### Chronoscope Discrete
As this timer relies on scheduled coroutines rather than continuous updates it has fewer options available, refer to [`WaitSourceEnum`](API-Reference.Enums.WaitSourceEnum) in the [API Reference](API-Reference).

## Color Scheme
Purely cosmetic, a number of schemes are available to pretty up your inspector if you don't like the default.  If you wish to change the available schemes you should have a look at /Chronoscope/Misc/ChronoscopeColorPresets.cs in your Unity assets folder.

![Chronoscope Color Schemes](Images/Chronoscope-Color-Schemes.png)



