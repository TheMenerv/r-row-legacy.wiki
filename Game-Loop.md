# Diagram

![gameloop](https://user-images.githubusercontent.com/29679289/161420982-718635e6-50c9-4683-a4ca-1d60d3e32c75.png)

Everything starts from the `/src/script/index.ts` file. *([See more information](Get-Started))*
1. The engine calls the `load` function to initialize loading assets in browser memory.
2. After, he calls the `main` function that goes initialise game state and calls `startGameLoop` function to run the game loop.
3. The engine will run `update` code to update game state each frame.
4. After, he run `draw` code to draw the game elements each frame.
5. And he run `drawUI` code to draw the UI layer above the previous drawn elements.
6. The engine repeat the loop from step 3 until the end of the game.

---
# Function definition

## `startGameLoop()`

Start the game loop.

*Return:* **Void**

---
## `addUpdatableToGameLoop(updatable)`

---
# Types definition

## `Updatable`

```typescript
{
  update: (dt: number) => void;
  order: number;
}
```

- `update` is the function will be run each frame on update step of game loop.
- `order` is a number to prioritize the execution of the updates function. An smaller order will be executed first.

---
## `Drawable`

```typescript
{
  draw: (ctx: CanvasRenderingContext2D) => void;
  order: number;
}
```

- `draw` is the function will be run each frame on draw step of game loop.
- `order` is a number to prioritize the execution of the draw function. An smaller order will be draw first.