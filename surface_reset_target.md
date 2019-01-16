# surface_reset_target
_Sets the drawing target back to the default screen_

### Syntax:
```csharp
surface_reset_target()
```

**Returns:** `N/A`

### Description:
After you draw all the things you need, simply use this function to set all further drawing back to the screen.

### Example:
```csharp
surface_set_target(surf);
//Drawing
surface_reset_target();
```
This code exits drawing to surfaces and sets all drawing back to the default screen.

Back to [number_functions](https://github.com/lofcz/SimplexRpgEngine/wiki/number-functions)