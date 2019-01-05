# instance_exists
_Checking if object exists_

### Syntax:
```csharp
instance_exists(guid)
```

| Argument | Description |
|----------|-------------|
| `Guid` guid | GameObject to be destroyed |

**Returns:** `bool`

### Description:
This function will check if your selected object exists if not it will return false.

### Example:
```csharp
if (instance_exists(typeof(oSampleObject)))
{
    instance_destroy(this);
}
```
This code will delete `GameObject` with this code when oSampleObject exists in current room.

Back to [Instances](https://github.com/lofcz/SimplexRpgEngine/wiki/Instances)