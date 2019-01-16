# surface_get_height
_Finds the pixel height of a surface_

### Syntax:
```csharp
surface_get_height(surface_id)
```

| Argument | Description|
|----------|------------|
|    `RenderTarget2D` surface_id    | The ID of the surface |

**Returns:** `int`

### Description:
This function simply returns the height, in pixels, of the surface.

### Example:
```csharp
int value = surface_get_height(surf);
```
This code sets `value` as the height of the surface called `surf`.

Back to [number_functions](https://github.com/lofcz/SimplexRpgEngine/wiki/number-functions)