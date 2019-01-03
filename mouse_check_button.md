# mouse_check_button
_Returns if mouse is being pressed and held down_

### Syntax:
```csharp
mouse_check_button(button)
```

| Argument | Description|
|----------|------------|
| `MouseButtons` button | The mouse button to being checked if is held down |

**Returns:** `bool`

### Description:
This function will check if mouse button is being held down, it will return `true` or `false`. It's usefull when you are making shooting game and much more.

### Example:
```csharp
if (mouse_check_button(MouseButtons.mb_left))
{
    score++;
}
```
This code will allow you to add score when you held down left mouse button, when you press that button code will run every frame.

Back to [Mouse](https://github.com/lofcz/SimplexRpgEngine/wiki/Mouse)