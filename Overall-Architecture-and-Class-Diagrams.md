# Instructions
Show us the layers in your system and your domain classes. You can also include individual class diagrams in your stories on GitHub
Put in your highlevel arch diagram (ie the major components)

For all existing arch diagrams, please only describe changes in your arch

# Initial Domain and Sequence Diagrams 
## Domain Diagram
This diagram makes explicit the separation of the different aspects of our project, specifically that all communication between the actual game and any client will go through the FrontendServer first.

**Note**: The Website is not an actual class, it is simply the collection of frontend webpages, there may be webpages that are not outlined here later on, the GameViewer is a React Component that will be used in the LiveViewer and ReplayViewer pages, and the HostCreatedGame is an implementation of the GameServer with actual game logic, which will be the responsibility of anyone using our product.

![Initial Domain Diagram](./assets/OverallArchitecture-V1.drawio.png)

## Sequence Diagrams
### Live Testing Sequence Diagram
This diagram shows the initial design of communication between all the required components for a participant to live test their agent code

![Initial Live Testing Diagram](./assets/LiveTestingSequenceDiagram-V1.vpd.png)

### Connection and Room Life Sequence Diagram
This diagram shows how connections will turn into Rooms and how those will interact with the game to play it with participant code. This will allow the Room to control who gets what state and when depending on how the game is configured.

We also explored having each socket connection completely separate and using locks to determine turn order, but we didn't manage to find a solution which could be extended should we need to.

```mermaid
sequenceDiagram
    participant Client as Client / Docker
    participant Server as GameServer
    participant Handler as GameSocketHandler
    

    activate Client
    Client->>Server: connect()
    activate Server
    Server-->>Client: 101 Switching Protocols (WebSocket)
    deactivate Client
    Server->>Handler: GameConnect()
    deactivate Server
    activate Handler
    create participant Connection as GameSocketConnection
    participant Manager as GameRoomManager
    Handler->>Connection: new GameSocketConnection()
    Handler->>Connection: handleConnection()
    activate Connection
    deactivate Handler
    Connection->>Manager: register(playerId, socket)
    activate Manager
    Manager-->>Connection: Channel<Result> channel
    Connection-)Connection: channel.WaitToReadAsync)
    deactivate Connection

    Note over Manager: Last required connection registered for the room
    create participant Room
    Manager->>Room: new Room(channels, sockets)
    deactivate Manager
    activate Room
    Note over Room: Runs on a new thread
    create participant Game
    Room->>Game: new Game()
    Room->>Game: getInitial()
    activate Game
    Game-->>Room: Initial player states
    deactivate Game
    

    loop While !isOver
        Room-)Client: sendAsync(state)
        Room->>Room: receiveAsync()
        deactivate Room
        Client-)Room: sendAsync(action)
        activate Room
        Room->>Game: doAction(actions)
        activate Game
        Game-->>Room: states
        deactivate Game
    end
    
    destroy Game
    Room-xGame: Terminate game

    Room->>Room: sendOverToChannels()
    activate Connection
    Connection->>Manager: unregister(playerId)
    activate Manager
    deactivate Manager
    deactivate Room
    Connection-)Client: sendCloseOutput()
    deactivate Connection
    Note over Handler,Connection: Connection handling completes
    Note over Room: Room terminates
```
## Class Diagrams

