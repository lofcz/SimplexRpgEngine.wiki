# window_get_fullscreen
_Returns if window is fullscreen or not_

### Syntax:
```csharp
window_get_fullscreen()
```

**Returns:** `bool`

### Description:
Returns true or false based on if window is fullscreen or windowed

### Example:
```csharp
bool full_screen = window_get_fullscreen();
show_debug_message(full_screen.ToString());
```
Above code will return if window is fullscren or no, if yes it will return `True`.

Back to [window-functions](https://github.com/lofcz/SimplexRpgEngine/wiki/window-functions)