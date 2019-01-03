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
This function is checking if you release your keyboard key then it will run the code.

### Example:
```csharp
if (keyboard_check_released(Keys.A))
{
    Position.X -= 20;
}
```
When you use this code you can very clearly see that when you held down key A and then after some time release that key the object will move 20 pixels to the left side.

Back to [Keyboard](https://github.com/lofcz/SimplexRpgEngine/wiki/Keyboard)