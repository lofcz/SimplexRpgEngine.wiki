# keyboard_check_direct
_Returns if key is held down, even when is windows not focused_

### Syntax:
```csharp
keyboard_check_direct(Keys key)
```

| Argument | Description|
|----------|------------|
| `Keys` key | Returns if key is held down |

**Returns:** `bool`

### Description:
Returns if key is held down, even when is window not focused so window can be minimized and game is still checking for keys input.

### Example:
```csharp
if (keyboard_check_direct(Keys.D))
{
    show_message("click");
}
```
This code will popup message „click“ even when is window minimalized.

Back to [Keyboard](https://github.com/lofcz/SimplexRpgEngine/wiki/Keyboard)