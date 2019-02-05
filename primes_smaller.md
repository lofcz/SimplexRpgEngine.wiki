# primes_smaller
_This function returns a list of lower prime numbers than the given number_

### Syntax:
```csharp
primes_smaller(n)
```

| Argument | Description|
|----------|------------|
|    `int` n    | The number from you want to get the lower primes |

**Returns:** `List<int>`

### Description:
A prime number is a number that is divisible only by itself and 1 (e.g. 2, 3, 5, 7, 11). This function returns all lower prime numbers in a list.

### Example:
```csharp
var numbers = new List<int>();
numbers = primes_smaller(10);
```
This function will set 4 values in the list `numbers` - 2, 3, 5 and 7.

Back to [number_functions](https://github.com/lofcz/SimplexRpgEngine/wiki/number-functions)