# synth_speak
_Synthesize text to speech_

### Syntax:
```csharp
synth_speak(text)
```

| Argument | Description |
|----------|-------------|
| `string` text | The string to synthesize |

**Returns:** `void`




### Description:
This function synthesizes text to speech, it is like `synth_speak_async();` but this function will pause the game while speaking.

### Example:
```csharp
synth_speak("Hello, I'm really speaking."); 
```
The above code will read aloud the text "Hello, I'm really speaking."

Back to [Synth](https://github.com/lofcz/SimplexRpgEngine/wiki/synth)