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
## Review Viewer Modes and Controls
## Record Cross-Team Dependencies


Sources:
https://waelyasmina.net/articles/pixi-js-tutorial-for-complete-beginners/
