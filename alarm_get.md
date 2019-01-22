# alarm_get
_Returns if the defined alarm is running_

### Syntax:
```csharp
alarm_get(index)
```

| Argument | Description|
|----------|------------|
| `int` index | Alarm index |

**Returns:** `bool`

### Description:
SimplexEngine have 16 implemented alarms that can be used for this function, this function will return if the defined alarm is currently running or not.

### Example:
```csharp
alarm_get(3, 120);
```
Above code will return `false` if alarm 3 is currently not running or `true` if alarm 3 is running.

Back to [Alarms](https://github.com/lofcz/SimplexRpgEngine/wiki/alarms)