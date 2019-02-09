# triangle_in_triangle_all
_Returns a list of all the positions where the given triangles intersect_

### Syntax:
```csharp
triangle_in_triangle_all(t1, t2)
```

| Argument | Description|
|----------|------------|
|    `Triangle` t1   | First triangle |
|    `Triangle` t2   | Second triangle |

**Returns:** `list <Vector2>`

### Description:
This function returns a list of all positions - in `Vector2` format - where the given triangles intersect.


### Example:
```csharp
List<Vector2> list = new List<Vector2>();

Vector2 p1t1 = new Vector2(Position.X, Position.Y);
Vector2 p2t1 = new Vector2(Position.X + 16, Position.Y + 16);
Vector2 p3t1 = new Vector2(Position.X, Position.Y + 16);
Triangle t1 = new Triangle(p1t1, p2t1, p3t1);

Vector2 p1t2 = new Vector2(Position.X + 16, Position.Y + 16);
Vector2 p2t2 = new Vector2(Position.X + 32, Position.Y + 32);
Vector2 p3t2 = new Vector2(Position.X + 32, Position.Y + 16);
Triangle t2 = new Triangle(p1t2, p2t2, p3t2);

list = triangle_in_triangle_all(t1, t2);
```
This function will save //TODO to `list`.

Back to [number_functions](https://github.com/lofcz/SimplexRpgEngine/wiki/number-functions)