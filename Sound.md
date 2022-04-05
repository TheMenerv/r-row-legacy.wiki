To load sounds, read the [Store](Store) manual.

---
# Functions definition

## `destroyAllSounds()`

Remove all sounds in memory. The removed sounds must be reloaded to be played.

**Return:** *Void*

---
## `destroySound(sound)`

Remove given sound in memory. This sound cannot be playing before reload it.

**Arguments:**
- `sound` *[Sound](#Sound)*

**Return:** *Void*

---
## `pauseAllSounds()`

Stop all playing sounds __with__ maintaining the time position of the playback.

**Return:** *Void*

---
## `pauseSound(sound)`

Stop the given sound __with__ maintaining the time position of the playback.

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

- `name` is the name of sound. It will be used to locate sound in store.
- `sound` is the loaded sound object.
- `state` indicate the sound state.