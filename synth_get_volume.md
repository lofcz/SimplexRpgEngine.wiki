# synth_get_volume
_Return current synth volume level_

### Syntax:
```csharp
synth_get_volume()
```


**Returns:** `int`




### Description:
This function will return the current volume level for text synthesize to speech.

### Example:
```csharp
int vol = synth_get_volume(); 
```
This above code will set int vol to the current synthesize volume level, which will be a range between 0-100.

Back to [Synth](https://github.com/lofcz/SimplexRpgEngine/wiki/synth)