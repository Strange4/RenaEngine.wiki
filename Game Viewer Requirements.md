The game viewer is the one responsible for viewing characters, objects and map in a single game. For the sake of simplicity, we will call these "Renderables" which are all the types of things can can be rendered.

# Requirements
- Use [PixiJs](https://pixijs.com/8.x/playground)
- Be able to speed up and slow down the animation time (time between a frame change).
- Go back from one change to the previous change.
- Step through all the changes one by one.
- Must be able to run inside docker

# Input Flow

Given a list of renderables, the game viewer must display all of them using their position, size and other aspects of a renderable.

The game viewer must take a list of `RenderableChange`, which is a list of all the renderables that changed since the last index. Note: when there is a renderable with an id the game viewer hasn't seen before, it means that it is a new object being rendered.

# Animation and viewing a game

Given this list of `RenderableChange`s, the game viewer must animate them in the order of the indexes.[]()

For example, this list of changes will need to animate the player moving from 0,0 to 0,1.
```typescript
const changes: RenderableChange[] = [
  {index: 0, changes: {id: "player1", position: [0,0]}},
  {index: 1, changes: {id: "player1", position: [0,1]}}
]
```

# Definitions

```typescript
interface Renderable {
	id: stirng;
	position: [number, number];
	assetPath: stirng;
	size: [number, number];
	type: RenderableType,
	layer: number
}

enum RenderableType {
	MAP,
	OBJECT
}

interface RenderableChange {
	index: number,
	changes: Renderable[] // what changed since last index
}
```