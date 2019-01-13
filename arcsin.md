# arcsin
_Returns the inverse sine of value in radians_

### Syntax:
```csharp
arcsin(x)
```

| Argument | Description|
|----------|------------|
|    `double` x    | The angle in radians to inverse sine |

**Returns:** `double`

### Description:
This function returns the inverse sine of `x` in radians. Any value other than between -1 and 1 returns NaN. If you want to return degrees instead of radians use function `darcsin()`.

### Example:
```csharp
double value;
value = arcsin(1);
```
This code will set `value` to 1,570797.

### Example 2:
```csharp
double value;
value = arcsin(5);
```
This code will set `value` to NaN.

Back to [number_functions](https://github.com/lofcz/SimplexRpgEngine/wiki/number-functions)