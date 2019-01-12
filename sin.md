# sin
Returns the sine of value in radians

### Syntax:
```csharp
sin(x)
```

| Argument | Description|
|----------|------------|
|    `double` x    | The angle in radians to sine |

**Returns:** `double`

### Description:
In a right angled triangle `sin(x)` = Opposite / Hypotenuse.
If you want to use degrees instead of radians. use function `degtorad()`.

### Example:
```csharp
double x;
double value;
if (sin(x) > 0){
    value = 1;
}
```
This code will set `value` to 1, if the angle `x` is between 0 and pi radians.

### Example 2:
```csharp
double x;
double value;
if (sin(degtorad(x)) > 0){
    value = 1;
}
```
This code will set `value` to 1, if the angle `x` is between 0 and 180 degrees.

Back to [number_functions](https://github.com/lofcz/SimplexRpgEngine/wiki/number-functions)