# point_in_circle
_Check if a given point is within a given circle_

### Syntax:
```csharp
point_in_circle(point, pos, rad)
```

| Argument | Description|
|----------|------------|
|    `Vector2` point   | Position of the given point |
|    `Vector2` pos   | Position of the center of the given circle |
|    `double` rad   | Radius of the circle |

**Returns:** `bool`

### Description:

This function checks if the point on position `point` is within a given circle. The circle is determined by center position `pos` and by the radius `rad`.

### Example:
```csharp
point_in_circle(new Vector2(100, 0), new Vector2(0, 0), 100);
```
This function returns true.

Back to [number_functions](https://github.com/lofcz/SimplexRpgEngine/wiki/number-functions)