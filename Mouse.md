The engine provide a simple but powered mouse managment system.

---
# Functions definition

## `getMouse()`

Get the mouse object.

**Return:** *[Mouse](#Mouse)*

---
## `mouseRecCollision(x: number, y: number, width: number, height: number)`

Check if mouse collide with a rectangle object given in parameter.

**Arguments**:
- `x` *number* Left position of the rectangle.
- `y` *number* Top position of the rectangle.
- `width`: *number* Width size of the rectangle.
- `height`: *number* Height size of the rectangle.

**Return:** [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) `true`if the mouse collide with the rectangle.

---
## `setCursor(image: string, offset: { x: number, y: number } | number)`

Apply a sprite for the mouse cursor.

**Arguments:**
- `image` *string* The name of the loaded sprite *(See [Sprite](Sprite) for more information)*
- `offset` *{ x: number, y: number } | number* Add offset for adjust the position of the cursor image. A *number* will apply a same value to `x` and `y` offset.

---
# Types definition

## `Mouse`

```typescript
{
  position: { x: number; y: number };
  _state: Record<string, "up" | "down">;
  state: Record<string, "up" | "new_up" | "down" | "new_down">;
  button: Record<string, boolean>;
}
```
- `position` is an object that contain `x` and `y` attribute that represent the position of the mouse in canvas in pixel.
- `_state` is a private field, don't use it.
- `state` is a collection of mouse button *(left, right and middle)* with state `up` for button up, `down` for button down, `new_down` for button just pressed at this frame and `new_up` for button just released at this frame.
- `button` is a collection of mouse button *(left, right and middle)* where is `true` if the button is pressed.