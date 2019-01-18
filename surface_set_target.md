# surface_set_target
_Sets the drawing target to a specific surface_

### Syntax:
```csharp
surface_set_target(surface_id)
```

| Argument | Description|
|----------|------------|
|    `RenderTarget2D` surface_id    | The ID of the surface |

**Returns:** `void`

### Description:
This function set all further drawing to the target surface. When u want to quit drawing to the current surface, use function `surface_reset_target`.

### Example:
```csharp
surface_set_target(surf);
```
This code will set all further drawing to the surface called `surf`.

Back to [surfaces](https://github.com/lofcz/SimplexRpgEngine/wiki/Surfaces)