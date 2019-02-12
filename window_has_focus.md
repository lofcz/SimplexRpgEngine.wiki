# window_has_focus
_Returns if the window is focused_

### Syntax:
```csharp
window_has_focus()
```

**Returns:** `bool`

### Description:
Returns if the window is focused (in view), can be used for pausing the game when minimizing the window.

### Example:
``` csharp
bool focus = window_has_focus();
show_debug_message(focus.ToString());
```

The above code will check if the window is focused or not. The result is saved to `bool` focus and then displayed as a debug pop-up message. 

Back to [window-functions](https://github.com/lofcz/SimplexRpgEngine/wiki/window-functions)