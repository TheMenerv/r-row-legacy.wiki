**/!\\ WARNING: BREAKING CHANGE /!\\**
- 1.2.x

# Functions definition

## `createButton(name, x, y, text)`

Create a button.

**Arguments:**
- `name` *[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)* The button's name.
- `x` *[number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)* The left position of the button in pixels.
- `y` *[number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)* The top position of the button in pixels.
- `text?` *[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)* The text to write on the button.

**Return:** *Void*

---
## `destroyAllButtons()`

Destroy all buttons that were previously created.

**Return:** *Void*

---
## `destroyButton(button)`

Destroy given button.

**Arguments:**
- `button` *[Button](#Button)*

**Return:** *Void*

---
## `drawButton(ctx, button)`

Draw the given button.

**Arguments:**
- `ctx` *[CanvasRenderingContext2D](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D)* The canvas context.
- `button` *[Button](#Button)* The button to draw.

**Return:** *Void*

---
## `getAllButtons()`

Get all buttons that previously created.

**Return:** *Record<string, [Button](#Button)>*

---
## `getButton(name)`

Get the named button.

**Arguments:**
- `name` *[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)* The name of the button.

**Return:** *[Button](#Button)*

---
#Types definition

## Button

Button extends [Clickable](Clickable#Clickable)

```typescript
{
  text: string;
  color: {
    normal: string;
    hovered: string;
    pressed: string;
    disabled: string;
  };
  image: {
    normal: Sprite;
    hovered: Sprite;
    pressed: Sprite;
    disabled: Sprite;
  };
  textColor: { normal: string; disabled: string };
  font: string;
}
```

- `text` is the text to write on the button.
- `color` is the color for each state for the button.
- `image` is the image for each state for the button.
- `textColor` is the color of the text.
- `font` is the font name that used to write text.

Only define `color` OR `image`. If both are defined, the image will be prioritized.