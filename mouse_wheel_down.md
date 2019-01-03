# mouse_wheel_down
_Returns true if mouse wheel is being rotated downward_

### Syntax:
```csharp
mouse_wheel_down()
```

**Returns:** `bool`

### Description:
Returns `true` if mouse wheel is being rotated downward, when rotating upward it will return `false`.

### Example:
```csharp
if (mouse_wheel_down())
{
    Position.Y += 10;
}
```
This code will move your object down when you rotate your mouse wheel downward.

Back to [Mouse](https://github.com/lofcz/SimplexRpgEngine/wiki/Mouse)