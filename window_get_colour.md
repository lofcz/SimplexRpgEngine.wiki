# window_get_colour
_Returns window color_

### Syntax:
```csharp
window_get_colour)
```


**Returns:** `Color`

### Description:
Returns the current window color from the game window.

### Example:
```csharp
Color win_color = window_get_colour();
show_debug_message(win_color.ToString());
```
The above code will return the color of the current game window and then display it as a pop-up debug message.

Back to [window-functions](https://github.com/lofcz/SimplexRpgEngine/wiki/window-functions)