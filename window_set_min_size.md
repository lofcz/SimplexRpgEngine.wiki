# window_set_min_size
_Sets window minimum size_

### Syntax:
```csharp
window_set_min_size(size)
```

| Argument | Description |
|----------|-------------|
| `Size` size | What min size should be set |

**Returns:** `void`

### Description:
This function allows you to set the min size of the game window. It is very useful for not allowing an application window to be any smaller than the current graphics.

### Example:
```csharp
window_set_min_size(new Size(100,200));
```
The above code will sets minimum window size to width 100px and height 200px.

Back to [window-functions](https://github.com/lofcz/SimplexRpgEngine/wiki/window-functions)