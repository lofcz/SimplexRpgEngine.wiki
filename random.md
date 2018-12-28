# random
_Returns random number from 0 to n_

### Syntax:
```csharp
random(n)
```

| Argument | Description|
|----------|------------|
|    `double` n | The upper range from which the random number will be selected. |

**Returns:** `double`

### Description:
This function will return number from 0 to your choosen upper range, it can return number like 289,920834549666

_**NOTE:**_  _This function will return the same value every time the game is run afresh due to the fact that SimplexRpgEngine generates the same initial random seed every time to make debugging code a far easier task. To avoid this behaviour use randomize at the start of your game._

### Example:
```csharp
direction = random(360);
```
This code will return random direction from angle 0° to angle 360°.

Back to [number_functions](https://github.com/lofcz/SimplexRpgEngine/wiki/number-functions)