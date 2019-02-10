# color_to_hex
_Returns color in hex format_

### Syntax:
```csharp
color_to_hex(col)
```

| Argument | Description|
|----------|------------|
|    `Color` col   | The given color |

**Returns:** `string`

### Description:

This function returns `col` in hex format. For example _Color.Blue_ with 255 alpha is **"#0000ffff"** in hex format.

### Example:
```csharp
string col = color_to_hex(Color.Red);
```
This function will set `col` to **"#ff0000ff"**.

Back to [number_functions](https://github.com/lofcz/SimplexRpgEngine/wiki/number-functions)