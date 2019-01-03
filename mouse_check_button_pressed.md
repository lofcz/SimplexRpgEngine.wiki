# mouse_check_button_pressed
_Returns if mouse is being pressed_

### Syntax:
```csharp
mouse_check_button_pressed(button)
```

| Argument | Description|
|----------|------------|
| `MouseButtons` button | The mouse button to being checked if is pressed |

**Returns:** `bool`

### Description:
This function is like `mouse_check_button()` but this will run code only once when you press mouse button.

### Example:
```csharp
if (mouse_check_button_pressed(MouseButtons.mb_left))
{
    instance_create(Position, typeof(oBullet), "Object layer 1");
}
```
This code will run when you press your left mouse button then it will create your bullet object.

Back to [Mouse](https://github.com/lofcz/SimplexRpgEngine/wiki/Mouse)