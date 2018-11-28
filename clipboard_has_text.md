# clipboard_has_text
_Returns whether there is any text in the clipboard._

### Syntax:
```csharp
clipboard_has_text();
```
**Returns:** Boolean 

### Description
This function will return true if the clipboard contains text or false if it does not. 

_**NOTE:** This function is only valid for the Windows target._ 

### Example:
```csharp
if clipboard_has_text()
   {
   str = clipboard_get_text();
   clipboard_set_text("");
   }
```
The above code checks the clipboard for text and if it contains any, it is read as a string into the variable "str". Finally, the clipboard is cleared by setting it to an empty string. 

Back to [strings](https://github.com/lofcz/SimplexRpgEngine/wiki/Strings)