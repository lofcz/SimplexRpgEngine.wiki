# instance_furthest
_Return furthest GameObject_

### Syntax:
```csharp
instance_furthest(position, obj, countMe)
```

| Argument | Description |
|----------|-------------|
| `Vector2` position | Position from to start comparing distance |
| `Type` obj | Object for comparing |
| `bool` countMe | bool for counting this object too |

**Returns:** `GameObject`

### Description:
This function will find furthest object from given position

### Example:
```csharp
GameObject furthestObj = instance_furthest(Position, typeof(oObjectToFind), false);
```
This code will find furthest object named `oObjectToFind` and save it to local variable `GameObject` furthestObj.

Back to [Instances](https://github.com/lofcz/SimplexRpgEngine/wiki/Instances)