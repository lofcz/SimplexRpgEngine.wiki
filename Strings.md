<p align="center">
  <img src="http://stagl.cz/imageHosting/simplex/untitled.png"/>
</p>

Text in SGML is stored as a sequence of characters, commonly referred to as a string. Characters within this sequence are of type char and can be accessed using array literals. Strings are always defined within double quotation marks, while single character is defined within apostrophes.  

```csharp
string myString = "Hello World!";
char sequenceElement = myString[1]; //e
char anotherChar = 'A';
```

Strings are immutable, meaning that unless a value is assigned to a string its value will never change. 

```csharp
string myString = "Simplex engine";
string_replace(myString, " engine", ""); // takes myString, looks for " engine" and removes is
show_message_debug(myString); // Still returns "Simplex engine"

myString = string_replace(myString, "engine", ""); // myString is now just "Simplex"
```

Strings may contain special (escape) sequences to force behavior on demand. Escape sequences are defined as `\x` where x is represented by one or more characters. 

- `\n` - Insert line feed (newer line break)
- `\t` - Insert tab
- `\r` - Insert carriage return (line break on older systems)
- `\'` - Insert single quote 
- `\"` - Insert double quote 
- `\\` - Insert backslash

If you'd prefer to omit this functionality, prepend your string with `@`.

```csharp
string myString = @"\folder\subfolder\file.txt";
```

<i>Any font unsupported characters within a string will be replaced with a **▯** symbol. Easiest way to troubleshoot this is to increase glyph range of your font to include characters you are in need of.</i>

# String Functions
- [ansi_char](https://github.com/lofcz/SimplexRpgEngine/wiki/ansi_char)
- [chr](https://github.com/lofcz/SimplexRpgEngine/wiki/chr)
- [ord](https://github.com/lofcz/SimplexRpgEngine/wiki/ord)
- [real](https://github.com/lofcz/SimplexRpgEngine/wiki/real)
- [is_stringl](https://github.com/lofcz/SimplexRpgEngine/wiki/is_string)
- [sstring](https://github.com/lofcz/SimplexRpgEngine/wiki/sstring)
- [string_byte_at](https://github.com/lofcz/SimplexRpgEngine/wiki/string_byte_at)
- [string_byte_length](https://github.com/lofcz/SimplexRpgEngine/wiki/string_byte_length)
- [string_set_byte_at](https://github.com/lofcz/SimplexRpgEngine/wiki/string_set_byte_at)
- [string_char_at](https://github.com/lofcz/SimplexRpgEngine/wiki/string_char_at)
- [string_ord_at](https://github.com/lofcz/SimplexRpgEngine/wiki/string_ord_at)
- [string_copy](https://github.com/lofcz/SimplexRpgEngine/wiki/string_copy)
- [string_count](https://github.com/lofcz/SimplexRpgEngine/wiki/string_count)
- [string_delete](https://github.com/lofcz/SimplexRpgEngine/wiki/string_delete)
- [string_digits](https://github.com/lofcz/SimplexRpgEngine/wiki/string_digits)
- [string_format](https://github.com/lofcz/SimplexRpgEngine/wiki/string_format)
- [string_insert](https://github.com/lofcz/SimplexRpgEngine/wiki/string_insert)
- [string_length](https://github.com/lofcz/SimplexRpgEngine/wiki/string_length)
- [string_letters](https://github.com/lofcz/SimplexRpgEngine/wiki/string_letters)
- [string_lettersdigits](https://github.com/lofcz/SimplexRpgEngine/wiki/string_lettersdigits)
- [string_lower](https://github.com/lofcz/SimplexRpgEngine/wiki/string_lower)
- [string_pos](https://github.com/lofcz/SimplexRpgEngine/wiki/string_pos)
- [string_repeat](https://github.com/lofcz/SimplexRpgEngine/wiki/string_repeat)
- [string_replace](https://github.com/lofcz/SimplexRpgEngine/wiki/string_replace)
- [string_replace_all](https://github.com/lofcz/SimplexRpgEngine/wiki/string_replace_all)
- [string_upper](https://github.com/lofcz/SimplexRpgEngine/wiki/string_upper)
- [string_height](https://github.com/lofcz/SimplexRpgEngine/wiki/string_height)
- [string_height_ext](https://github.com/lofcz/SimplexRpgEngine/wiki/string_height_ext)
- [string_width](https://github.com/lofcz/SimplexRpgEngine/wiki/string_width)
- [string_width_ext](https://github.com/lofcz/SimplexRpgEngine/wiki/string_width_ext)

Other functions can check what keyboard input has been pressed. These functions are as follows:
- [clipboard_has_text](https://github.com/lofcz/SimplexRpgEngine/wiki/clipboard_has_text)
- [clipboard_get_text](https://github.com/lofcz/SimplexRpgEngine/wiki/clipboard_get_text)
- [clipboard_set_text](https://github.com/lofcz/SimplexRpgEngine/wiki/clipboard_set_text)

Back to [Manual](https://github.com/lofcz/SimplexRpgEngine/wiki/Manual)