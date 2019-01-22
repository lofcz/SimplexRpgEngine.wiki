# shader_set
_Set a shader for drawing_

### Syntax:
```csharp
shader_set(shader)
```

| Argument | Description|
|----------|------------|
|    `Effect` shader    | Index of the shader |

**Returns:** `void`

### Description:
This function set the drawing target to the given shader. You can end shader use with function [shader_reset](https://github.com/lofcz/SimplexRpgEngine/wiki/shader_reset).


### Example:
```csharp
Effect Shader0;
shader_set(Shader0);
```
All further drawings will be done in the `Shader0`.

Back to [shaders](https://github.com/lofcz/SimplexRpgEngine/wiki/Shaders)