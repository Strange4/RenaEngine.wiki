Use this guide to create a brand new game so you can then [Host a competition]([[Host-User-Manual]]).

In this guide you will create a simple walking around game and play it for yourself!

# Installation
Make sure you see the [[Installation-Requirements]] to see what you need to install before you get started.
# Game Flow

### Handling Invalid turns
TODO: flesh this out

As a game developer, you need to take into account that the player may send invalid actions and respond accordingly. You have complete control over the game and therefore complete control over the game feel.

#### Common Patterns
- Ignoring invalid actions
- Ending the game after a *serious* invalid action
- Skipping the turn if a player does an invalid action
- Making the player try again if they send an invalid action:
	- Note that a player may *always* send an invalid action therefore the retry could *always* happen and make the game unplayable for the other players in turn based games.

# Your  first game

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

# Testing your own game

# Making your game manual

# Tips and Tricks