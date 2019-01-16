# surface_create
_Creates a surface_

### Syntax:
```csharp
surface_create(w, h)
```

| Argument | Description|
|----------|------------|
|    `int` x    | The width of the surface |
|    `int` n    | The height of the surface |

**Returns:** `RenderTarget2D`

### Description:
This function creates a surface and will return the index of the surface which should be stored in a variable for future function calls.

### Example:
```csharp
RenderTarget2D surf = surface_create(1024, 1024);
```
This code will create a new surface that is 1024 pixels wide and 1024 pixels high and assign the index variable `surf`.

Back to [number_functions](https://github.com/lofcz/SimplexRpgEngine/wiki/number-functions)