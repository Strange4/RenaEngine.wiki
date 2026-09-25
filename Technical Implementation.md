# Technical Implementation

### Requirements

- Participants must be able to see their local game being played.
- Admin must be able to see any game being played.
- Games must be able to be recorded and replayed.
- Participants must be able to write their code in at least Typescript, C# and python.
- Admins must be able to provide a test code to play against any player who wants to test their code on their computer.
- Admins must be able to create any kind of 2D grid based game of their liking without modifying the code that we (RenaEngine) ship.
- Players must be able to confront each other in a round robin style of confrontations where each player goes against every other player.

```python
server_name = env["SERVER_NAME"]

while True:
	server.doAction({...})
	time.sleep(1)
```

```zsh
SERVER_NAME = "http://localhost/" python3 main.py
```

```zsh
SERVER_NAME = "http://server.name" python3 main.py
```

### System Architecture

```mermaid
architecture-beta
	group re[RenaEngine]

	service renderer(internet)[Game Viewer] in re
	service server(server)[Game Server] in re
	service client(disk)[Participant Client Code] in re
	service admin(internet)[Admin Page] in re
	service testClient(disk)[Admin Client Code] in re

	renderer:R <-- L:server
	server:R <-- L: client
	admin:T <--> B:server
	admin:R <-- L:testClient
```

#### Game Viewer

A minimal web page (Typescript + React + Vite) that listens using a Server Side Events connection to game updates and uses [PixiJs](https://pixijs.com/8.x/playground) to render all of the assets in their positions as well as the score.

Why SSE? Because its simpler and we don't need two sided communication. The web viewer is only to see whats going on.

The main part of the renderer is a react component that is exposed as a library that, given a playerId, renders every single renderable item given by the server event. The server shall only sends updated items (ie ones that have not changed in position, asset, or size). A renderable item looks like this:

```json
[{"id": "...", "position": [x,y], "assetPath": "/assets/ballon.svg", "size": [x,y], "type": "object", "layer": 2}, {..., "type": "object"}]
```

The game viewer is there for 2 reasons:

1. Render the current game that is going on while the player is testing their code against the admin given opponent.
2. Render previous games that are being played that were recorded as a series of these server side events to see what happened during the competition.

#### Game Server

The core of the game lives here (C# + Asp Net) via a `public ClientState DoAction(string playerId, Action action)` loop. Every time that the player client code sends a GRPC request to do an action, the server executes that action for a player and returns the new state that the player should see.

```csharp
public PlayerState DoAction(string PlayerId, PlayerAction action)
{
	Vector2 delta = new();
	switch (action.Direction)
	{
		case MovementDirection.Up:
			delta = new Vector2(0, 1); break;
		case MovementDirection.Down:
			delta = new Vector2(0, -1); break;
		case MovementDirection.Left:
			delta = new Vector2(-1, 0); break;
		case MovementDirection.Right:
			delta = new Vector2(1, 0); break;
	}
	this.Player.Position += delta;
	return new PlayerState { Position = this.Player.Position };
}
```

Since the Server is done in C# and Protobuf, we use [protobuf-net](https://docs.protobuf-net.dev/) to dynamically create GRPC type descriptors and server descriptors to receive and send data. Something that looks like:

```csharp
[DataContract]
public class PlayerState
{
    [DataMember(Order = 1)]
    public Vector2 Position { get; set; }

    private string myThing {get; set;}

    [DataMember(Order = 2)]
    public string hello;
}

[DataContract]
public class PlayerAction
{
    [DataMember(Order = 1)]
    public MovementDirection Direction { get; set; }
}

[DataContract]
public enum MovementDirection
{
    Up,
    Down,
    Left,
    Right
}
```

The server will use these dynamically created GRPC types to create [.proto](https://protobuf.dev/programming-guides/proto3/) files that are used by [client generators](https://grpc.io/docs/languages/) to create the client code for every language that we support. These will be generated via `HTTP GET /clients/[language]` which lazily generates the code, saves it to a folder in the server, creates a ZIP file and returns said zip file. Later requests for the same language will reuse the same zip file.

```typescript
while (true) {
  // Put your action here!
  const action: Action = {};
  const state = await client.doAction(action);
  console.log(state);
}
```

Additionally, each game loop, we record the SSE that were sent to the viewer and allow them to be queried via a `HTTP GET /games/[playerId]/[number]`

#### Participant Code

The participant code will be written on their own code editor and import the generated code from the library that we provide. Participants shall only upload the non generated code via the Game Viewer website using one file named `main.lang` that will be used as the entrypoint to their program.

The code that is uploaded to the game server will be assigned in a folder for that playerId, used to programatically build a docker image for that specific player that will be started and killed to play games.

#### Admin Page

The admin page is the visual overview of what is going on in the game server. It is responsible for making the server accept new connections. See all of the playerIds that are allocated and allowed. as well as allocate new ones. See each individual game being played. See who has uploaded uploaded their code and when. It is also the only page that is able to upload the admin test opponent for players to test against.

### Communication Diagrams

**Uploading code**

```mermaid
sequenceDiagram

Player->>+Server: POST /code/[participantId] (latest code)

Server-->>-Player: OK

```

**Game Loop**

```mermaid
sequenceDiagram

PlayerCode->>+Server: GRPC /DoAction/[playerId]
Server-->>+Viewer: SSE {"updated": [objectId: position]}
Server->>-PlayerCode: GRPC {"updatedState": {...}}
```

### Round Robin and Scoring

To allow each player to play against other, the game server will keep a list of all the players that are allowed. A game is comprised of an arbitrary number of players that will be assigned to a "room".

Each game tick, the players will have a limited amount of time to send a request to the server to do an action. When all actions are gathered, they are given to the game code to decide what is the new state given to all players. When the game is over, the score is kept by the server and each player who has won gets an additional win count. The player leaderboard is also kept ranking each player with the amount of wins that they have.
