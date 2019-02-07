# lcm
_This function returns the least common multiple of the given numbers_

### Syntax:
```csharp
lcm(n,x)
```

| Argument | Description|
|----------|------------|
|    `int` n    | First number |
|    `int` x    | The other number |

**Returns:** `int`

### Description:
The least common multiple of two numbers is the smallest positive integer that is divisible by both a and b. For exapmle: What is the least common multiple of 4 and 6?

Multiples of 4 are:

<img src="https://latex.codecogs.com/gif.latex?4,&space;8,&space;12,&space;16,&space;20,&space;24,&space;28,&space;32,&space;36,&space;40,&space;44,&space;48,&space;52,&space;56,&space;60,&space;64,&space;68,&space;72,&space;..." title="4, 8, 12, 16, 20, 24, 28, 32, 36, 40, 44, 48, 52, 56, 60, 64, 68, 72, ..." />

Multiples of 6 are: 

<img src="https://latex.codecogs.com/gif.latex?6,&space;12,&space;18,&space;24,&space;30,&space;36,&space;42,&space;48,&space;54,&space;60,&space;66,&space;72,&space;..." title="6, 12, 18, 24, 30, 36, 42, 48, 54, 60, 66, 72, ..." />

Common multiples are:

<img src="https://latex.codecogs.com/gif.latex?12,&space;24,&space;36,&space;48,&space;60,&space;72,&space;...." title="12, 24, 36, 48, 60, 72, ...." />

So their least common multiple is **12**.

### Example:
```csharp
int value = lcm(5, 3);
```
This function sets `value` to 15.

Back to [number_functions](https://github.com/lofcz/SimplexRpgEngine/wiki/number-functions)