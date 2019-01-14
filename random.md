# random
_Returns a random number from 0 to n_

### Syntax:
```csharp
random(n)
```

| Argument | Description|
|----------|------------|
| `double` n | The upper range from which the random number will be selected |

**Returns:** `double`

### Description:
This function will return a number between a range of 0 and your chosen upper range. 

_**NOTE:**_  _This function will return the same value every time the game is run due to the fact that SimplexRpgEngine generates the same initial random seed every time to make debugging code a far easier task. To avoid this behavior, use [`randomize()`](https://github.com/lofcz/SimplexRpgEngine/wiki/randomize) at the start of your game._

### Example:
```csharp
double direction = random(360);
```
This code will return random direction from angle 0° to angle 360°.

Back to [number_functions](https://github.com/lofcz/SimplexRpgEngine/wiki/number-functions)