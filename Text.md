The engine provides you with a drawText function which allows you to draw text in a custom way.

# `drawText(ctx, text, x, y, color?, position?, font?, strokeColor?: string, strokeWidth?: number)`

Draw text in a custom way.

**Arguments:**
- `ctx` *[CanvasRenderingContext2D](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D)*
- `text` *[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)*
- `x` *[number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)* The left position of the text in pixels.
- `y` *[number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)* The top position of the text in pixels.
- `color` *[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)* Text color.
- `position` *"right" | "center" | "left"* Horizontal text alignment (`center` by default)
- `font` *{ name: string, size: string }* Name and size of the font. (Size in css style like `1em`, `10px`, etc...)
- `strokeColor` *[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)* Text stroke color.
- `strokeSize` *[number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)* Text stroke size.

**Return:** *Void*