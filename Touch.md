The engine provide a simple but powerful touch managment system.

---
# Functions definition

## `getTouch(clicDelay?)`

Get the touch object.

**Arguments:**
- `clicDelay` *[number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)* The delay in second to detect a clic (default is 0.3)

**Return:** *[Touch](#Touch)*

---
## `isTouchScreen()`

To know if player have touch screen.

**Return:** *[Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)* `true` if player have touch screen

---
## `touchRecCollide(x, y, width, height)`

Check if touch collide with a rectangle object given in parameter.

**Arguments**:
- `x` *number* Left position of the rectangle.
- `y` *number* Top position of the rectangle.
- `width`: *number* Width size of the rectangle.
- `height`: *number* Height size of the rectangle.

**Return:** [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) `true` if the touch collide with the rectangle.

---
# Types definition

## `Touch`

```typescript
{
  position: { x: number; y: number };
  state: 'start' | 'move' | 'end' | 'cancel' | null;
  isDown: boolean;
  isUp: boolean;
  isClic: boolean;
}
```
- `position` is an object that contain `x` and `y` attribute that represent the position of the touch in canvas in pixel.
- `state` is a touch state.
- `isDown` is `true` if touch is down.
- `isUp` is `true` if touch is up.
- `isClic` is `true` if touch is clicked.