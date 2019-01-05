# instance_place
_Checks for collision with specified object_

### Syntax:
```csharp
instance_place(vec, go)
```

| Argument | Description |
|----------|-------------|
| `Vector2` vec | Position |
| `Type` go | With what object check collision |

**Returns:** `GameObject`

### Description:
Checks for collision with specified object.

### Example:
```csharp
var inst = instance_place(Position, typeof(oDontTouch));
if (inst != null)
{
    show_debug_message("Touch!");
}
```
This code will show debug messahe "Touch!" because when object collide with `GameObject` oDontTouch variable inst isn't null.

Back to [Instances](https://github.com/lofcz/SimplexRpgEngine/wiki/Instances)