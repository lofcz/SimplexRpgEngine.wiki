# intercept_course
_Returns the motion direction for the object to hit the target object_

### Syntax:
```csharp
intercept_course(start, target, speed, targetSpeed, targetDirection)
```

| Argument | Description|
|----------|------------|
|    `Vector2` start    | Starting position of your object|
|    `Vector2` target   | Position of target object |
|    `float` speed   | Speed of your object |
|    `float` targetSpeed   | Speed of target object |
|    `float` targetDirection   | Motion direction of target object |

**Returns:** `double`

### Description:

This function returns the motion direction for the object to hit the target object.

### Example:
```csharp
double value = intercept_course(Position, new Vector2(Position.X + 512, Position.Y), 10, 5, 90);
```
This function will set value to 30,000016.

Back to [number_functions](https://github.com/lofcz/SimplexRpgEngine/wiki/number-functions)