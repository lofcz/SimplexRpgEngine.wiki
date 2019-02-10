# motion_add
_Move object in a given direction with set speed_

### Syntax:
```csharp
motion_add(dir, speed)
```

| Argument | Description |
|----------|-------------|
| `double` dir | Direction to move |
| `double` speed | Speed for object |

**Returns:** `void`


### Description:
This function sets a direction and speed for the object in which it is called. Speed is defined as pixels per call or step.

### Example:
```csharp
motion_add(180, 4);
```
The above code will move `GameObject` to the left at a speed of 4 pixels per inch.

Back to [Movement](https://github.com/lofcz/SimplexRpgEngine/wiki/Movement)