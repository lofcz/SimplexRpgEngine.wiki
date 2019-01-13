# dtan
_Returns the tangent of value in degrees_

### Syntax:
```csharp
dtan(x)
```

| Argument | Description|
|----------|------------|
|    `double` x    | The angle in degrees to tangent |

**Returns:** `double`

### Description:
In a right angled triangle `dtan(x)` = Opposite / Adjacent.
If you want to use radians instead of degrees use function `tan()`.

_This function will accept any number excpept 90 degrees plus-minus multiples of 180. In that case the function return error due to returning infinity._

### Example:
```csharp
double value;
value = dtan(0);
```
This code will set `value` to 0.

### Example:
```csharp
double value;
value = dtan(-245);
```
This code will set `value` to -2,144507.

Back to [number_functions](https://github.com/lofcz/SimplexRpgEngine/wiki/number-functions)