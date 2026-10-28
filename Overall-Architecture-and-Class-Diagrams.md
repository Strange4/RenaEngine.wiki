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