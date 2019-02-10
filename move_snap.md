# move_snap
_Snaps the GameObject to the nearest grid cell_

### Syntax:
```csharp
move_snap(cellSize)
```

| Argument | Description |
|----------|-------------|
| `Vector2` cellSize | Grid size |

**Returns:** `void`


### Description:
Snaps the GameObject to the nearest specified grid cell. It is commonly used to keep objects within set positions to avoid improper collisions or for placing items to ensure they do not get stuck in another object.

### Example:
```csharp
move_snap(new Vector2(32,32));
```
The above code will snap `GameObject` to the nearest 32x32 grid cell.


Back to [Movement](https://github.com/lofcz/SimplexRpgEngine/wiki/Movement)