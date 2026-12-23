The game server is the brains of the game operation. It manages running the simulations for the players.

# Requirements

- Being able to run multiple games at once
- Load balancing and queuing players' games
- Build code and test player code in a safe and controlled environment
- Running headless simulations of games
- Matchmaking system for any amount of players
- Any game must accept one or more players
- Storing and replaying game sessions from events gathered between each client and server interaction.
- Players must be able to run their code in 3 modes: debugging, testing and playing
- Players' agents may or may not respond within the time frame and the decision must be left to the maker of the game.

# Game Modes

There are 3 modes that a participants can "run" their code
1. Debugging: Locally on their laptop sending messages to the server and playing against an admin test agent (as soon as the game is done it resets to play again). If the game is PVE, no admin test agent is required.
2. Testing: Participants queue in to make their latest uploaded code run inside the server (docker) and play against the admin test agent (can only requeue when their game was played).
3. Playing: When the administrators decide, the last uploaded version of a participants code will be put against the other participant's agents


### Testing and Passing The Test
Testing can occur one of two ways, either the player queues in for their latest version of their code to be tested or if their latest agent version is still untested.

The purpose of testing is to:
1. Allow participants to see how their code will behave in the same environment as real games.
2. See if participants have the *minimum* requirements to play the game (i.e. they would loose every single game)

To pass the test and compete, an agent must be able to complete a game against the admin agent and send minimum 1 action.

To test games that have more than 2 players, the admin agent will be utilized until the room is full. E.G: You have a 4 vs 4 game that you want a participant's agent to be tested, you need the participant player to be in the same room with 3 copies of the admin agent. If you are playing a 1v1, the admin agent is only needed once.

Some games will decide that an agent must always do an action and that if it doesn't that player looses. In these types of games, the test will not pass because the game will end immediately and the agent will not have made any actions.

# Participants's Code (Agents)

Players will have 3 SDKs (Software Development Kits) available to them to code in different languages: Python, C#, and Typescript. These SDKs will enable the participant to construct their best solution for the game offered by the hosts. The users will have access to a test solution with which they can go up against locally and manage the game session as they wish.

A replay view of the test game will be saved, enable participants to replay the simulations at will locally.

## Building Agents With Docker

When a participant submits code as their solution, it will be built and transformed into a named docker image ready to be used. This docker image can then be instantiated multiple times if it needs to play multiple games in parallel.

To do this, we will need to build a `DockerOrchestrator` that should:
- Take in a .ZIP file and build a docker image for its respective language.
- Start a container for a specific player agent and:
	- Give an environment variable to see which game it is a part of
	- Given environment variable to set the name of the server
	- Create a custom bridge network for each running container and connect them with only the game-server docker container
- Kill a container
- Keep track of the status of a container that was started. And clean up the status after the container was killed on purpose.

```csharp
// Example interface
public interface IDockerService
{
    // Any of these return an error explaining why it couldn't accomplish the task if it can't.
    public Task CreateOrReplaceImage(string playerId, string zipFilePath);
    public Task StartContainerWithId(string playerId, string containerId);
    public Task KillContainerWithId(string containerId);
    public Task GetContainerStatusAndLogs(string containerId);
}
```

#### Docker networking
To isolate the participant's containers, the docker service will need to create a docker network that includes *only* the participant container and the game-server when the game-server is running inside docker.

When the game-server is not running within docker. The default networking bridge will suffice.

## Communication protocols

Communication between the participant docker containers and the game server docker container will need to be done via WebSockets and protobuf serialization of messages. The agents will always respond to messages forming a functional unary remote procedure call (RPC) for every state request that is sent.
# Running Simulations

The goal is to have the simulations run separately from the graphics. This enables to us to simply store the server and client interactions as a sequence of linear events or actions from either side. This makes the game "run" headless as we can simply refer to these saved events in order to reconstruct the session and offload the rendering to the user.

The container management would be done with Kubernetes Pods where we can start, stop and monitor how participant agents are doing (i.e. did they crash?). This architecture would help us to keep track of containers while writing less code.

# Game Controller
The game controller is a code abstraction that separates *how* a game is run (game logic) and *which* game needs to be run at at what time.

The game controller needs to:
- Decide who is in what game
- Start a game
- See when a game was finished
- See when an agent in a game has crashed (TODO: figure out how to give this information to player/host)
- Tally the scores of games
- Keep track who won which game
- Decide when to save recordings of games

A  queue system will be needed in order for participants to be able to test their code on the host's infrastructure and keep the infrastructure running on a consistent amount of resources usage.

## Room system, PVP and Admin Agent

We must be able to accept any number of players that are playing the same "game" together.

## Matchmaking

Since one of the requirements is to be able to handle a great amount of player, we want to reduce minimize the amount of simulation to run once it is time to score players. Therefore, with huge amounts of players, we will run and ELO rating system similar to how chess rating works. The point is to have everyone go through a maximum amount of games against other players in order to get a ELO rating.

#### Available matchmaking styles
- TrueSkill (ELO)
- Brackets
- RoundRobbin

### Finals

