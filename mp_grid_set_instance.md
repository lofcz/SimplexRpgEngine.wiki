# mp_grid_set_instance
_Sets instance that will be moved on grid_

### Syntax:
```csharp
mp_grid_set_instance(go, empty)
```

| Argument | Description|
|----------|------------|
| `GameObject` go | Object that will be checked in grid |
| `bool` empty | Option that sets an object is empty or not |

**Returns:** `void`

### Description:
This function will set and prepare instance to a grid.

### Example:
```csharp
mp_grid_set_instance(this);
```
Above code will set object to grid where is this code used.

Back to [Motion Planning](https://github.com/lofcz/SimplexRpgEngine/wiki/Motion-Planning)