# synth_speak_async
_Synthetize text to speech_

### Syntax:
```csharp
synth_speak_async(text)
```

| Argument | Description |
|----------|-------------|
| `string` text | The string to synthetize |

**Returns:** `void`




### Description:
This function synthetize text to speech, it's like `synth_speak();` but this don't stop the game when speak.

### Example:
```csharp
synth_speak_async("Hello, im really speaking."); 
```
This above code will say „Hello, im really speaking“

Back to [Synth](https://github.com/lofcz/SimplexRpgEngine/wiki/synth)