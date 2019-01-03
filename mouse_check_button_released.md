# mouse_check_button_released
_Returns if mouse is released_

### Syntax:
```csharp
mouse_check_button_released(button)
```

| Argument | Description|
|----------|------------|
| `MouseButtons` button | The mouse button to being checked if is released |

**Returns:** `bool`

### Description:
This function is like `mouse_check_button()` but this will run code only once when you release mouse button.

### Example:
```csharp
if (mouse_check_button_released(MouseButtons.mb_left))
{
    room_restart();
}
```
This code will restart your room when you release mouse.

Back to [Mouse](https://github.com/lofcz/SimplexRpgEngine/wiki/Mouse)