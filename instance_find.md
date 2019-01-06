# instance_find
_Returns list by predict input_

### Syntax:
```csharp
instance_find(predicate)
```

| Argument | Description |
|----------|-------------|
| `Predicate<T>` predicate | your requirements for GameObjects|

**Returns:** `GameObject` list

### Description:
Returns list by your requirements for GameObjects like distance.

### Example:
```csharp
List<oSampleObject> myList = instance_find<oSampleObject>(x => x.Position.X > 100 && x.Direction < 270);
```
This code will return objects with Position.X higher than 100 and x.Direction lower than 270.

Back to [Instances](https://github.com/lofcz/SimplexRpgEngine/wiki/Instances)