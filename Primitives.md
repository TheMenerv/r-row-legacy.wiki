The engine provide a primitive.

# Functions definition

## Circle

Draw a circle.

```typescript
drawCirclePoint(
  ctx: CanvasRenderingContext2D,
  x: number,
  y: number,
  radius: number
)
```

**Arguments:**
- `ctx` *[CanvasRenderingContext2D](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D)* The draw context
- `x` *[number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)* The left position in pixel of the circle center point
- `y` *[number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)* The top position in pixel of the circle center point
- `r` *[number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)* The radius in pixel of the circle

**Return:** *Void*

**OR**

```typescript
drawCirclePoint(
  ctx: CanvasRenderingContext2D,
  v: Vector2,
  radius: number
)
```

**Arguments:**
- `ctx` *[CanvasRenderingContext2D](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D)* The draw context
- `v` *[Vector2](#Vector2)* The vector position in pixel of the circle center point
- `r` *[number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)* The radius in pixel of the circle

**Return:** *Void*

---
## Line

Draw a line.

```typescript
drawLinePoint(
  ctx: CanvasRenderingContext2D,
  x1: number,
  y1: number,
  x2: number,
  y2: number
)
```

**Arguments:**
- `ctx` *[CanvasRenderingContext2D](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D)* The draw context
- `x1` *[number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)* The left position in pixel of point A
- `y1` *[number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)* The top position in pixel of point A
- `x2` *[number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)* The left position in pixel of point B
- `y2` *[number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)* The top position in pixel of point B

**Return:** *Void*

**OR**

```typescript
drawLineVector(
  ctx: CanvasRenderingContext2D,
  v1: Vector2,
  v2: Vector2
)
```

**Arguments:**
- `ctx` *[CanvasRenderingContext2D](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D)* The draw context
- `v1` *[Vector2](#Vector2)* The Vector2 position in pixel of point A
- `v2` *[Vector2](#Vector2)* The Vector2 position in pixel of point B

**Return:** *Void*

---
## Rounded Rectangle

Draw a rounded rectangle.

```typescript
drawRoundedRect(
  ctx: CanvasRenderingContext2D,
  x: number,
  y: number,
  width: number,
  height: number,
  fill: string = null,
  radius: number = 5,
  stroke: string = "",
  lineWidth: number = 1
)
```

**Arguments:**
- `ctx` *[CanvasRenderingContext2D](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D)* The draw context
- `x` *[number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)* The left position in pixel
- `y` *[number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)* The top position in pixel
- `width` *[number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)* The width size in pixel
- `height` *[number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)* The height size in pixel
- `fill` *[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)* (default is `null`) The fill color
- `radius` *[number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)* (default is `5`) The rounded radius in pixel
- `stroke` *[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)* (default is empty string) Thestroke color
- `lineWidth` *[number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)* (default is `1`) The line width in pixel

**Return:** *Void*

---

# Types definition

## Vector2

Vector2 is a data structure that contain two number value.

```typescript
{
  x: number,
  y: number
}
```