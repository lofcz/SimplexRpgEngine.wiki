# sstring
_Turns a real number into a string._

### Syntax:
```csharp
sstring(n)
```

| Argument | Description|
|----------|------------|
|     n    | The variable to transform into a string |

**Returns**
- String

### Description:
This function changes any real number to a string. If the real number is a float rather than an integer, then it will be saved with two decimal places.

### Example:
```csharp
draw_text(16,16, "Enemies left: " + sstring(instance_number(obj_enemy)));
```
This code will draw in the top left corner how many enemies are left after an entrance phase of "Enemies left: ". This is very useful for displaying data on the screen such as FPS, instances in a room, coordinates, etc.

Back to [strings](https://github.com/lofcz/SimplexRpgEngine/wiki/Strings)