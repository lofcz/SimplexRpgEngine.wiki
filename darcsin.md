# darcsin
_Returns the inverse sine of value in degrees_

### Syntax:
```csharp
darcsin(x)
```

| Argument | Description|
|----------|------------|
|    `double` x    | The angle in degrees to inverse sine |

**Returns:** `double`

### Description:
This function returns the inverse sine of `x` in degrees. Any value other than between -1 and 1 returns NaN. If you want to return radians instead of degrees use function `arcsin()`.


### Example:
```csharp
double value;
value = darcsin(-1);
```
This code will set `value` to -89,992868.

### Example 2:
```csharp
double value;
value = darcsin(5);
```
This code will set `value` to NaN.

Back to [number_functions](https://github.com/lofcz/SimplexRpgEngine/wiki/number-functions)