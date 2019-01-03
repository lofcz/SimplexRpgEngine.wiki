# keyboard_check_pressed
_Returns if keyboard is being pressed_

### Syntax:
```csharp
keyboard_check_pressed(key)
```

| Argument | Description|
|----------|------------|
| `Keys` key | The key button to being checked if is pressed |

**Returns:** `bool`

### Description:
This function will check if you pressed your selected key and then it will run code once time, for example you can use that for restarting game with key R and there are much more options for make game feel more comfortable.

### Example:
```csharp
if (keyboard_check_pressed(Keys.R))
{
    room_restart();
}
```
This code will restart room when press key R.

Back to [Keyboard](https://github.com/lofcz/SimplexRpgEngine/wiki/Keyboard)