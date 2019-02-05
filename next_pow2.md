# next_pow2
_This function returns the smallest power of two that is greater than or equal to the given number_

### Syntax:
```csharp
next_pow2(n)
```

| Argument | Description|
|----------|------------|
|    `int` n    | The given number |

**Returns:** `int`

### Description:
This function returns the smallest power of two that is greater than or equal to the given `n` number.

### Example:
```csharp
int value = next_pow2(128);
```
128 is already power of 2 - this function will set `value` to 128.

### Example 2:
```csharp
int value = next_pow2(300);
```
Nearest power of two that is higher than 300 is 512 - this function will set `value` to 512.

Back to [number_functions](https://github.com/lofcz/SimplexRpgEngine/wiki/number-functions)