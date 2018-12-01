# Ord
_Returns unicode value of a single character in a string._

### Syntax:
```csharp
ord(str);
```

| Argument | Description|
|----------|------------|
| `char str` | Character string to find the Unicode code. |

**Returns:** `real`

### Description:
This function takes a string (single character only) and returns the Unicode value. You can use this function to store integers of key presses. Because of this, it is often used in the case of keyboard_check() functions to gather keyboard input.

### Example :
```csharp
//step event
if keyboard_check_pressed(ord("R"))
{
 game_restart();
}
```
This will restart the game when the user presses the R key.

Back to [strings](https://github.com/lofcz/SimplexRpgEngine/wiki/Strings)