# instance_number
_Return how many of selected object is in room_

### Syntax:
```csharp
instance_number(obj)
```

| Argument | Description |
|----------|-------------|
| `Type` obj | Object to count how many |

**Returns:** `int`

### Description:
Return how many of selected object is in room, for example someone who will play your game can see how many coins are still in level.

### Example:
```csharp
int instancesInGame = instance_number(typeof(oYourObject));
```
This code will save to variable `int` instancesInGame how many of `oYourObject` are in the room.

Back to [Instances](https://github.com/lofcz/SimplexRpgEngine/wiki/Instances)