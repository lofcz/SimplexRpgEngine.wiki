# random_get_seed
_Returns current seed_

### Syntax:
```csharp
random_get_seed()
```

**Returns:** `int`

### Description:
The seed produces a specific series of random events. When you want to create something random and want the same generation in the future or to share it with another connection, you can use the seed number.

### Example:
```csharp
int currentSeed = random_get_seed();
```
This code will set variable currentSeed to the current game seed.

Back to [number_functions](https://github.com/lofcz/SimplexRpgEngine/wiki/number-functions)