User manual for collaborators of Rena Engine (Open Source)

# PixiJS

## Setup
Enter the following commands in the terminal => <br>
To create a JSON file (if there is none): npm init -y <br>
npm install pixi.js

## Application and Sprites

### **Application** 
Using PixiJS's [**APPLICATION**](https://pixijs.com/8.x/guides/components/application) class, it is possible to set up rendering in PixiJS. It is where visual objects will be added.

The application is created by first constructing an instance, then initializing asynchonously using ```.init()```

```ts
import { Application } from 'pixi.js';

const app = new Application();

await app.init({
  width: 800,
  height: 600,
  backgroundColor: 0x1099bb,
});

document.body.appendChild(app.canvas);
```

### **Sprites**

Using the [**SPRITE**](https://pixijs.com/8.x/guides/components/scene-objects/sprite) class, it is possible to display all of visual assets provided by hosts using RenaEngine.

Each **Sprite** represents an image to be displayed and it requires a **Texture**, a **transform** and **display state** to properly function in a scene graph.

```ts
import { Assets, Sprite } from 'pixi.js';

const texture = await Assets.load('path/to/image.png');
const sprite = new Sprite(texture);

sprite.anchor.set(0.5);
sprite.position.set(100, 100);
sprite.scale.set(2);
sprite.rotation = Math.PI / 4; // Rotate 45 degrees
```
The relation between the aforementionned elements is as follows:

Image asset -> Texture -> Sprite -> PxiJS Renderer

PixiJS supports images in the following formats:
- PNG
- JPEG/JPG
- WebP
- SVG


## Assets and Layering

### Assets 
- `await Assets.load(path)` loads a texture. The result is cached.
- Loading the same path again returns the same object (cheap to call repeatedly).
- `Assets.get(key)` reads from the cache without loading.
- Aliases: `Assets.load({ alias, src })`, then `Assets.get(alias)`.
- `Assets.unload(path)` frees memory.
- Formats: png, jpg, webp, mp4/webm, sprite sheets, bitmap and web fonts, JSON, basis/ktx2.
- Manifests and bundles are set up with `Assets.init()`. Useful for loading all of a game's assets at setup, which matches the Viewer's "receive all assets before rendering" requirement.

### Layering
- A Container groups display objects. Use `addChild`, `addChildAt`, `removeChild`, `removeChildAt`, `removeChildren`.
- `zIndex` sets draw order among siblings. Set `container.sortableChildren = true` to apply it, and call `sortChildren()` after changing it manually.
- `reparentChild` moves a child to another container and keeps its hierarchy position.
- Sorting many children every frame is expensive. Set `zIndex` ONLY when needed. Try to keep layers in separate containers.


## Review Viewer Modes and Controls
### Viewer Modes
| Mode | Purpose |
|---|---|
| Live Viewer (also called Standard Viewer) | Watch a game as it runs. Useful to test code against the host's agent. Admins can watch any game. |
| Recording (Playback) Viewer | Replay a finished game from a recording. Useful for debugging. |
| Competition mode (PvP) | Not a viewing mode. Nothing renders, the user sees a loading screen while code runs. Then the user downloads the action list and loads it into the Playback Viewer. |

### Controls
TODO

## Record Cross-Team Dependencies
TODO

Sources:
https://waelyasmina.net/articles/pixi-js-tutorial-for-complete-beginners/
