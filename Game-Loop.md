# Diagram

![gameloop](https://user-images.githubusercontent.com/29679289/161420982-718635e6-50c9-4683-a4ca-1d60d3e32c75.png)

Everything starts from the `/src/script/index.ts` file. *([See more information](Get-Started))*
1. The engine calls the `load` function to initialize loading assets in browser memory.
2. After that, it will call the `main` function that goes initialise game state and calls `startGameLoop` function to run the game loop.
3. The engine will run `update` code to update game state each frame.
4. Then, it will run `draw` code to draw the game elements each frame.
5. Next, it will run `drawUI` code to draw the UI layer above the previous drawn elements.
6. The engine repeat the loop from step 3 until the end of the game.

---
# Function definition

## `startGameLoop()`

Start the game loop.

*Return:* **Void**

---
## `addUpdatableToGameLoop(updatable)`

Add your function to the update step on the game loop.

**Arguments:**
- `updatable`: *Updatable* See [Updatable type](#Updatable)

**Return:** *Void*

---
## `removeUpdatableToGameLoop(updatable)`

Remove your function to the update step on the game loop.

**Arguments:**
- `updatable`: *Updatable* See [Updatable type](#Updatable)

**Return:** *Void*

---
## `addDrawableToGameLoop(drawable)`

Add your function to the draw step on the game loop.

**Arguments:**
- `drawable`: *Drawable* See [Drawable type](#Drawable)

**Return:** *Void*

---
## `removeDrawableToGameLoop(drawable)`

Remove your function to the draw step on the game loop.

**Arguments:**
- `drawable`: *Drawable* See [Drawable type](#Drawable)

**Return:** *Void*

---
## `addUIDrawableToGameLoop(drawable)`

Add your function to the drawUI step on the game loop.

**Arguments:**
- `drawable`: *Drawable* See [Drawable type](#Drawable)

**Return:** *Void*

---
## `removeUIDrawableToGameLoop(drawable)`

Remove your function to the drawUI step on the game loop.

**Arguments:**
- `drawable`: *Drawable* See [Drawable type](#Drawable)

**Return:** *Void*

---
# Attributes definition

## `dt`

This is the elapsed time since the previous frame in milliseconds

**Type:** [Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)

---
# Types definition

## `Updatable`

```typescript
{
  update: (dt: number) => void;
  order: number;
}
```

- `update` is the function that will be run each frame on update step of game loop.
- `order` is a number to prioritize the execution of the updates function. A smaller order will be executed first.

---
## `Drawable`

```typescript
{
  draw: (ctx: CanvasRenderingContext2D) => void;
  order: number;
}
```

- `draw` is the function that will be run each frame on draw step of game loop.
- `order` is a number to prioritize the execution of the draw function. A smaller order will be draw first.