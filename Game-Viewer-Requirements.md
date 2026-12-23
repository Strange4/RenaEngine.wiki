The game viewer is responsible for displaying the visual elements of a game, such as maps, units, markers, and decorations. We call all of these elements "Renderables." A renderable does not need to represent a player.

# Requirements
General:
- Use [PixiJs](https://pixijs.com/8.x/playground) to render the game
- Render the next frame based on changes received
- Generically render any supported 2D grid-based game without game-specific Viewer code

Recording Viewer:
- Be able to speed up and slow down the animation time (time between a frame change) including pausing.
- Go back from one change to the previous change.
- Step through all the changes one by one.
- Must be able to run inside docker

Live Viewer:
- Save the list of changes as they are received to be able to play them back upon termination (extra)

# To view the games (urls for testing)
For the live viewer: /live-viewer/5   or any other # 
# Setup

Before being to render anything, the game viewer must must receive the first renderable (index 0) as the map to render the other renderables to the scale of the map. The viewer may also load and save all items in `/assets/renderables` since they are potential renderable assets.

# Input Flow

Given a list of renderables, the game viewer must display all of them using their position, size and other aspects of a renderable.

The game viewer must take a list of `RenderableChange`, which is a list of all the renderables that changed since the last index. Note: when there is a renderable with an id the game viewer hasn't seen before, it means that it is a new object being rendered.

The game viewer must also be able to append to this list of Renderable changes a new change and be able to render the latest one whenever there is a new one.

The viewer input sources are:
1. Server side events
2. Input .json file that holds and array or renderable change.

# Animation and viewing a game

Given this list of `RenderableChange`s, the game viewer must animate them in the order of the indexes.

For example, this list of changes will need to animate the player moving from 0,0 to 0,1.
```typescript
const changes: RenderableChange[] = [
  {index: 0, changes: {id: "player1", position: [0,0]}},
  {index: 1, changes: {id: "player1", position: [0,1]}}
]
```

The game viewer should be able to scrub through all of these changes by going back and forward by one or many indexes. Think of a video editor but new frames can be added at the end. Any changes between two frames should be animated using linear interpolation to have some smooth animation (unless the animation speed is too high).
# Definitions

```typescript
interface GameRenderable {
	id: string;
	position?: [number, number]; //tile size
	assetPath?: string;
	size?: [number, number]; //tile size
	rotation?: number, // 0, 90, 180, 270. Clockwise. Around the position tile
	type?: RenderableType;
	layer?: number; // higher is on top of lower. (e.g map is 0)
	removed?: boolean; //optional boolean to mark removed elements
}

enum RenderableType {
	MAP,
	OBJECT,
	DECORATION
}

interface RenderableChangeEvent {
	eventType: "RENDERABLE_CHANGE",
	changes: Renderable[] // what changed since last index
}
```


### Definitions explanations
The ID is the unique identifier for a renderable. When something changes about that renderable, that unique identifier shall be used.

##### Renderable change
A change in a renderables means that *something* has changed that should be rendered. For example: 
- a new ID that hasn't been seen before is a *new* object that must be rendered
- An ID that already exists that has the `"removed": true` option set means that that renderable should not be shown from then forth.
- An ID that already exists but changes in rotation or position means that object should be moved.
- An ID that already exists but changes in asset means that it should be rendered from then on with this new different asset.

##### Assets and scaling
All assets that will be loaded **WILL** be scaled to the size of the tiles that is given in the renderable. For example: A boat that is 2x1 but the image given is a 32x32 pixel image. The image shall be stretched horizontally to fix the aspect ratio and size of the object.

##### Rotation
The origin of the rotation shall be the center of the `position` tile. For example, here is a 4x1 boat rotatated around the 90 degrees clockwise.

```json
{"index": 0, "changes": [{"id": "boat1", "position": [2,2], "assetPath": "/assets/boat.png", "size": [2,1], "type": "OBJECT", "layer": 1 }]}
// Other message
{"index": 1, "changes": [{"id": "boat1", "rotation": 90 }]}
```

![Rotation Example](./assets/ViewerRotationExample.png)

##### Map
The map information will be given in the first renderable change. To setup the rest of the changes. All of the later positions will be given
```json
{
	"index": 0,
	[{"id": "map", "position": [0,0], "assetPath": "/assets/map.png", "size": [11,7], "type": "MAP", "layer": 0 }]
}
```

The map gives crucial information about how the game is rendered. The entire map shall always be in view and should always preserver the aspect ratio. Because of these two constraints. The size of a tile in pixels is always determined dynamically when the size of the screen changes.

In simple words: `const tileSize = screen_width/num_tiles;`

https://github.com/user-attachments/assets/5086aaba-3d4c-4f99-8fc7-915b53d0c4c2

## Illustration of the Position and Size logic with the 2d game grid system:
<img width="1964" height="1312" alt="image" src="https://github.com/user-attachments/assets/55eed754-1d21-454e-ab09-b18ac2b3c821" />
<img width="1676" height="1146" alt="image" src="https://github.com/user-attachments/assets/468bcb5f-e58c-4cb9-8fdc-e12dc4d0e604" />

# Generic Viewer Scope

The Viewer should not contain game-specific concepts such as players, ships, or resources. It should only display the renderables it receives. For example, a Battleship game could represent its board as a map and its ships and hit markers as objects. The Game Server team will define how game state is converted and sent to the Viewer.

# Artifacts
Both Viewers follow artifacts detailed under Server Requirements

## Operation Contracts
**Listed Operations:** <br>
creating a renderable --> create(renderable: GameRenderable): Promise<void> <br>
updating a renderable --> update(renderable: GameRenderable): Promise<void> <br>


**C1: Create a renderable (Task 2.3.2)**
Operation: create(renderable: GameRenderable): Promise<void><br>
Related issues: task 2.3.2, 2.3.1<br>
Preconditions: <br>
- The viewer is initialized with a known tilesize resolution setup
- No renderable with renderable.id exists<br>
Postconditions: <br>
- A renderable gets created with the id in the viewer (with initialized properties)
- The asset gets loaded. In case of a failure, a placeholder is rendered
- PixiJS sprite gets created with all initialized properties

**C2: Update a renderable (Task 2.3.3)**
Operation: update(renderable: GameRenderable): Promise<void><br>
Related issues: task 2.3.3, 2.3.1<br>
Preconditions: <br>
- Viewer is initialized with a known tile size (resolution setup)
- A PixiJS sprite exists for the given renderable id
- renderable? differs from the currently stored renderable (we must impose a change, cannot update to the same existing thing when updating)<br>
Postconditions: <br>
- The renderable asset gets loaded (if failure, placeholder gets used)
- PixiJS sprite's properties get updated to reflect the change



# PixiJS References

- [Assets](https://pixijs.com/8.x/guides/components/assets) for loading textures from asset paths.
- [Sprite](https://pixijs.com/8.x/guides/components/scene-objects/sprite) for displaying and positioning renderables.
- [Container](https://pixijs.com/8.x/guides/components/scene-objects/container) for grouping renderables and controlling their drawing order.
