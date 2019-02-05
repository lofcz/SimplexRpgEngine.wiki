# is_prime
_This function checks whether the input number is a prime number_

### Syntax:
```csharp
is_prime(n)
```

| Argument | Description|
|----------|------------|
|    `int` n    | The number you want to know if it is a prime number |

**Returns:** `bool`

### Description:
A prime number is a number that is divisible only by itself and 1 (e.g. 2, 3, 5, 7, 11). This function returns `1` if the input number is prime, or `0` if the number isn't prime.

### Example:
```csharp
bool value = is_prime(25);
```
25 is not prime - it is divisible by 5. This function will set `value` to 0.

### Example 2:
```csharp
int value = 0;
if (is_prime(13)){
value = 1;
}
```
13 is prime number. This function will set `value` 1.

Back to [number_functions](https://github.com/lofcz/SimplexRpgEngine/wiki/number-functions)