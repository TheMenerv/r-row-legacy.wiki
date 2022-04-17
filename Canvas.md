The engine provide an automatic canvas system.

The canvas is the surface where the game is drawn.

---
# Usage

Set canvas configuration on `/src/config.json` file.

It contain these lines:
```json
"canvas": {
  "width": 1280,
  "height": 720,
  "fullScreen": true,
  "node": "body",
  "antiAliasing": false
},
```

- `width` and `height` attributes define the canvas base size in pixel.
- If `fullscreen` is `true`, the engine adapt the canvas scaling to take advantage of the full size available on the window. Else, the canvas size is fixed to `width` and `height` values.
- `node` is the ID of the DOM element where the engine draw the canvas.
- If `antiAliasing` is `true`, the engine will smooth pixels. The `false` value used for pixel art assets.

---
# Functions definition

## `getCanvas()`

Get the canvas wherever you need it to interact with it.

**Return:** *[HTMLCanvasElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLCanvasElement)*

---
## `getContext()`

Get the canvas drawing context.

**Return:** *[CanvasRenderingContext2D](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D)*

---
## `getCanvasPosition()`

Get the canvas absolute position in the website.

**Return:** `{ x: number, y: number }` where `x` is the left position in pixels and `y`is the top position in pixels.

---
## `setFullScreen()`

Draw the game in fullscreen.

**Return:** *Void*

---
# Attributes definition

## `canvas`

This is the same value that is returned by [`getCanvas()`](#getCanvas).

**Type:** *[HTMLCanvasElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLCanvasElement)*

---
## `context`

This is the same value that is returned by [`getContext()`](#getContext).

**Type:** *[CanvasRenderingContext2D](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D)*

---
## `gameScale`

This is the scalling that the engine automatically applied to your game if you enable `fullscreen` on the `/src/config.json` file.

**Type:** *[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)*


---
## `WIDTH`

This is the width size of the game canvas base resolution. It does not include the [automatic game scale](#gameScale).

**Type:** *[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)*


---
## `HEIGHT`

This is the height size of the game canvas base resolution. It does not include the [automatic game scale](#gameScale).

**Type:** *[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)*