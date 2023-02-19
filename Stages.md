The Engine provide stages system.

Stages are like scenes on cinema. Each scene can be used to seperate each level/menu on independant structures.

**/!\\ WARNING: BREAKING CHANGE /!\\**
- 1.2.6

---
# Usage

## Stage creation

Although no structure is imposed to write your stages, we recommand to create a `stages` folder in `/src/scripts/`.

Now, we will create a demo stage:

1. Create a `index.ts` file into `/src/scripts/stages/`.
2. Edit this file and copy this code:
```typescript
export * as DemoStage from "./demo";
```
3. Create a `demo` folder into `/src/scripts/stages/`.
4. Create a `index.ts` file into `demo` folder.
5. This file will export the `getStage` function outside the stage.
6. Edit `demo/index.ts`file and copy this code:
```typescript
export { getStage } from "./demo";
```
7. Create a `demo.ts` file in `demo` folder. It will be the main file of the demo stage.
8. Edit `demo/demo.ts` file and copy this code:
```typescript
const load = () => {
  // Your init code here...
}

const update = (dt: number) => {
  // Your update code here...
};

const draw = (ctx: CanvasRenderingContext2D) => {
  // Your draw code here...
};

const drawUI = (ctx: CanvasRenderingContext2D) => {
  // Your draw UI code here...
};

const clean = () => {
  // Your clean code here
};

export const getStage = () => {
  return { load, update, draw, drawUI, clean };
}
```
*See the [Stage type defintion](#Stage).*

---
## Stage registration

Edit the `/src/scripts/index.ts` file.

First you must import the function to add stage from the engine:
```typescript
import { addStage } from "./r-row";
```

Now import your demo stage:
```typescript
impport { DemoStage } from "./stages";
```

Register stage
Insert this code in the `/src/scripts/index.ts` file:
```typescript
addStage("demo", DemoStage.getStage());
```

Now you can use the demo stage nammed `demo`.

---
## Stage switching

Switch between your stages.

First, import the function to switch between stages from engine:
```typescript
import { switchStage } from "./r-row";
```

Now you can switch on the `demo` stage:
```typescript
switchStage("demo");
```

*Note: you can switch stage from other stage or from void if you start your game and you don't have a previous loaded stage.*

---
# Functions definition

## `addStage(name, stage)`

Register a stage.

**Arguments:**
- `name`: *string*
  Define the stage's name.
- `stage`: *function that return a stage type*
  See [stage type definition](#Stage)

**Return:** *Void*

---
## `switchStage(name, params?)`

Switch to the stage.

Arguments:
- `name`: *string*
  The stage's name to be loaded.
- `params?`: *any*
  The facultative parameters to transfer data from previous stage to the next stage.

**Return:** *Void*

---
## `popStage(name)`

Switch to the previous stage.

Arguments:
- `data?`: *any*
  The facultative data to transfer from previous stage to the new stage.

**Return:** *Void*

---
# Types definition

## Stage

```typescript
{
  load: (data?: any) => void;
  update: (dt: number) => void;
  draw: (ctx: CanvasRenderingContext2D) => void;
  drawUI: (ctx: CanvasRenderingContext2D) => void;
  clean: () => void;
}
```

The `load` function is the first function to be executed on loading stage. It is used for stage initialisation. It can receive data from previous stage with the `data` parameter.

The `update` function is executed by engine each frame if the stage is loaded. The `dt` (delta time) represents the time (in ms) elapsed since the previous frame. It contain the code to update the stage state.

The `draw` function is executed by engine each frame after the `update` function. The `ctx` (game context) represents the draw context that is used for draw on canvas.

The `drawUI` function is the same as the `draw` function, but `drawUI` is executed after `draw` and all elements drawn there will be drawn above the `draw` function.

The `clean`function is executed by the engine when exiting the stage. This function is used to clean memory before leaving the stage.