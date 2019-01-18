# surface_free
_Saves a surface in a png format_

### Syntax:
```csharp
surface_save(surface_id, fname, format)
```

| Argument | Description|
|----------|------------|
|    `RenderTarget2D` surface_id    | The ID of the surface |
|    `string` fname    | Name for the surface |

**Returns:** `void`

### Description:
This function saves a surface like a picture in a png format.

### Example:
```csharp
RenderTarget2D surf = surface_create(2048, 2048);
surface_save(surf, "surface0");
```
This function will create new surface `surf` and then save it like a file called `surface0.png`.

Back to [surfaces](https://github.com/lofcz/SimplexRpgEngine/wiki/Surfaces)