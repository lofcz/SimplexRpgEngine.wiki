# string_byte_length
_Returns the number of bytes in a string._

### Syntax:
```csharp
string_byte_length( str );
```

| Argument | Description |
|----------|-------------|
| `string str` | The string to measure the number of bytes of. |

**Returns:** `int`




### Description:
This function returns the number of bytes in a string, but you should note that due to their being held as UTF8, this will not be equal to their string length. 

### Example:
```csharp
int bytelength = string_byte_length("Hello World"); 
```
This would set bytelength to the number of bytes in "Hello World". 

Back to [strings](https://github.com/lofcz/SimplexRpgEngine/wiki/Strings)