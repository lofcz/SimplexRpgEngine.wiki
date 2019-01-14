# irandom
_Returns random whole number from 0 to n_

### Syntax:
```csharp
irandom(n)
```

| Argument | Description|
|----------|------------|
|    `int` n | The upper range from which the random number will be selected. |

**Returns:** `int`

### Description:
This function will return a random integer from 0 to your chosen upper range, it is similar to `random(n);` but this will return a whole number rather than a decimal.

_**NOTE:**_  _This function will return the same value every time the game is run due to the fact that SimplexRpgEngine generates the same initial random seed every time to make debugging code a far easier task. To avoid this behavior, use [`randomize()`](https://github.com/lofcz/SimplexRpgEngine/wiki/randomize) at the start of your game._

### Example:
```csharp
int luck = irandom(3);
int score = 0;
if(luck == 2)
{
    score++;
}
```
This code will select a random whole number from  0 to 3 for `int` luck, if luck equals 2 we add 1 to the score variable.

Back to [number_functions](https://github.com/lofcz/SimplexRpgEngine/wiki/number-functions)