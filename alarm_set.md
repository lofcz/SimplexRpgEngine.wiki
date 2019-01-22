# alarm_set
_Sets alarm event_

### Syntax:
```csharp
alarm_set(index, steps)
```

| Argument | Description|
|----------|------------|
| `int` index | Alarm index |
| `int` steps | After how many steps event will run |

**Returns:** `void`

### Description:
SimplexEngine have 16 implemented alarms that can be used for this function, 60 steps are one second. Note that alarm that will be defined must be turned on with `alarm_set_running();`

### Example:
```csharp
alarm_set(5, 120);
```
Above code will run `EvtAlarm5` after 120 frames.

Back to [Alarms](https://github.com/lofcz/SimplexRpgEngine/wiki/alarms)