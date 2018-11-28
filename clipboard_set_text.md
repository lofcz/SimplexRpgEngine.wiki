# clipboard_set_text
_Returns the current text from the clipboard._

### Syntax:
```csharp
clipboard_set_text(str);
```

| Argument | Description|
|----------|------------|
| str | The text (as a string) to set the clipboard to hold. |

**Returns:** N/A 

### Description
This function will set the clipboard to hold the defined string. You can set it to an empty string "" to effectively clear the clipboard of text. 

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