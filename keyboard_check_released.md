# keyboard_check_released
_Returns if key is released_

### Syntax:
```csharp
keyboard_check_released(Keys key)
```

| Argument | Description|
|----------|------------|
| `Keys` key | The key to being checked if is released |

**Returns:** `bool`

### Description:
This function is checking if selected key is released.

### Example:
```csharp
if (keyboard_check_released(Keys.A))
{
    Position.X -= 20;
}
```
When you use this code you can very clearly see that when is held down key A and then after some time released that key the object will move 20 pixels to the left side.

Back to [Keyboard](https://github.com/lofcz/SimplexRpgEngine/wiki/Keyboard)