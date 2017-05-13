### Description
Overloaded method that will either return the interpolated value from the provided alpha or provide a point interpolated between two points using the profile.

```c#
public float Apply(float alpha);
public float Apply(float start, float end, float alpha);
public Vector2 Apply(Vector2 start, Vector2 end, float alpha);
public Vector3 Apply(Vector3 start, Vector3 end, float alpha);
```

### Overloads
```c#
public float Apply(float alpha);
```
#### Parameters
|Parameter|Description|
|:---|:---|
|**alpha**|The normalized input to evaluate|

#### Returns
The evaluated value.

***

```c#
public float Apply(float start, float end, float alpha);
public Vector2 Apply(Vector2 start, Vector2 end, float alpha);
public Vector3 Apply(Vector3 start, Vector3 end, float alpha);
```
#### Parameters
|Parameter|Description|
|:---|:---|
|**start**|The start value to lerp from|
|**end**|The end value to lerp to|
|**alpha**|The normalized input to evaluate|

#### Returns
The point between the start and end given by the evaluated alpha.