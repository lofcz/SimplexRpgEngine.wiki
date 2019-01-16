# surface_get_pixels
_Returns all colors from the surface_

### Syntax:
```csharp
surface_get_pixels(surface_id)
```

| Argument | Description|
|----------|------------|
|    `RenderTarget2D` surface_id    | The ID of the surface |

**Returns:** `Color[]`

### Description:
This function returns the colors of all pixels from a surface and stores them in an array.

### Example:
```csharp
Color[] col = surface_get_pixels(surf);
```
This will return the colors of pixels from the surface called `surf` and store them in the array `col`.

Back to [surfaces](https://github.com/lofcz/SimplexRpgEngine/wiki/Surfaces)