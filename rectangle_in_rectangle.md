# rectangle_in_rectangle
_Checks if two given rectangles intersect._

### Syntax:
```csharp
rectangle_in_rectangle(r1, r2)
```

| Argument | Description|
|----------|------------|
|    `Rectangle` r1   | The first rectangle |
|    `Rectangle` r2   | The other rectangle |

**Returns:** `bool`

### Description:
This function checks if the two given rectangles intersect in at least one position.

### Example:
```csharp
rectangle_in_rectangle(new Rectangle(0, 0, 10, 10), new Rectangle(5, 5, 10, 10));
```
This function returns true.

Back to [number_functions](https://github.com/lofcz/SimplexRpgEngine/wiki/number-functions)