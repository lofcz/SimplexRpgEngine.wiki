# real
_Transforms a string into a real number._

### Syntax:
```csharp
real(str);
```

| Argument | Description|
|----------|------------|
| `string str` | Character string to be converted. |

**Returns:** `double`

### Description:
This function is used to change a string into a real number. Mathematical signs may be used within the input string, but letters and non-mathematical symbols may not. If you want to remove any non-accepted characters in a string before using this function, put the string through the string_digits() function to remove all non-numeric characters.

### Example:
```csharp
double val = real("5 + 5");
```

Sets the variable val to 10.

### Example 2:
```csharp
string str = "One 2"
str = string_digits(str); // Removes all non-digit characters, str in now "2"
double stringValue = real(str); // 2
```
The above code will remove the text “One” and then convert the remaining text "2" into a real number; 2.

Back to [strings](https://github.com/lofcz/SimplexRpgEngine/wiki/Strings)