Once an ELO rating is achieved, the players are ranked according to their rating from best to worst. Then, a group of 2^X top players are chose to compete in tournament elimination style games with an odd amount of rounds in order to produce a winner from each matchup. Thus, players progress through the brackets, and a winner is is declared in log(X) matches. The hosts will also be able to make the entire tournament or only certain brackets viewable by all the players at once. Following the design of [Simlations](#simulations), we will have the rounds simulated and then replayed live so that other players can view them.

# Timing & Synchronization
We will assume that any agents that are run are hostile and unreliable. That is, they may try to cheat the game and that they may not always respond in time for the next game tick (also called step).

Notice that an agent missing a tick (or step) in the game could be a valid strategy for certain games. For example, they could be doing an initial computation of strategy before their first move. The game server should leave it up to the game designer to decide what should be done when an agent doesn't answer in time.

To achieve these goals, the server must wait for the players in a room (or game) to answer within a time frame (say 0.5s) and collect all of the actions. If a player doesn't answer in this time frame, the player action is not collected and the simulation tick goes ahead without that player.


```mermaid
sequenceDiagram

autonumber

participant S as Game Server
participant A1 as Agent 1
participant A2 as Agent 2
participant A3 as Agent 3

Note over S: Start simulation tick (step)

S->>+A1: Send initial game state
S->>+A2: Send initial game state
S->>+A3: Send initial game state

A1->>-S: Action1
A2->>-S: Action1

Note over S,A3: Wait Ended 0.5s
Note over S: Advance simulation tick<br/>using only collected actions
par
	S->>+A1: State1
	S->>+A2: State1
end

A3->>-S: Action1

A1->>-S: Action2
A2->>-S: Action2

Note over S,A3: Wait Ended 0.5s
Note over S: Advance simulation tick<br/>using only collected actions
par
	S->>A1: State2
	S->>A2: State2
	S->>A3: State2
end

Note over S,A3: Repeat until game is over

```


# Game Implementation

To allow non turn based games to be played. The game implementation done by a game developer must follow the following interface.

```csharp
public interface IGame<S, A>
where S : class
where A : class
{
	public Dictionary<string, S> OnCreate(HashSet<string> players);
    public Dictionary<string, S> DoAction(Dictionary<string, A> playerIdToAction);
}
```

The `OnCreate` method will be used when a game is created and the agents are known. The id's of the players will be given to the game to know which players are part of this game. The number of players in the hash set will be the amount configured by the game developer beforehand (the number of players in a game). The return type indicates which states should be sent to which agents. The agents who's state is not in the return dictionary means that they will not have a state sent to them and therefore will **not** execute and return an action (useful for turn based games).


The `DoAction` method exposes the game to all the players to answered within the time limit and what their action was. The return type indicates which states should be sent to which agents. The agents who's state is not in the return dictionary means that they will not have a state sent to them and therefore will **not** execute and return an action (useful for turn based games).

# SDK Generation

The SDK generation will be handled for each language the same way. We describe the types in CSharp and annotate which fields need to be sent to the client.
We generate the .proto file for the specific types. And then we generate file types and connection code for each language.

```mermaid
flowchart TD
    Types["Define types in C#"] --> Fields["Annotate fields to send to the client"]
    Fields --> Schema["Generate shared .proto schema"]
    Schema --> Generation["Generate SDK for each supported language"]

    Generation --> TS["TypeScript"]
    Generation --> CS["C#"]
    Generation --> PY["Python"]

    TS --> TSFiles["Type definitions and connection code"]
    CS --> CSFiles["Type definitions and connection code"]
    PY --> PYFiles["Type definitions and connection code"]

    TSFiles --> TSSDK["TypeScript SDK"]
    CSFiles --> CSSDK["C# SDK"]
    PYFiles --> PYSDK["Python SDK"]
```


# Game Events

To communicate with the game viewer and record what is happening inside a game. Events about a game will be recorded.

All events will be recorded in json format using text enums to differentiate between them.
Events will be gathered into a json array and sent once per game update.

For all events, only the fields that have changed will be sent out as events to save bandwith and memory. See each event specifically to see which fields are nullable.

```json
// SSE Events
{
	"index": 0, // index of the current game tick
	
	// When no events have changed information, events is an emtpy array
	"events": [
	{
		"eventType": "RENDERABLE_CHANGE",
		"changes": [
			{
				"id": "sse-test",
				"position": [1, 1],
				"assetPath": "/sprites/test.png",
				"size": [1, 1],
				"type": "MAP",
				"layer": 0
			}
		]
	},
	{
		"eventType": "PLAYER_STATS_CHANGE",
		"playerStatistics":
		{
			"pid123":
			{
				"score": 1,
				"color": "blue"
			}
		}
	}
	]
}
```
#### RenderableChangeEvent

The renderable determines that some renderable state has changed. It has been either created, updated, or deleted from the game.

See [Game Viewer Requirements](Game-Viewer-Requirements#Defintions)

```json
{"eventType": "RENDERABLE_CHANGE", "changes": ...}
```

#### PlayerStatsUpdatedEvent
A specific statistic about a player has been updated. 

```ts
interface PlayerStatsChangeEvent {
	eventType: "PLAYER_STATS_CHANGE",
	
	// player_id to player_stat
	playerStatistics: Record<string, PlayerStatsDiff>
}

interface PlayerStatsDiff {
	score?: number,
	color?: string,
	
	// Record of stat_id to stat_value
	otherStats?: Record<string, string>
}
```

#### GameStartedEvent
Sent when the game has started.

Format:
```json
{"eventType": "GAME_STARTED"}
```

#### GameEndedEvent
Sent when the game has ended. Also determines the winners.

```json
{"eventType": "GAME_ENDED", "winners": ["playerId1", "playerId2"]}
```

A game can end with an unforgivable action. When that happens, the game will send a game ended event with an error message saying why the game ended unexpectedly.

```json
{"eventType": "GAME_ENDED", "winners": ["playerId2"], "error": ["playerId1 did an unforgivable action: They didn't place their battleships correctly in the first turn"]}
```
#### SoundEvent
> Note: This event will be implemented last due to its technical implementation cost compared to its value provided.

Sent when a game sound needs to be be played.

```json
{"eventType": "SOUND_PLAYED", "soundId": 1, "assetPath": "/assets/hit.mp4", "loop": true, "stop": true}
```
