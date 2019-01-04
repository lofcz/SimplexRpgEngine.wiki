# keyboard_get_numlock
_Returns `true` if numlock is on_

### Syntax:
```csharp
keyboard_get_numlock()
```

**Returns:** `bool`

### Description:
Returns true if numlock is turned ON, if numlock is off it will return false.

### Example:
```csharp
if (keyboard_get_numlock())
{
    Position.X += 5;
}
```
This code will move game object when numlock is turned ON.

Back to [Keyboard](https://github.com/lofcz/SimplexRpgEngine/wiki/Keyboard)