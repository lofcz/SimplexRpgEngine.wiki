# dsin
_Returns the sine of value in degrees_

### Syntax:
```csharp
dsin(x)
```

| Argument | Description|
|----------|------------|
|    `double` x    | The angle in degrees to sine |

**Returns:** `double`

### Description:
In a right angled triangle `dsin(x)` = Opposite / Hypotenuse.
If you want to use radians instead of degrees use function `sin()`.

### Example:
```csharp
double value;
value = dsin(90);
```
This code will set `value` to 1.

### Example:
```csharp
double value;
value = dsin(-245);
```
This code will set `value` to 0,906308.


Back to [number_functions](https://github.com/lofcz/SimplexRpgEngine/wiki/number-functions)