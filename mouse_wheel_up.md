# mouse_wheel_up
_Returns true if the mouse wheel is being rotated upward_

### Syntax:
```csharp
mouse_wheel_up()
```

**Returns:** `bool`

### Description:
Returns `true` if the mouse wheel is being rotated upward. When rotating downward or not being rotated at all it will return `false`.

### Example:
```csharp
if (mouse_wheel_up())
{
    Position.Y -= 10;
}
```
This will move your object up when you rotate your mouse wheel upward.

Back to [Mouse](https://github.com/lofcz/SimplexRpgEngine/wiki/Mouse)