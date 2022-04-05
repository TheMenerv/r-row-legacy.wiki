The engine provide a primitive.

# Vector2

Vector2 is a data structure that contain two number value.

```typescript
{
  x: number,
  y: number
}
```

---
# Rounded Rectangle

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