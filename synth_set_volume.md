# synth_set_volume
_Sets volume level for text synthetizing _

### Syntax:
```csharp
synth_set_volume(vol)
```

| Argument | Description |
|----------|-------------|
| `int` vol | The volume power percentage|

**Returns:** `void`




### Description:
This function will set the volume power, it can be set anywhere within a 0-100 range, allowing for a large variety of levels.

### Example:
```csharp
synth_set_volume(50); 
```
The above code will set the speaking volume level to 50%.

Back to [Synth](https://github.com/lofcz/SimplexRpgEngine/wiki/synth)