# Functions definition

## `createSpriteSheet(image, animations, frame)`

Create a Sprite Sheet object.

**Arguments:**
- `image` *string* The image name in the store.
- `animations` *Record<string, animation>* The list of animations.
- `frame` *{ width: number, height: number }* The `width` and the `height` size of the sub-sprite in pixel.

**Return:** *Void*

---
## `drawSpriteSheet(ctx, spriteSheet)`

Draw the given sprite sheet.

**Arguments:**
- `ctx` *[CanvasRenderingContext2D](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D)* The draw context.
- `spriteSheet` *[SpriteSheet](#SpriteSheet)* The sprite sheet to be drawn.

**Return:** *Void*

---
## `setAnimation(spriteSheet, animation)`

Change the current animation of the sprite sheet.

**Arguments:**
- `spriteSheet` *[SpriteSheet](#SpriteSheet)* The sprite sheet affected.
- `animation` *string* The name of the animation will be played.

**Return:** *Void*

---
## `updateSpriteSheet(dt, spriteSheet)`

Update the given sprite sheet state.

**Arguments:**
- `dt` *number* The delta time provided by the engine.
- `spriteSheet` *[SpriteSheet](#SpriteSheet)* The sprite sheet to update.

**Return:** *Void*

---
# Types definition

## Animation

```typescript
{
  name: string;
  loop: boolean;
  end: boolean;
  speed: number;
  frames: number[];
}
```
- `name` *string* The animation name.
- `loop` *boolean* `true` if the animation must be loop.
- `end` *boolean* `true`if the animation is ended.
- `speed` *number* The animation speed in frame per second.
- `frames` *Array<number>* List of the frames is in animation.

---
## SpriteSheet

**SpriteSheet extends from [Sprite](Sprite#Sprite)**

```typescript
{
  animations: Record<string, Animation>;
  currentAnimation: Animation;
  currentFrame: number;
  timerAnimation: number;
  animationFinished: boolean;
  frame: { width: number; height: number };
}
```
- `animations` *Record<string, Animation>* Contain all animation that have the sprite sheet.
- `currentAnimation`: *Animation* The current animation is playing.
- `currentFrame`: *number* The number of the curent frame that is drawn.
- `timerAnimation`: *number* The timer used by the engine to update the animation frame.
- `animationFinished` *boolean* `true` if the animation is finished.
- `frame` *{ width: number, height: number }* The `width` and `height` size of the frame in pixel.