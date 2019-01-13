# arccos
_Returns the inverse cosine of value in radians_

### Syntax:
```csharp
arccos(x)
```

| Argument | Description|
|----------|------------|
|    `double` x    | The angle in radians to inverse cosine |

**Returns:** `double`

### Description:
This function returns the inverse cosine of `x` in radians. Any value other than between -1 and 1 returns NaN. If you want to return degrees instead of radians use function `darccos()`.


### Example:
```csharp
double value;
value = arccos(1);
```
This code will set `value` to 0.

### Example 2:
```csharp
double value;
value = arccos(5);
```
This code will set `value` to NaN.

Back to [number_functions](https://github.com/lofcz/SimplexRpgEngine/wiki/number-functions)