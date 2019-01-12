# arctan2
Calculate the inverse tangent and returns an angle in radians

### Syntax:
```csharp
arctan2(x, y)
```

| Argument | Description|
|----------|------------|
|    `double` x    | Opposite side of triangle |
|    `double` y    | Adjacent side of triangle |

**Returns:** `double`

### Description:
This function returns the inverse tangent of an angle y/x in radians, where `y` is the opposite side of triangle and `x` is the adjacent side of triangle. If you want to return degrees instead of radians use function `darctan2()`.


### Example:
```csharp
double value;
value = arctan2(1, -1);
```
This code set `value` to 2,356195.

### Example:
```csharp
double value;
value = arctan2(1, 0);
```
This code set `value` to 1,570797.

Back to [number_functions](https://github.com/lofcz/SimplexRpgEngine/wiki/number-functions)