---
title: scenes
description: "Screen. A scene as a declaration: bundle, bundles(state), layers, projections, music. A node names its scene."
section: Plugins
order: 29
---

## What it does

`scenes` mounts what the screen shows. A scene is data: its bundle, more bundles read from the
committed state, its layers, its projections and its music. A node names the scene it is shown on,
and the runner switches through `flow.onEnter` before the node runs.

| Set | Tier | Builds on | Emits |
|---|---|---|---|
| screen, in `screen` | Standard | `flow`, `world`, `assets` | `scenes:changed` |

**A live switch.** The bundles the next scene names are warmed first, so its first frame uploads
none of them. With a drawing renderer the next scene is then built aside, over the next frames,
within `buildMs` of each frame, and swapped in one frame. Until the swap `current()` answers the
old scene, nothing of the new one is drawn or hit, and the gate stays closed. So the first tap lands
on a complete scene. A fast walk, a world that is not live and a headless app mount in one block.

**The leave look.** Over the scene being left, a live switch shows a veil, and a loader once the
switch is not done `afterMs` after its start. The loader is the engine's ring, a game texture, or a
projection the scene declares. A scene's `leave` is merged over the config field by field; `false`
turns a part or the whole off. `loader.holdMs` is a floor: the swap waits that long. The scene being
entered may set the colour and alpha of the veil with `enter.cover`. `leave` may be a function of the switch,
`sw => ...` with `{ from, to }`: what it returns stands for the static value, and `undefined` leaves
the config's look.

**A transition.** With `leave.transition` or `enter.transition` the last frame of the old scene, veil
and loader included, is drawn over the new one from the swap and goes in `ms`. The new scene takes taps
from the swap on. The entered scene's transition wins, then the one of the scene being left, then the
config's; `false` of the scene being left is final. Each level replaces the one below whole.

| `kind` | The old picture | Own fields and defaults | Needs in `filters` |
|---|---|---|---|
| `fade` | Fades out | | |
| `slide` | Slides off the screen | `to: "left"`, or `"right"`, `"up"`, `"down"` | |
| `wipe` | Is swept away by an edge | `angle: 0`, `soft: 0.04` | `RevealLine` |
| `iris` | Closes into a point | `x: 0.5`, `y: 0.5`, `soft: 0.05` | `RevealRound` |
| `dissolve` | Is eaten by noise, with a rim | `scale: 8`, `edge: 0.08`, `edgeColor: 0xffffff` | `Dissolve` |

Every kind takes `ms` (`400`, at most 5000), `ease` (`"inOut"`) and `reduced` (`"cut"`, or `"keep"` to
play it under reduced motion). A kind whose filter no feature lists plays as `fade`, and a dev build
says which one to list. Transitions need WebGPU; elsewhere, in fast mode and headless the switch cuts.

A rest node with no `scene` keeps the mounted scene. A restore into it does too.

## Config

`pluginConfigs.scenes`.

| Option | Type | Default | Description |
|---|---|---|---|
| `buildMs` | `number \| "auto"` | `"auto"` | Milliseconds per frame the next scene's build may take. `"auto"`: two thirds of the frame interval. `0` throws. |
| `leave` | `Scenes.SceneLeave \| false` | `{ cover: { color: 0x000000, alpha: 0.45, inMs: 50, outMs: 150 }, loader: { afterMs: 400 } }` | What a live switch shows over the scene being left. |

## API

Mounted at `app.scenes`, reachable with `ctx.require(scenesPlugin)`.

| Method | Signature | Description |
|---|---|---|
| `current` | `() => string \| undefined` | The id of the mounted scene. |
| `expect` | `(id: string) => void` | Names the scene the next node without its own `scene` mounts. The restore door calls it. An unknown id throws. |

`defineScene(id, spec)` is the helper. Its spec: `bundle`, `bundles?: (state) => BundleKey[]`,
`layers`, `projections`, `music?`, `leave?` (a value, `false` or a function of the switch), `enter?`. The `defineScene` of `defineGame` checks
the keys against the game's assets and bundles.

## Events

### Emits

| Event | Payload | When |
|---|---|---|
| `scenes:changed` | `{ from: string \| undefined; to: string; music: string \| undefined }` | The scene switched, at the swap. `audio` plays the scene's `music` on it. |

### Listens to

The `onEnter` stages of `flow`: `"begin"` for the veil, `"scene"` for the switch.

## Example

```ts file="board.ts" check
import { createApp, defineFeature, defineGame, RevealLine, RevealRound, screen, type } from "@moku-labs/game";

type Player = { items: { id: string }[] };

const { defineNode, defineScene, projection } = defineGame<{
  player: Player;
  session: { episode: string };
  assets: string;
  strings: Record<string, unknown>;
}>();

const boardItems = projection({
  name: "board.items",
  layer: "items",
  from: player => player.items,
  key: item => item.id,
  view: () => []
});

export const boardScene = defineScene("board", {
  bundle: "board",
  layers: { cells: {}, items: { sort: "y" } },
  projections: [boardItems],
  music: "board.theme",
  leave: { transition: { kind: "wipe", angle: Math.PI } }
});

// A scene whose art depends on the session: mounted once "location" and the episode are in.
export const wardScene = defineScene("ward", {
  bundle: "location",
  bundles: ({ session }) => [session.episode],
  layers: { room: {} },
  projections: [],
  enter: { transition: { kind: "iris", ms: 500 } },
  leave: sw => (sw.to === "board" ? { loader: false } : undefined)
});

// A node names its scene; the runner switches before the node runs.
export const awaitIntent = defineNode({ scene: "board", rest: true, outcomes: { merge: type() } });

const app = createApp({
  plugins: [...screen, defineFeature("board", { projections: [boardItems], scenes: [boardScene, wardScene], filters: [RevealLine, RevealRound] })],
  pluginConfigs: { scenes: { buildMs: 3 } }
});
app.scenes.current();
```

:::gotchas
- **Every way in waits for the bundles.** A live entry, a restore and the `safeNode` recovery wait for all of `bundles(state)` before the gate opens. At a node of the mounted scene `bundles` is read again, and bundles it newly names are awaited and warmed.
- **A loader projection gets a layer of its own.** No other projection of the scene may draw there.
- **`config.leave` is a value.** A function there throws at `createApp`; write it in a scene. One that throws at a switch is logged as `scenes:leave-failed` and the config's look shows.
- **`buildMs: 0` throws.** Use `leave: false` to drop the look, not the build budget.
:::

## Related

- [Screens](/docs/game/guides/screens/): scenes, layers and the JSX views.
- [assets](/docs/game/plugins/assets/): the bundles a scene names.
- [audio](/docs/game/plugins/audio/): the scene's music.
