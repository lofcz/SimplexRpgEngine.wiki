# keyboard_key
_variable with currently used key_

**Returns:** `string`

### Description:
variable with currently used key, when you use `keyboard_check_pressed();` and in that that function `show_message(keyboard_key);` it will popup message with currently used key.

### Example:
```csharp
if (mouse_check_button_pressed(MouseButtons.Left))
{
    show_message(keyboard_key);
}
```
This code will show used key in moment when you held down key and press mouse left button, so first use key.

Back to [Keyboard](https://github.com/lofcz/SimplexRpgEngine/wiki/Keyboard)