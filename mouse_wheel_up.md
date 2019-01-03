# mouse_wheel_up
_Returns true if mouse wheel is being rotated upward_

### Syntax:
```csharp
mouse_wheel_up()
```

**Returns:** `bool`

### Description:
Returns `true` if mouse wheel is being rotated upward, when rotating downward it will return `false`.

### Example:
```csharp
if (mouse_wheel_up())
{
    Position.Y -= 10;
}
```
This will move your object up when you rotate your mouse wheel upward.

Back to [Mouse](https://github.com/lofcz/SimplexRpgEngine/wiki/Mouse)