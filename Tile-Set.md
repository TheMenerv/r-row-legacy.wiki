# Functions definition

## `createTileSet(image, frameWidth, frameHeight, scale)`

Create a Sprite Sheet object.

**Arguments:**
- `image` *string* The image name in the store.
- `frameWidth` *number* The width size of tile in pixels.
- `frameHeight` *number* The height size of tile in pixels.
- `scale` *{ x: number, y: number }* The `x` and the `y` scale applied to the drawing tile.

**Return:** *[TileSet](#TileSet)*

---
## `drawTile(ctx, tileSet, ID, x, y)`

Draw the given tile.

**Arguments:**
- `ctx` *[CanvasRenderingContext2D](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D)* The draw context.
- `tileSet` *[TileSet](#TileSet)* The tile set to be drawn.
- `ID` *number* The ID of the tile to be drawn (begin from 0).
- `x` *number* The horizontal coordinate to draw.
- `y` *number* The vertical coordinate to draw.

**Return:** *Void*

---
# Types definition

## TileSet

```typescript
{
  image: HTMLImageElement;
  position: { x: number; y: number };
  scale: { x: number; y: number };
  tileSetWidth: number;
  tileSetHeight: number;
  frameWidth: number;
  frameHeight: number;
}
```

- `image` *HTMLImageElement* The tile set image.
- `position`: *{ x: number, y: number }* The horizontal and vertical coordinates to draw.
- `scale`: *{ x: number, y: number }* The horizontal and vertical scale value.
- `tileSetWidth`: *number* The width size of the tile set in pixels.
- `tileSetHeight` *number* The height size of the tile set in pixels.
- `frameWidth` *number* The width size of the tiles in pixels.
- `frameHeight` *number* The height size of the tiles in pixels.