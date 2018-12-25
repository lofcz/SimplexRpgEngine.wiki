# Ord
_Returns unicode value of a single character in a string._

### Syntax:
```csharp
ord(ch)
```

| Argument | Description|
|----------|------------|
| `char ch` | A character to be converted |

**Returns:** `int`

### Description:
This function takes a single character and return its Unicode value. You can use this function to store integers of key presses. Function is identical to cast of `char` to `int`.

### Example :
```csharp
int value = ord('A'); // returns 65
value = ord('A'); // 66

```

Back to [strings](https://github.com/lofcz/SimplexRpgEngine/wiki/Strings)