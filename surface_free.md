# surface_free
_Destroys the surface_

### Syntax:
```csharp
surface_free(surface_id)
```

| Argument | Description|
|----------|------------|
|    `RenderTarget2D` surface_id    | The ID of the surface |

**Returns:** `Color[]`

### Description:
When you are finished with using surface, you can free it from your memory by deleting it.

### Example:
```csharp
surface_free(surf);
```
This function will delete the surface `surf`. Now it's deleted from your memory.

Back to [surfaces](https://github.com/lofcz/SimplexRpgEngine/wiki/Surfaces)