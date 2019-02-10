# rectangle_in_rectangle_all
_Returns a list of all the positions where the given rectangles intersect_

### Syntax:
```csharp
rectangle_in_rectangle_all(r1, r2)
```

| Argument | Description|
|----------|------------|
|    `RotatedRectangle` r1   | The first rectangle |
|    `RotatedRectangle` r2   | The other rectangle |

**Returns:** `list <Vector2>`

### Description:
This function returns a list of all positions - in `Vector2` format - where the given rectangles intersect.


### Example:
```csharp
List<Vector2> list = new List<Vector2>();

Vector2 p1r1 = new Vector2(0, 0);
Vector2 p2r1 = new Vector2(0, 16);
Vector2 p3r1 = new Vector2(16, 16);
Vector2 p4r1 = new Vector2(16, 0);
RotatedRectangle r1 = new RotatedRectangle(p1r1, p2r1, p3r1, p4r1);

Vector2 p1r2 = new Vector2(8, 8);
Vector2 p2r2 = new Vector2(8, 24);
Vector2 p3r2 = new Vector2(24, 24);
Vector2 p4r2 = new Vector2(24, 8);
RotatedRectangle r2 = new RotatedRectangle(p1r2, p2r2, p3r2, p4r2);

list = rectangle_in_rectangle_all(r1, r2);
```
This function will save positions: _8, 16_ and _16, 8_ to `list`.

Back to [number_functions](https://github.com/lofcz/SimplexRpgEngine/wiki/number-functions)