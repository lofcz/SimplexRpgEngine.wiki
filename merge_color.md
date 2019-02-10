# merge_color
_Returns merged color from the two given colors_

### Syntax:
```csharp
merge_color(col1, col2, amount)
```

| Argument | Description|
|----------|------------|
|    `Color` col1   | The first color|
|    `Color` col2   | The other color|
|    `double` amount | Color merge ratio (from 0 to 1) |

**Returns:** `Color`

### Description:

This function merges two given colors into one. Set `amount` to _0.5_ for the 1:1 ratio. If you set `amount` to _0_, this function returns `col1` and if you set `amount` to _1_, this function returns `col2`.

### Example:
```csharp
Color col = merge_color(Color.Red, Color.Blue, 0.5);
```
This function will set `col` to _127 0 127 255_, which is a violet.

Back to [number_functions](https://github.com/lofcz/SimplexRpgEngine/wiki/number-functions)