The Engine provide a stages system.

Stages are like scenes on cinema. Each scene can be used to seperate each level/menu on independant structures.


## Stage creation

Although no structure is imposed for writing your stages, we recommand to create a `stages` folder in `/src/scripts/`.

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

The `load` function is the first function to be executed by engine on loading stage. Your initialisation code for stage must be placed in.

The `update` function is executed by engine each frame if the stage is loaded. The `dt` (delta time) represents the time (in ms) elapsed since the previous frame. Your code to update the stage state must be placed in.

The `draw` function is exectued by engine each frame after the ùpdate` function. The `ctx` (game context) represents the draw context you can use for your draw code.

The `drawUI` function is the same as the `draw` function, but `drawUI` is executed after `draw` and all elements drawn there will be drawn above the `draw` function.

The `clean`function is executed by engine when exit this stage. This function must be use to clean memory used by the stage.

## Stage regsitration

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