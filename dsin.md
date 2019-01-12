# dsin
Returns the sine of value in degrees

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
double x;
double value;
if (dsin(x) > 0){
    value = 1;
}
```
This code will set `value` to 1, if the angle `x` is between 0 and 180 degrees.


Back to [number_functions](https://github.com/lofcz/SimplexRpgEngine/wiki/number-functions)