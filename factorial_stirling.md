# factorial_stirling
_This function returns Stirling's approximation of the factorial of the given number_

### Syntax:
```csharp
factorial_stirling(n)
```

| Argument | Description|
|----------|------------|
|    `int` n    | The given number |

**Returns:** `int`

### Description:
Stirling's approximation (or Stirling's formula) is an approximation for [factorials](https://github.com/lofcz/SimplexRpgEngine/wiki/factorial/). It is a good approximation, leading to accurate results even for small values of n. This function is much way faster then factorial.

### Example:
```csharp
int value = factorial_stirling(5);
```
This Function will set `value` to 118. Correct result of 5! is 120, so the acuraccy for number 5 is _98,3%_.

### Example 2:
```csharp
int value = factorial_stirling(10);
```
This Function will set `value` to 3598695. Correct result of 10! is 3628800, so the acuraccy for number 10 is _99,17%_.

Back to [number_functions](https://github.com/lofcz/SimplexRpgEngine/wiki/number-functions)