# shader_reset
_Reset the draw target_

### Syntax:
```csharp
shader_reset()
```

**Returns:** `void`

### Description:
When you are done drawing in the shader, use this function to reset the draw target from a shader to standard drawing.

### Example:
```csharp
Effect Shader0;
shader_set(Shader0);
//Drawing
shader_reset();
```
This code will set drawing target to `Shader0` and at the end reset the draw target back to basic draw target.

Back to [shaders](https://github.com/lofcz/SimplexRpgEngine/wiki/Shaders)