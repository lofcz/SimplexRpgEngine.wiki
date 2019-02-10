# color_from_hex
_Returns color from the given hex value_

### Syntax:
```csharp
color_from_hex(value)
```

| Argument | Description|
|----------|------------|
|    `string` value   | Hue of the given color |

**Returns:** `Color`

### Description:

This function returns the color in the standard Color format from `value` in the hex format.

### Example:
```csharp
Color col = color_from_hex("#FF0000");
```
This function will set `col` to _255 0 0 255_, which is a red.

Back to [number_functions](https://github.com/lofcz/SimplexRpgEngine/wiki/number-functions)