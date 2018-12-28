# random_range
_Returns random number from n1 to n2_

### Syntax:
```csharp
random_range(n1, n2)
```

| Argument | Description|
|----------|------------|
| `double` n1 | The lower range from which the random number will be selected |
| `double` n2 | The upper range from which the random number will be selected |

**Returns:** `double`

### Description:
This function will return number from your selected lower range number to your selected upper range, it can return number like 53,9447628538798

_**NOTE:**_  _This function will return the same value every time the game is run afresh due to the fact that SimplexRpgEngine generates the same initial random seed every time to make debugging code a far easier task. To avoid this behaviour use randomize at the start of your game._

### Example:
```csharp
double randomNumber = random_range(2,4);
```
This code will set to `double` randomNumber value from 2 to 4.

Back to [number_functions](https://github.com/lofcz/SimplexRpgEngine/wiki/number-functions)