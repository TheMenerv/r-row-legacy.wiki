To load sounds, read the [Store](Store) manual.

---
# Functions definition

## `createSound(name, sound, looped)`

Create a sound.

**Arguments:**
- `name` *string* The name of the sound.
- `sound` *string* The name of the loaded sound in the store.
- `looped` *boolean* Loop the sound if `true` (`false` by default).

**Return:** [Sound](#Sound)

---
## `getSound(sound)`

Get the sound by his name or undefined if the sound doesn't exist.

**Return:** [Sound](#Sound)

---
## `destroyAllSounds()`

Remove all sounds in memory. The removed sounds must be reloaded to be played.

**Return:** *Void*

---
## `destroySound(sound)`

Remove given sound in memory. This sound cannot be played before reload it.

**Arguments:**
- `sound` *[Sound](#Sound)*

**Return:** *Void*

---
## `pauseAllSounds()`

Stop all playing sounds __while__ maintaining the time position of the playback.

**Return:** *Void*

---
## `pauseSound(sound)`

Stop the given sound __while__ maintaining the time position of the playback.

**Arguments:**
- `sound` *[Sound](#Sound)*

**Return:** *Void*

---
## `playSound(sound)`

Play the given sound.

**Arguments:**
- `sound` *[Sound](#Sound)*

**Return:** *Void*

---
## `setVolume(sound, volume)`

Adjust the sound's volume.

**Arguments:**
- `sound` *[Sound](#Sound)*
- `volume` *[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)* `0` is sound off, `1` is full volume.

---
## `stopAllSounds()`

Stop all playing sounds __without__ maintaining the time position of the playback.

**Return:** *Void*

---
## `stopSound(sound)`

Stop the given sound __without__ maintaining the time position of the playback.

**Arguments:**
- `sound` *[Sound](#Sound)*

**Return:** *Void*

---
# Types definition

## Sound

```typescript
{
  name: string;
  sound: HTMLAudioElement;
  state: "playing" | "paused" | "stopped";
}
```

- `name` is the sound name. It will be used to locate sound in store.
- `sound` is the loaded sound object.
- `state` indicate the sound state.