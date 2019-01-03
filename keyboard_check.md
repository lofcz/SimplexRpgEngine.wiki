# keyboard_check
_Returns if keyboard key is being held down_

### Syntax:
```csharp
keyboard_check(key)
```

| Argument | Description|
|----------|------------|
| `Keys` key | The key button to being checked if is held down |

**Returns:** `bool`

### Description:
This function will check if you held down your selected key and then run code every frame, it's usefull for making controlable character with keys like W, A, S, D. 

### Example:
```csharp
if (keyboard_check(Keys.D))
{
    Position.X += 10;
}
```
This code will move object to the right when held down key D.

Back to [Keyboard](https://github.com/lofcz/SimplexRpgEngine/wiki/Keyboard)