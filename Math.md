# Functions definition

## `distancePoint(x1, y1, x2, y2)`

Calculate distance between two point

```typescript
distancePoint(
  x1: number,
  y1: number,
  x2: number,
  y2: number
)
```

**Arguments:**
- `x1` *[number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)* The left position in pixel of point A
- `y1` *[number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)* The top position in pixel of point A
- `x2` *[number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)* The left position in pixel of point B
- `y2` *[number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)* The top position in pixel of point B

**Return:** *[number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)* Distance between given points.

---
## `distanceVector2(v1, v2)`

Calculate distance between two point

```typescript
distanceVector2(
  v1: Vector2,
  v2: Vector2,
)
```

**Arguments:**
- `v1` *[Vector2](#Vector2)* The Vector2 position in pixel of point A
- `v2` *[Vector2](#Vector2)* The Vector2 position in pixel of point B

**Return:** *[number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)* Distance between given points.

---
## `normalizeVector2(v)`

Normalize given vector.

```typescript
normalizeVector2(v: Vector2)
```

**Arguments:**
- `v` *[Vector2](#Vector2)* The Vector2

**Return:** *[Vector2](#Vector2)* Normalized Vector2

---
## `radian(a)`

Convert degree angle into radian angle.

```typescript
radian(angle: number)
```

**Arguments:**
- `a` *[number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)* Angle to convert in degree

**Return:** *[number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)* Angle in radian