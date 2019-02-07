# gcd
_This function returns the greatest common divisor of the given numbers_

### Syntax:
```csharp
gcd(n, x)
```

| Argument | Description|
|----------|------------|
|    `int` n    | First number |
|    `int` x    | The other number |

**Returns:** `int`

### Description:
The greatest common divisor of two numbers is the largest positive integer that divides each of the integers. For example: What is the greatest common divisor of 72 and 24?

Divisors of 72 are:

<img src="https://latex.codecogs.com/gif.latex?1,&space;2,&space;3,&space;4,&space;6,&space;8,&space;9,&space;12,&space;18,&space;24,&space;36,&space;72" title="1, 2, 3, 4, 6, 8, 9, 12, 18, 24, 36, 72" />

Divisors of 24 are:

<img src="https://latex.codecogs.com/gif.latex?1,&space;2,&space;3,&space;4,&space;6,&space;8,&space;12,&space;24" title="1, 2, 3, 4, 6, 8, 12, 24" />

Their greatest common divisor is **24**.

### Example:
```csharp
int value = gcd(54, 24);
```
This function sets `value` to 6.

Back to [number_functions](https://github.com/lofcz/SimplexRpgEngine/wiki/number-functions)