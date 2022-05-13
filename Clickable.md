Clicakble is an object to be attached on a game object. It will add it to a clickable functionnality like a button.

**/!\\ WARNING: BREAKING CHANGE /!\\**
- 1.2.x

---
# Functions definition

## `createClickable(name, x, y, width, height)`

Create a clickable.

**Arguments:**
- `name` *[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)* The clickable's name.
- `x` *[number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)* The left position of the clickable in pixels.
- `y` *[number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)* The top position of the clickable in pixels.
- `width` *[number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)* The width size of the clickable in pixels.
- `height` *[number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)* The height size of the clickable in pixels.

**Return:** *[Clickable](#Clickable)*

---
## `destroyAllClickables()`

Destroy all clickable objects that were previously created.

**Returns:** *Void*

---
## `destroyClickable(clickable)`

Destroy given clickable.

**Arguments:**
- `clickable` *[Clickable](#Clickable)*

**Return:** *Void*

---
## `getAllClickables()`

Get all clickable previously created.

**Return:** *Record<string, [Clickable](#Clickable)>*

---
## `getClickable(name)`

Get the named clickable.

**Arguments:**
- `name` [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) The name of the desired clickable.

**Return:** *[Clickable](#Clickable)*

---
# Types definition

## Clickable

```typescript
{
  name: string;
  clicked: boolean;
  pressed: boolean;
  released: boolean;
  hovered: boolean;
  state: "normal" | "disabled" | "hovered" | "pressed";
  x: number;
  y: number;
  width: number;
  height: number;
}
```

- `name` is the name of the clickable item.
- `clicked` is `true` if clickable is clicked.
- `pressed` is `true` if clickable is pressed.
- `released` is `true` if clickable is released.
- `hovered` is `true` if clickable is hovered.
- `state` is the state of the clickable.
- `x` and `y` are the left and top position of the clickable in pixels.
- `width` and `height` are the size of the clickable.