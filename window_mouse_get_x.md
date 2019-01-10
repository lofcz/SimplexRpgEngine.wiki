# window_mouse_get_x
_Returns mouse X position_

### Syntax:
```csharp
window_mouse_get_x()
```


**Returns:** `int`

### Description:
Returns mouse X position, can be used for objects that follows mouse.

### Example:
```csharp
int mouse_x = window_mouse_get_x();
show_debug_message(mouse_x.ToString());
```
The above code will return X positoon of mouse of currently using window.

Back to [window-functions](https://github.com/lofcz/SimplexRpgEngine/wiki/window-functions)