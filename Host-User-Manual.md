This is the Host's user manual
aka the Holy Grail to host their game using Rena Engine for their event/ competition

A host must follow this guide step by step if they wish to succeed.

# Game Development

### Creating Types

When creating types, do **NOT** put default values beside the zero value of the type unless they represent a none value.

```csharp

// ✅️
[DataContract]
public class Coordinate
{
    [DataMember(Order = 1)]
    public int X { get; init; } = 0;

    [DataMember(Order = 2)]
    public int Y { get; init; } = 0;
}

// ❌️
[DataContract]
public class ShotRecord
{
    [DataMember(Order = 1)]
    public Coordinate Coordinate { get; init; } = new Coordinate(-1, -1);

    [DataMember(Order = 2)]
    public ShotResult Result { get; init; } = ShotResult.Miss;
}
```