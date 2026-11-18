This is the Host's user manual
aka the Holy Grail to host their game using Rena Engine for their event/ competition

A host must follow this guide step by step if they wish to succeed.

# Running The Engine
Make sure that you take a look at [[How To Run]] to make sure can run the game engine. Afterwards, you can create your own game or modify the game given in this example.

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

### Handling Invalid turns
TODO: flesh this out

As a game developer, you need to take into account that the player may send invalid actions and respond accordingly. You have complete control over the game and therefore complete control over the game feel.

#### Common Patterns
- Ignoring invalid actions
- Ending the game after a *serious* invalid action
- Skipping the turn if a player does an invalid action
- Making the player try again if they send an invalid action:
	- Note that a player may *always* send an invalid action therefore the retry could *always* happen and make the game unplayable for the other players in turn based games.