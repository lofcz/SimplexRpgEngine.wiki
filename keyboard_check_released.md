# keyboard_check_released
_Returns if a keyboard key is being released_

### Syntax:
```csharp
keyboard_check_released(Keys key)
```

| Argument | Description|
|----------|------------|
| `Keys` key | The keyboard button being checked if released |

**Returns:** `bool`

### Description:
This function will check if a specified key is being currently released and will run a function if so. This checks specifically the initial release, not the steps after while not pressing down the key.

### Example:
```csharp
if (keyboard_check_released(Keys.A))
{
    Position.X -= 20;
}
```
The above code checks if the A key is released and if so moves the object 20 pixels to the left.

Back to [Keyboard](https://github.com/lofcz/SimplexRpgEngine/wiki/Keyboard)