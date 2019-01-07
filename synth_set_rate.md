# synth_set_rate
_Sets speed of text synthetize to speach_

### Syntax:
```csharp
synth_set_rate(rate)
```

| Argument | Description |
|----------|-------------|
| `int` rate | The speed of speach |


**Returns:** `void`




### Description:
This function will set speed of text to speach, input value can be only -10 to 10.

### Example:
```csharp
synth_set_rate(-10);
synth_speak("This is slowmotion");
```
This above code will set speed of text to speach to very slow.

Back to [Synth](https://github.com/lofcz/SimplexRpgEngine/wiki/synth)