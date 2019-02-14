# mp_grid_path
_Returns best path to target_

### Syntax:
```csharp
mp_grid_path(start, goal, allowDiag)
```

| Argument | Description|
|----------|------------|
| `Vector2` start | Start position |
| `Vector2` goal | Goal position |
| `bool` allowDiag | Desc |

**Returns:** `void`

### Description:
This function will store the closest and fastest path from the start to the goal, Simplex engine have powerful pathfinding logic. 

### Example:
```csharp
GamePath p = mp_grid_path(new Vector2(96, 96), new Vector2(512, 512), false);
```
Find and save closes and fastest path to `Gamepath p`.

Back to [Motion Planning](https://github.com/lofcz/SimplexRpgEngine/wiki/Motion-Planning)