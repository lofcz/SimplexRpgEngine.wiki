# window_get_colour
_Returns window color_

### Syntax:
```csharp
window_get_caption()
```


**Returns:** `Color`

### Description:
Returns window color from window where is object currently using this code.

### Example:
```csharp
Color win_color = window_get_colour();
show_debug_message(win_color.ToString());
```
The above code will return color of currently using window.

Back to [window-functions](https://github.com/lofcz/SimplexRpgEngine/wiki/window-functions)