# alarm_set_running
_Sets alarm running_

### Syntax:
```csharp
alarm_set_running(index, running)
```

| Argument | Description|
|----------|------------|
| `int` index | Alarm index |
| `bool` running | Turn on/off the alarm. |

**Returns:** `void`

### Description:
SimplexEngine for a better game optimization using this function for checking only turned on alarms. There are implemented 16 alarms that can be used.

### Example:
```csharp
alarm_set_running(5, true);
alarm_set(5, 120);
```
This code will turn on alarm 5, and then run `EvtAlarm5` after 120 frames.

Back to [Alarms](https://github.com/lofcz/SimplexRpgEngine/wiki/alarms)