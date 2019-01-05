# instance_destroy
_Destroys selected object_

### Syntax:
```csharp
instance_destroy(go)
```

| Argument | Description |
|----------|-------------|
| `GameObject` go | GameObject to be destroyed |

**Returns:** N/A

### Description:
This function will delete your selected object. 

### Example:
```csharp
if (mouse_check_button_pressed(MouseButtons.mb_right))
{
    instance_destroy(this);
}
```
This code will delete `GameObject` with this code.

Back to [Instances](https://github.com/lofcz/SimplexRpgEngine/wiki/Instances)