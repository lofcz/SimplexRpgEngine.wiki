# tan
Returns the tangent of value in radians

### Syntax:
```csharp
tan(x)
```

| Argument | Description|
|----------|------------|
|    `double` x    | The angle in radians to tangent |

**Returns:** `double`

### Description:
In a right angled triangle `tan(x)` = Opposite / Adjacent.
If you want to use degrees instead of radians use function `dtan()`.

_This function will accept any number excpept pi/2 plus multiples of pi. In that case the function return error due to returning infinity._

### Example:
```csharp
double x;
double value;
value = tan(5);
```
This code will set `value` to -3,380515.

Back to [number_functions](https://github.com/lofcz/SimplexRpgEngine/wiki/number-functions)