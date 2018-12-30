# choose
_Randomly choose given parameter._

### Syntax:
```csharp
choose(item1, item2..)
```

| Argument | Description|
|----------|------------|
|    item1    | The variable to choose |
|    item2    | Another variable to choose |

**Returns:** T

### Description:
This function will randomly choose one of the given arguments, an input value can be string, integer, variable or constant. Its very usefull when you want spawn enemies in random angle or make game Rock–paper–scissors.

_**NOTE:**_  _This function will return the same value every time the game is run afresh due to the fact that SimplexRpgEngine generates the same initial random seed every time to make debugging code a far easier task. To avoid this behaviour use randomize at the start of your game._

### Example:
```csharp
object[] xscale = { -1, 1 };
image_xscale = choose(xscale);
```
This code will choose image_xscale = -1 or image_xscale = 1 so if we will use it in the create event in enemy, it will 
 randomly choose where will enemy looking.

Back to [number_functions](https://github.com/lofcz/SimplexRpgEngine/wiki/number-functions)