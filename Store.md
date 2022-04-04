The Store is a container that stores all assets.

# Usage

First, load assets from files make Assets array:
```typescript
import myImage from "./images/image.png"
import mySound from "./sounds/sound.wav"
import myFont from "./fonts/font.ttf"

const images = [
  { name: "carImage", url: myImage },
];

const sounds = [
  { name: "carImage", url: mySound },
];

const fonts = [
  { name: "Roboto", url: myFont },
];
```

Now the engine can load all assets:
```typescript
await loadAssets(images, sounds, fonts);
```

---
# Functions defninition

## `getStore()`

Get the store object.

**Return:** *[Store](#Store)* Store object

---
## `loadAssets(images, sounds, fonts)`

Load all assets on the browser.

**Arguments**:
- `images` *Asset[]* Array of asset objects that contain images
- `sounds` *Asset[]* Array of asset objects that contain sounds
- `fonts` *Asset[]* Array of asset objects that contain fonts

**Return:** *Promise<null>*

---
# Types definition

## Asset

```typescript
{
  name: string;
  url: string;
}
```

---
## Store

```typescript
{
  images: Record<string, HTMLImageElement>;
  sounds: Record<string, HTMLAudioElement>;
}
```