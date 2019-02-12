# keyboard_string
_string variable with the string of keyboard chars in the order in which they were pressed_

**Returns:** `string`

### Description:
This is a variable holding the list of inputted chars in the order which they were pressed. It is very useful for writing text in a game such as in a chat bar or a search. To clear the keyboard string for starting over, simply set keyboard_string = "";

### Example:
```csharp
if (keyboard_check_pressed(Keys.R))
{
    show_debug_message(keyboard_string.ToString());
}
```
This code will write the keyboard string to a debug message when the user presses the Enter key.

Back to [Keyboard](https://github.com/lofcz/SimplexRpgEngine/wiki/Keyboard)