EasyLerp uses a Unity `AnimationCurve` as a profile that can be used to lerp between two points, it also includes methods to do just that (provided you're lerping between floats, Vector2's or Vector3's).

There's really not much to this component, but it's so handy when used in conjunction with the timers that I wanted to include it.

![EasyLerp](Images/EasyLerp.png)

EasyLerp can be added from the component menu..

![EasyLerp-Menu](Images/EasyLerp-Component-Menu.png)

## Operation
When combined with the normalised output of a Chronoscope timer, EasyLerp can make your life much easier.  See the examples section for ideas on how it might help you.

### Settings
#### Name
This is descriptive name that can be used for distinguishing between multiple EasyLerp components.

#### Profile
The profile curve is edited in the inspector as normal, values at time > 1 or time < 0 will be ignored.

### Apply
The 'Apply' method is more or less all there is to using this tool, it's described [here](API-Reference.EasyLerp-Class.Methods.Apply)