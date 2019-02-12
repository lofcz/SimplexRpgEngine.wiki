# mouse_button
_Read only variable used to check if a mouse button is currently pressed down_

### Syntax:
```csharp
mouse_button;
```

**Returns:** `constant (Left, Right, Middle, mb_none, mb_x1, mb_x2)`

### Description:
This read-only variable can be used to check if during a step a button is being pressed down by checking the variable by a constant.

### Example:
```csharp
if (mouse_button == Left))
{
    var shoot = 1;
}
```
This code will set var shoot to 1 if the left mouse button is currently held down.

Back to [Mouse](https://github.com/lofcz/SimplexRpgEngine/wiki/Mouse)