### Game Server Diagram
These class diagrams represent the current state of our server and how everything is connected
```mermaid
classDiagram
    direction TB

    class IGame~S,A~ {
        <<interface>>
        +Logger : ILogger [0..1]
        +GetName() string
        +GetInitial(playerIDs : HashSet~string~) Dictionary~string,S~
        +DoAction(playerToAction : Dictionary~string,A~) Dictionary~string,S~
        +IsGameOver() bool
        +GetAllRenderables() List~GameRenderable~
    }
    class BattleshipGame

    class RenaServer~G,S,A~ {
        -_app : WebApplication
        +Create(args : string[])$ Task~RenaServer~
        +Start()
    }
    class RenaServerSetup {
        <<utility>>
        +SetRenaServices(builder : WebApplicationBuilder)$ RenaOptions
        +UseRenaEndpoints(app : WebApplication)$
    }
    class RenaCLI {
        +UseRenaCLI(args : string[], options : RenaOptions)$
    }
    class RenaOptions {
        +ServerPort : int = 3000
        +TSProtoPath : string
        +GenerationDirectory : string
        +UploadsDirectory : string
        +MaxZipFileSizeBytes : uint
        +AdminToken : string
        +Features : Dictionary~string,bool~
        +RoomSize : int = 2
        +HostBotZipPath : string
        +HostBotDockerfile : string
    }
    class RenaServerHandlers {
        +HandleDownloads(languageName : string, options)$ Task~IResult~
        +HandleUpload(playerId : string, file : IFormFile, options)$ Task~IResult~
        +HandleSSEConnection(playerId : string, context : HttpContext, manager : IGameRoomManager)$ Task
        +GetFeatureSetting(featureKey : string, settings : CompetitionSettingsState)$ IResult
        +UpdateFeatureSetting(featureKey : string, request, settings, options)$ IResult
        -TokensMatch(suppliedToken : string, expectedToken : string)$ bool
    }
    class CompetitionSettingsState {
        -_features : Dictionary~string,bool~
        +TryGetFeature(featureKey : string, out enabled : bool) bool
        +TrySetFeature(featureKey : string, enabled : bool) bool
    }

    class GameSocketHandler~G,S,A~ {
        +GameConnect(context : HttpContext, playerId : string) Task
    }
    class GameSocketConnection~G,S,A~ {
        +PlayerId : string
        +HandleConnection() Task
    }
    class IGameRoomManager {
        <<interface>>
        +RegisterForTest(playerId : string, socket : WebSocket) Result~ChannelReader~
        +UnRegister(playerId : string) Task
        +GetBroadcasterForPlayer(playerId : string) Result~RenderableBroadcaster~
    }
    class GameRoomManager~G,S,A~ {
        -_rooms : ConcurrentDictionary~string,GameRoom~
        -_channels : ConcurrentDictionary~string,ChannelWriter~
        +IsCompetitionMode : bool = false
        -HandleRoomExceptions(e : Exception, affectedPlayers : ICollection~string~) Task
    }
    class IMatchMaker~G,S,A~ {
        <<interface>>
        +GetTestRoom(playerId : string, numPlayers : int) Result~GameRoom~
        +BuildHostBotImage(imageId : string, codeZipPath : string, dockerFilePath : string, language : string) Task
        +RemovePlayer(playerId : string)
    }
    class MatchMaker~G,S,A~ {
        -_hostBotImageId : string [0..1]
        -_playerRooms : ConcurrentDictionary~string,GameRoom~
    }
    class GameRoom~G,S,A~ {
        -_connections : ConcurrentDictionary~string,Connection~
        -_roomSize : int
        +IsStarted : bool = false
        +/IsFull : bool
        +/PlayerIds : ICollection~string~
        +AddPlayer(playerId : string, connectionInfo : Connection) bool
        +RemovePlayer(playerId : string) Result~bool~
        +RunRoom() Task
        -SendAndWaitForResult(playerToState : Dictionary~string,S~) Task~Dictionary~
    }
    class IRenderableWatcher {
        <<interface>>
        +SetCurrentRenderables(renderables : List~GameRenderable~)
    }
    class RenderableBroadcaster {
        -_subscribers : ConcurrentDictionary~Channel,byte~
        -_history : List~RenderableChange~
        -_lastRenderables : List~GameRenderable~
        -_lastChangeindex : int = 0
        +Connect() Channel~RenderableChange~
        +Disconnect(channel : Channel~RenderableChange~)
    }
    class RenderableDiffer {
        +GetRenderableDiff(oldRenderables : List~GameRenderable~, newRenderables : List~GameRenderable~)$ List~GameRenderableDiff~
    }
    class IDockerService {
        <<interface>>
    }

    BattleshipGame ..|> IGame : S → PlayerState, A → PlayerAction
    RenaServer ..> RenaServerSetup : «use»
    RenaServer ..> RenaCLI : «use»
    RenaServer ..> IMatchMaker : «use»
    RenaServerSetup ..> RenaOptions : «create»

    GameSocketHandler --> "1" IGameRoomManager
    GameSocketHandler ..> GameSocketConnection : «create»
    GameSocketConnection --> "1" IGameRoomManager

    GameRoomManager ..|> IGameRoomManager
    GameRoomManager --> "1" IMatchMaker
    GameRoomManager "1" o-- "0..*" GameRoom

    MatchMaker ..|> IMatchMaker
    MatchMaker "1" o-- "0..*" GameRoom
    MatchMaker ..> GameRoom : «create»
    MatchMaker ..> RenderableBroadcaster : «create»
    MatchMaker --> "1" IDockerService

    GameRoom ..> IGame : «create»
    GameRoom --> "0..1" IRenderableWatcher
    RenderableBroadcaster ..|> IRenderableWatcher
    RenderableBroadcaster ..> RenderableDiffer : «use»

    RenaServerHandlers ..> IGameRoomManager : «use»
    RenaServerHandlers ..> CompetitionSettingsState : «use»
    RenaServerHandlers ..> RenaOptions : «use»
```

