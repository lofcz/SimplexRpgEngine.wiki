# keyboard_check_pressed
_Returns if a keyboard key is being pressed_

### Syntax:
```csharp
keyboard_check_pressed(key)
```

| Argument | Description|
|----------|------------|
| `Keys` key | The keyboard button being checked if pressed |

**Returns:** `bool`

### Description:
This function will check if a specified key is being currently pressed and will run a function if so. This checks specifically the initial press, not the steps after while holding down the key.

### Example:
```csharp
if (keyboard_check_pressed(Keys.R))
{
    room_restart();
}
```
This code will restart the game room when the user presses the R key.

Back to [Keyboard](https://github.com/lofcz/SimplexRpgEngine/wiki/Keyboard)