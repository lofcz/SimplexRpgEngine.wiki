# angle_difference
_returns the pixel distance between two points based upon either two vector points or 2 sets of X-Y input points._

### Syntax:
```csharp
angle_difference(double src, double dest)
```
### Vector
| Argument | Description |
|----------|-------------|
| `double` src | First angle |
| `double` dest | Subtractive angle |

**Returns:** `double`

### Description:
This function will return the difference between two input angles within -180 and 180. It is used to gather information to know which direction to rotate in the quickest way to get to a specific direction.

### X-Y Example 2:
```csharp
var driftangle = angle_difference(direction, image_angle);
direction -= min(abs(image_angle), 15) * sign(drift_angle);
```
Above code will rotate an object's image angle towards its nearest current direction by an incremental method.

Back to [Vectors](https://github.com/lofcz/SimplexRpgEngine/wiki/vectors)