#### Docker Subsystem Diagram
```mermaid
classDiagram
    direction LR

    class IDockerService {
        <<interface>>
        +CreateOrReplaceImageAsync(playerId : string, zipFilePath : string, dockerFilePath : string, language : string, buildArgs : Option) Task~Result~
        +StartContainerWithIdAsync(containerId : string) Task~Result~
        +CreateAndStartContainerWithIdAsync(containerId : string, imageId : string, envVars : Option) Task~Result~
        +KillContainerWithIdAsync(containerId : string) Task~Result~
        +DeleteContainerWithIdAsync(containerId : string) Task~Result~
    }
    class AbstractDockerService {
        <<abstract>>
        #_client : IDockerClient
        #_logger : ILogger
    }
    class DockerService {
        -_containers : DockerContainerService
        -_images : DockerImageService
        -_buildContextStrategies : Dictionary~string,IDockerBuildContextStrategy~
    }
    class IDockerContainerService {
        <<interface>>
    }
    class DockerContainerService {
        +CreateContainerAsync(imageId : string, containerId : string, parameters) Task~Result~
        +StartContainerAsync(id : string, parameters) Task~Result~
        +StopContainerAsync(id : string) Task~Result~
        +DeleteContainerAsync(id : string, parameters) Task~Result~
        +GetContainerByIdAsync(id : string, isRunning : bool) Task~Result~
    }
    class IDockerImageService {
        <<interface>>
    }
    class DockerImageService {
        +CreateImageAsync(request : DockerImageBuildRequest, buildContextPath : string) Task~Result~
        +DeleteImageAsync(imageId : string, parameters) Task~Result~
        +FindImageByIdAsync(id : string) Task~Result~
    }
    class IDockerBuildContextStrategy {
        <<interface>>
        +LanguageName : string
        +CreateAsync(request : DockerImageBuildRequest) Task~Result~
    }
    class TypeScriptDockerBuildContextStrategy
    class IDockerBuildContext {
        <<interface>>
        +ContentPath : string
    }
    class TemporaryFileDockerBuildContext {
        +DisposeAsync() ValueTask
    }
    class DockerImageBuildRequest {
        +ImageName : string
        +Dockerfile : string
        +FilesArchivePath : string
        +Language : string
        +BuildArgs : IDictionary~string,string~
    }

    DockerService ..|> IDockerService
    AbstractDockerService <|-- DockerService
    AbstractDockerService <|-- DockerContainerService
    AbstractDockerService <|-- DockerImageService
    DockerContainerService ..|> IDockerContainerService
    DockerImageService ..|> IDockerImageService
    DockerService "1" *-- "1" DockerContainerService
    DockerService "1" *-- "1" DockerImageService
    DockerService "1" o-- "1..*" IDockerBuildContextStrategy
    TypeScriptDockerBuildContextStrategy ..|> IDockerBuildContextStrategy
    TypeScriptDockerBuildContextStrategy ..> TemporaryFileDockerBuildContext : «create»
    TemporaryFileDockerBuildContext ..|> IDockerBuildContext
    DockerService ..> DockerImageBuildRequest : «create»
    DockerImageService ..> DockerImageBuildRequest : «use»
```

#### Shared Renderable Diagram
```mermaid
classDiagram
    direction LR
    class RenderableType {
        <<enumeration>>
        MAP
        OBJECT
        DECORATION
    }
    class GameRenderable {
        +Id : string
        +Position : int [2]
        +AssetPath : string
        +Size : int [2]
        +Rotation : int [0..1]
        +Type : RenderableType
        +Layer : int
        +Equals(obj : object) bool
        +GetHashCode() int
    }
    class GameRenderableDiff {
        +Removed : bool [0..1]
    }
    class RenderableChange {
        +Index : int
    }
    GameRenderable <|-- GameRenderableDiff
    GameRenderable "0..*" --> "1" RenderableType
    RenderableChange "1" *-- "1..*" GameRenderableDiff : Changes
```

