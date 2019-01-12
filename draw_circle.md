# draw_circle
_Draw circle with specified options_

### Syntax:
```csharp
draw_circle(pos, r, outline, startAngle, totalAngle)
```

| Argument | Description |
|----------|-------------|
| `Vector2` pos | Position |
| `int` r | Radius |
| `bool` outline | Set outline on or off |
| `int` startAngle | Angle where to start drawing circle |
| `int` totalAngle | Total angle to draw |

**Returns:** `void`




### Description:
This function will draw specified circle in game.

### Example:
```csharp
draw_circle(Position,20,true);
```
Above code will draw primitive circle with radius 20px.

Back to [Shapes](https://github.com/lofcz/SimplexRpgEngine/wiki/shapes)