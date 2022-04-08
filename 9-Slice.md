9-Slice is a 2D image resizing technique to proportionally scale an image by splitting it in a grid of nine parts.

![9Slice](https://user-images.githubusercontent.com/29679289/162455803-2ef8d844-3c07-4290-a83c-d8b3ca6415af.png)

---
# Functions defintion

## `createNineSlice(x, y, width, height, x1, x2, y1, y2, image)`

Create a 9-Slice element.

**Arguments:**
- `x` *[number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)* The left position in pixels.
- `y` *[number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)* The top position in pixels.
- `width` *[number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)* The desired width in pixels.
- `heiht` *[number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)* The desired height in pixels.
- `x1` *[number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)* The left side width in pixels.
- `x2` *[number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)* The right side width in pixels.
- `y1` *[number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)* The top side height in pixels.
- `y2` *[number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)* The bottom side height in pixels.
- `image` *string* Image name in the store.

**Return:** *[NineSlice](#NineSlice)*

---
## `drawNineSlice(ctx, nineSlice)`

Draw a 9-Slice element.

**Arguments:**
- `ctx` *[CanvasRenderingContext2D](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D)* Draw context.
- `nineSlice` *[NineSlice](#NineSlice)* 9-Slice element.

**Return:** *Void*

---
# Types definition

## NineSlice

```typescript
{
  position: { x: number; y: number };
  size: { width: number; height: number };
  x1: number;
  x2: number;
  y1: number;
  y2: number;
  alpha: number;
  image: HTMLImageElement;
  scale: { x: number; y: number };
}

- `position` is the draw position in pixels of the 9-Slice element.
- `x1`, `x2`, `y1` and `y2` are the left and right width and the top and bottom height side in pixels.
- `alpha` is the transparency value (`1` is fully visible ans `0` is totaly invisible).
- `image` is the image name in the store used by the 9-Slice element.
- `scale` is the scalling values.
```