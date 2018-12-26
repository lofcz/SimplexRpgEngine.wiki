# string_letters
_Returns a copy of a given string with everything but its letters removed._

### Syntax:
```csharp
string_letters(str)
```

| Argument | Description|
|----------|------------|
| `string` str | The string to convert to letters |

**Returns:** `string`

### Description
With this function you can remove all characters that are not classed as letters. This is handy for preventing people from entering unwanted characters into a text entry (like entering "#" to force a new line). 

_**Note:** This function only detects the 26 letter english alphabet from A - Z._

### Example:
```csharp
username = string_letters(username); 
```
The above code will set the "username" variable to only hold the letter characters of the original string. 

Back to [strings](https://github.com/lofcz/SimplexRpgEngine/wiki/Strings)