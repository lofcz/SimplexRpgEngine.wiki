# window_mouse_get_y
_Returns mouse Y position_

### Syntax:
```csharp
window_mouse_get_y()
```


**Returns:** `int`

### Description:
Returns mouse Y position, can be used for objects that follows mouse.

### Example:
```csharp
int mouse_y = window_mouse_get_y();
show_debug_message(mouse_y.ToString());
```
The above code will return y positoon of mouse of currently using window.

Back to [window-functions](https://github.com/lofcz/SimplexRpgEngine/wiki/window-functions)