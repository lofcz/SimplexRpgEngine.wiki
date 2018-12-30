# irandom_range
_Returns random whole number from n1 to n2_

### Syntax:
```csharp
irandom_range(n1, n2)
```

| Argument | Description|
|----------|------------|
| `int` n1 | The lower range from which the random number will be selected |
| `int` n2 | The upper range from which the random number will be selected |

**Returns:** `int`

### Description:
This function will return number from your selected lower range number to your selected upper range, it's similar like random_range but this will return whole number.

_**NOTE:**_  _This function will return the same value every time the game is run afresh due to the fact that SimplexRpgEngine generates the same initial random seed every time to make debugging code a far easier task. To avoid this behaviour use randomize at the start of your game._

### Example:
```csharp
int myNumber = irandom_range(64,512);
```
This code will set for `int` myNumber random selected whole number from 64 to 512.

Back to [number_functions](https://github.com/lofcz/SimplexRpgEngine/wiki/number-functions)