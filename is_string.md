# is_string
_Returns whether the given input is a string._

### Syntax:
```csharp
is_string(n);
```

| Argument | Description|
|----------|------------|
| n | The variable to check. |

**Returns:** Boolean

### Description
This function returns if the input variable is a string or not. If so, it returns true, if not, returns false. 

### Example:
```csharp
var1 = “Hello, World!” 
if is_string(var1)
{
message = “var1 is a string!”
}
```
The above code checks to see if var1 is a string, and if it is, sets the variable message to “var1 is a string!”. This can be used to make sure a variable is a string before printing it, and if not, converting it into a string.

### Example 2:
```csharp
if is_string(str)
{
draw_text(0,0,str);
}
else 
{
str = sstring(str);
draw_text(0,0,str);
}
```
The above code checks if str is a string, and if so, draws the text on the screen. If not, it will convert str to a string and then draw it.

Back to [strings](https://github.com/lofcz/SimplexRpgEngine/wiki/Strings)