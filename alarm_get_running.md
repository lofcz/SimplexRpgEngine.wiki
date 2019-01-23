# alarm_get_running
_Returns whether the indicated alarm is currently running_

### Syntax:
```csharp
alarm_get_running(index)
```

| Argument | Description|
|----------|------------|
| `int` index | Alarm index |

**Returns:** `bool`

### Description:
This function will return `bool` if the chosen alarm is turned on/off.

### Example:
```csharp
alarm_get_running(3);
```
The above code will return `false` if alarm 3 is off or `true` if alarm 3 is on.

Back to [Alarms](https://github.com/lofcz/SimplexRpgEngine/wiki/alarms)