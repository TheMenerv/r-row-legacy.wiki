The engine use a random generator with seed capabilities.

It is using a [random-seed](https://github.com/skratchdot/random-seed) module.

---
# Functions definition

## `random(seed)`

Generate a random number with given seed.

**Arguments:**
- `seed` *[Seed](#Seed)* Seed used for generation

**Return:** [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) The generated number

---
## `randomRange(seed, min, max)`

Generate a random number between min and max value. Max value is included.

**Arguments:**
- `seed` *[Seed](#Seed)* Seed used for generation
- `min` *[number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)* The minimal value
- `max` *[number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)* The maximal value

**Return:** [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) The generated number

---
# Types definition

## Seed

```typescript
string | null
```