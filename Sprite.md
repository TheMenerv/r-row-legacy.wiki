To load image, read the [Store](Store) manual.

---
# Functions definitions

---
# Types definition

## Sprite

```typescriot
{
  image: HTMLImageElement;
  position: Vector2;
  scale: Vector2;
  vFlipped: boolean;
  hFlipped: boolean;
  width: number;
  height: number;
}
```

- `image` is the loaded image.
- `position` is a [Vector2](Primitives#Vector2) type position (`x` is the left position in pixel and `y` is the top position in pixel).
- `scale` is a [Vector2](Primitives#Vector2) type value for the image scalling (`x` is the width scale and `y` is the height scale).
- `vFlipped` will flip vertically the image if is `true`.
- `hFlipped` will flip horizontally the image if is `true`.
- `width` is the width size of image in pixel.
- `height` is the height size of image in pixel.