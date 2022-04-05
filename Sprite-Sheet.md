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

SpriteSheet extends from [Sprite](Sprite#Sprite)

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