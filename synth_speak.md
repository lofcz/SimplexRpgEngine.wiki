# synth_speak
_Synthetize text to speech_

### Syntax:
```csharp
synth_speak(text)
```

| Argument | Description |
|----------|-------------|
| `string` text | The string to synthetize |

**Returns:** `void`




### Description:
This function synthetize text to speech, it's like `synth_speak_async();` but this will pause game while speaking.

### Example:
```csharp
synth_speak("Hello, im really speaking."); 
```
This above code will say „Hello, im really speaking“

Back to [Synth](https://github.com/lofcz/SimplexRpgEngine/wiki/synth)