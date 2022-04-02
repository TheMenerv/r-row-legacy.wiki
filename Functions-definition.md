## Stages functions

### `addStage(name, stage)`

Arguments:
- `name`: *string*
  Define the stage's name.
- `stage`:
```typescript
function() {
  return {
    load: function(): void {},
    update: function(dt: number): void {},
    draw: function(ctx: CanvasRenderingContext2D): void {},
    drawUI: function(ctx: CanvasRenderingContext2D): void {},
    clean: function(): void {},
  };
}
```
  The content of the stage with the 4 main functions `load`, `update`, `draw`, `drawUI` and `clean`.

