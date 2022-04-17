The engine provide a simple but powerful keyboard managment system.

---
# Usage

In this example, if the player press F11 key, the game switches to full screen:
```typescript
import { getKeyboard, setFullScreen } from "./r-row";

const KB = getKeyboard();
if (KB.state["F11"] === "new_down") {
  setFullScreen();
}
```

---
# Funtions definition

## `getKeyboard()`

Get the keyboard object.

**Return:** *[Keyboard](#Keyboard)*

---
# Types definition

## `Keyboard`

```typescript
{
  _state: Record<string, "up" | "down">;
  state: Record<string, "up" | "new_up" | "down" | "new_down">;
  keyDown: Record<string, boolean>;
  keyUp: Record<string, boolean>;
}
```
- `_state` is a private field, don't use it.
- `state` is a collection of keys with state `up` for key up, `down` for key down, `new_down` for key just pressed at this frame and `new_up` for key just released at this frame.
- `keyDown` is a collection of keys and for each key, is `true` if the key is pressed.
- `keyUp` is a collection of keys and for each key, is `true` if the key is not pressed.