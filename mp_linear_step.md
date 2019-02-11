# mp_linear_step
_Returns false when colliding while moving with object_

### Syntax:
```csharp
mp_linear_step(Goal, StepSize)
```

| Argument | Description|
|----------|------------|
| `Vector2` Goal | Target position to move |
| `int`  StepSize | Pixels to move per call |

**Returns:** `bool`

### Description:
This function will move with an object to a target position if an object will collide with another instance, a function will return false.

### Example:
```csharp
if (mp_linear_step(new Vector2(10, 10), 20) == false)
{
    show_message("hello world");
}
```
Above code will move with an object to X: 10, Y:10 if there will be an object in a way function will return `false`.

Back to [Motion Planning](https://github.com/lofcz/SimplexRpgEngine/wiki/Motion-Planning)