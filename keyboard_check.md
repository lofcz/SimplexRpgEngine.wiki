# keyboard_check
_Returns if a specified keyboard key is being held down_

### Syntax:
```csharp
keyboard_check(key)
```

| Argument | Description|
|----------|------------|
| `Keys` key | The key button to being checked if is held down |

**Returns:** `bool`

### Description:
This function will check if a specified key is currently held down and then runs the code if so each step the key is held down. It is useful for controlling characters with keys such as the W, A, S, D pattern or the arrow keys. The input variable to check is written as is shown in the [keys page](https://github.com/lofcz/SimplexRpgEngine/wiki/keys)

### Example:
```csharp
if (keyboard_check(Keys.D))
{
    Position.X += 10;
}
```
This code will move the object to the right when the D key is held down.

### Example 2:
```csharp
if (keyboard_check(Keys.Up))
{
    Position.Y -= 5;
}
```
This code will move the object up when the up arrow key is held down.

Back to [Keyboard](https://github.com/lofcz/SimplexRpgEngine/wiki/Keyboard)