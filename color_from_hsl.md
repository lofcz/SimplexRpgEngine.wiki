# color_from_hsl
_Returns color from the given HSL values_

### Syntax:
```csharp
color_from_hsl(h, s, l)
```

| Argument | Description|
|----------|------------|
|    `float` h   | Hue of the given color |
|    `float` s   | Saturation of the given color |
|    `float` l   | lightness of the given color |

**Returns:** `Color`

### Description:

HSL color values are specified with hue, saturation, and lightness. This function returns the color in the standard Color format from the given HSL values.

### Example:
```csharp
Color col = color_from_hsl(0, 100, 50);
```
This function will set `col` to _255 0 0 255_, which is a red.

Back to [number_functions](https://github.com/lofcz/SimplexRpgEngine/wiki/number-functions)