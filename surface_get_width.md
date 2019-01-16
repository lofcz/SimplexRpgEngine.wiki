# surface_get_width
_Finds the pixel width of a surface_

### Syntax:
```csharp
surface_get_width(surface_id)
```

| Argument | Description|
|----------|------------|
|    `RenderTarget2D` surface_id    | The ID of the surface |

**Returns:** `int`

### Description:
This function simply returns the width, in pixels, of the surface.

### Example:
```csharp
int value = surface_get_width(surf);
```
This code sets `value` as the width of the surface called `surf`.

Back to [surfaces](https://github.com/lofcz/SimplexRpgEngine/wiki/Surfaces)