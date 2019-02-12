# synth_speak_async
_Synthesize text to speech_

### Syntax:
```csharp
synth_speak_async(text)
```

| Argument | Description |
|----------|-------------|
| `string` text | The string to synthesize |

**Returns:** `void`




### Description:
This function synthesizes text to speech. it is like `synth_speak();` but, this doesn't stop the game when producing the sound. It is very useful for anytime a game requires sound to be produced by reading text.

### Example:
```csharp
synth_speak_async("Hello, I am currently really speaking out loud."); 
```
This above code will produce the audio of the words "Hello, I am currently really speaking out loud."

Back to [Synth](https://github.com/lofcz/SimplexRpgEngine/wiki/synth)