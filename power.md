# power
_Returns given number `x` multiplied by itself `n`-times_

### Syntax:
```csharp
power(x, n)
```

| Argument | Description|
|----------|------------|
|    `double` x    | The number to multiply by itself |
|    `double` n    | How many times to multiply x by itself |

**Returns:** `double`

### Description:
This function returns the number `x` multiplied by itself `n`-times. For example, `power(5,2)` will multiply 5 by itself 2 times and return 25, which is the same as 5*5 = 25.


### Example:
```csharp
double value;
value = power(5, 3);
```
This code set `value` to 125.

### Example 2:
```csharp
double value;
value = power(-4, 2);
```
This code set `value` to 16.

### Example 3:
```csharp
double value;
value = power(16, -2);
```
This code set `value` to 0,003907.

Back to [number_functions](https://github.com/lofcz/SimplexRpgEngine/wiki/number-functions)