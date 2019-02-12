# io_clear
_Clears all mouse and keyboard states_

### Syntax:
```csharp
io_clear()
```

**Returns:** N/A

### Description
This function will set all keyboard and mouse states to 0. If you are currently using the keyboard or mouse it should return false to these actions and you must release them and press them again for them to work again.

### Example:
```csharp
io_clear();
```
This code remove all keyboard and mouse states. 

Back to [Keyboard](https://github.com/lofcz/SimplexRpgEngine/wiki/Keyboard)