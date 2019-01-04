# keyboard_clear
_This will delete state of current used keys_

### Syntax:
```csharp
keyboard_clear(Keys key)
```

| Argument | Description|
|----------|------------|
| `Keys` key | Which key to check if is in current state |

**Returns:** `bool`

### Description:
This function will clear the state of any key currently being used, so when you are using `keyboard_check(key);` and held your selected `key` and then use `keyboard_clear(key);` for that key, `keyboard_check(key);` should return `false`, for returning true again must be `key` released and then used again.

### Example:
```csharp
if (keyboard_check(Keys.D))
{
    Position.X += 5;
}

if (keyboard_check(Keys.A))
{
    keyboard_clear();
}
```
This code will move your object to right when you held down key D but when you press A on keyboard the moving object should stop.

Back to [Keyboard](https://github.com/lofcz/SimplexRpgEngine/wiki/Keyboard)