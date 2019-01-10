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
Snaps the GameObject to the nearest grid cell, it's used for placing objects in room when player is in sandbox mode, there are much more ways how to use that.

### Example:
```csharp
move_snap(Code);
```
The above code will snap `GameObject`.


Back to [Movement](https://github.com/lofcz/SimplexRpgEngine/wiki/Movement)