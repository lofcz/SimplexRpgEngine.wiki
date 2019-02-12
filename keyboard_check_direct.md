# keyboard_check_direct
_Returns if kea y is held down, even when the window is not focused_

### Syntax:
```csharp
keyboard_check_direct(Keys key)
```

| Argument | Description|
|----------|------------|
| `Keys` key | Returns if key is held down |

**Returns:** `bool`

### Description:
Returns if a key is held down, even when is a window not focused so the window can be minimized and the game will still check for keyboard input.

### Example:
```csharp
if (keyboard_check_direct(Keys.D))
{
    show_message("click");
}
```
This code will popup message "click" even when the window is minimized.

Back to [Keyboard](https://github.com/lofcz/SimplexRpgEngine/wiki/Keyboard)