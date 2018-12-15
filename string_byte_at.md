# string_byte_at
_Returns the raw byte value as a real value at a given position in the given string._

### Syntax:
```csharp
string_byte_at(str, index);
```

| Argument | Description |
|----------|-------------|
| `string str` | The string to check. |
| `int pos` | The position to get the byte from. |

**Returns:** `int32`

### Example:
```csharp
int byte1 = string_byte_at("Hello, World!", 5);
```

This will set byte1 to the raw byte value of the sixth letter of "Hello World".

Back to [strings](https://github.com/lofcz/SimplexRpgEngine/wiki/Strings)