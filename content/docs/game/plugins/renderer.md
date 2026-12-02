---
title: renderer
description: "Screen. Pixi v8, loaded lazily: one sync system owns every display object, the viewport fits the reference size, WebGPU first."
section: Plugins
order: 26
---

## What it does

`renderer` draws the world. It loads Pixi v8 lazily (`host`), keeps one `sync` system that owns
every display object, fits the reference viewport to `referenceSide` and `referenceLong`
(`viewport`), and counts the frames: render passes in every build, draw calls in a dev build.

| Set | Tier | Builds on | Emits |
|---|---|---|---|
| screen, in `screen` | Very Complex | `time`, `lifecycle`, `world` | `renderer:device-lost`, `renderer:warm-progress` |

Rendering is WebGPU first, with Pixi's WebGL fallback. A device with neither gets an
"unsupported device" screen. Without a `mount` the renderer is inert, so the same app starts in
plain Bun.

The display components are data on entities: `Transform`, `Sprite`, `NineSlice`, `Shape`,
`Parent`, `Display`, `Overlay`, `HudPart`, `Source`, and the helper `sprite()`. `Transform` takes the
optional `scaleX` and `scaleY`: a view is drawn `scale × scaleX` wide and `scale × scaleY` tall, and a
negative factor mirrors it.

**Overlays and the HUD.** `Overlay({ dim, dimColor, cover, hud, hudInert, fade, hold, hudReturn? })` on
the root of a sheet keeps what is under it as one picture and draws its dim. `HudPart({ key })` tags a
view of the HUD layer, the one a scene declares with `{ above: "overlays" }`.

| Field | Default | What |
|---|---|---|
| `hud` | `"all"` | The HUD parts that stay: `"all"`, `"none"`, a list of keys, or `"under"`, which draws the whole HUD under the dim and takes its taps off. |
| `hudInert` | `false` | Parts the overlay keeps are shown above the dim but take no tap. |
| `hudReturn` | absent | `{ delayMs, fadeMs, ease?, keyframes?, parts? }`: the parts this overlay hid come back on a clock of their own, counted in game time from its first exit frame. `keyframes` are `Transform` keys (`dx`, `dy`, `rotation`, `scale`, `scaleX`, `scaleY`) walked over the fade; `parts` overrides any of it by HUD key. |

Under reduced motion `hudReturn` keeps its delay and cuts its fade. A part takes no tap until it stands at rest.

```tsx file="features/splash/view.tsx" check
/** @jsxImportSource @moku-labs/game */
import { type HudReturn, Overlay, projection } from "@moku-labs/game";

// Hoisted, so a render that changes nothing else writes nothing.
const splashReturn: HudReturn<"energy" | "gems"> = {
  delayMs: 1100,
  fadeMs: 400,
  keyframes: [{ at: 0, Transform: { dy: -8 } }],
  parts: { gems: { delayMs: 1250 } }
};

export const splash = projection({
  name: "splash",
  layer: "overlays",
  from: (_player: unknown, session: { splash: boolean }) => (session.splash ? [session] : []),
  key: () => "splash",
  view: () => <stack key="splash" components={[Overlay({ cover: "opaque", hud: "none", hudReturn: splashReturn })]} />
});
```

**The warm-up.** With `warm` above 0 the renderer draws invisible probes while the game loads, so the
first screens create no GPU pipeline. It sends `renderer:warm-progress` for a splash bar, pauses
while a scene builds, and the effect `ready` of [assets](/docs/game/plugins/assets/) waits for it.

**On demand.** With `onDemand: true` a frame is drawn only when something visible changed: a
written view, a filter value, a resize, a wake, a capture. A game that writes into its own
`Display` object calls `app.renderer.invalidate(entity)` before the write.

**Safe area.** `viewport.size().safeArea` reads four CSS custom properties on the page,
`--moku-safe-top`, `--moku-safe-right`, `--moku-safe-bottom` and `--moku-safe-left`, each
falling back to `env(safe-area-inset-*, 0px)`.

```css
:root {
  --moku-safe-top: max(env(safe-area-inset-top, 0px), 24px);
}
```

## Config

`pluginConfigs.renderer`.

| Option | Type | Default | Description |
|---|---|---|---|
| `mount` | `string \| HTMLElement \| undefined` | `undefined` | Where the canvas goes. `undefined` keeps the plugin inert. |
| `preference` | `"webgpu" \| "webgl"` | `"webgpu"` | Passed to Pixi. Pixi falls back to WebGL by itself. |
| `background` | `number` | engine default | Clear colour, and the colour of the bars around the frame. |
| `antialias` | `boolean` | `false` | Antialias the whole canvas. |
| `maxResolution` | `number` | `2` | Cap of `devicePixelRatio`. Memory grows with its square. |
| `onDemand` | `boolean` | `false` | Draw a frame only when something visible changed. |
| `keptMb` | `number` | `64` | MiB for kept pictures of still filtered views. `0` keeps none. |
| `warm` | `number` | `1` | Probe draws per drawn frame that create GPU pipelines before a screen needs them. `0` turns it off. |
| `uploads` | `number` | `1` | Textures `assets.warm` puts on the GPU per drawn frame. |
| `poolTrim` | `PoolTrim \| false` | `{ restMs: 1000, aboveMb: 16 }` | Gives back idle render targets between frames. |
| `adaptiveScale` | `AdaptiveScale \| false` | `{ floor: 0.75, devices: "phone" }` | The render scale the adaptive frame rate may lower first. Needs `time.adaptive`. |
| `aspect`, `poolLimit`, `unsupportedMessage` | | engine default | Allowed aspect range, pooled display objects, the unsupported-device text. |
| `loadPixi` | `() => Promise<PixiModule>` | the lazy import | Loader seam. Tests pass a fake module. |
| `debug` | `Partial<DebugSwitches>` | all off, `kept` on | Debug drawing at start: `nineSlice`, `verifyFrames`, `kept`, `overdraw`. `sync.debug` switches it live. |
| `monitor` | `MonitorConfig` | `{ budgetMs: "rate", frames: 1024 }` | The performance monitor of an agent build. |

In a game made with `defineGameApp`, `mount` belongs to the shell: the page puts the canvas on
`#game`.

## API

Mounted at `app.renderer`, reachable with `ctx.require(rendererPlugin)`.

| Method | Signature | Description |
|---|---|---|
| `host.ready` | `() => boolean` | Whether the renderer draws. False while inert, while the device is lost and on the unsupported screen. |
| `host.kind` | `() => "webgpu" \| "webgl"` | The backend Pixi chose. |
| `host.canvas`, `host.device`, `host.gl`, `host.pixi` | `() => ... \| undefined` | The canvas, the GPU device, the WebGL2 context, the loaded Pixi module. Ask again each time: a restore makes new ones. |
| `host.resolution` | `() => number` | Device pixels per CSS pixel the app draws at now. |
| `viewport.size` | `() => Readonly<ViewportSize>` | The drawn frame in reference units, with `safeArea`. One frozen object until the frame changes. |
| `viewport.toReference`, `viewport.toScreen` | `(clientX, clientY)`, `(point)` | Between client CSS pixels and reference units. |
| `sync.hitTest` | `(x, y, accept: (entity) => boolean) => World.Entity \| undefined` | The topmost accepted entity under a point. |
| `sync.hitAll`, `sync.boundsOf`, `sync.hitBoxOf` | | Every entity under a point; where a view is drawn; its hit box. |
| `sync.displayOf` | `(entity) => unknown` | The Pixi object of an entity. |
| `sync.warming` | `() => boolean` | Whether the pipeline warm-up still runs. |
| `sync.textures`, `sync.displays`, `sync.fonts`, `sync.filters`, `sync.debug`, `sync.leave` | | The registries other plugins hand the renderer, and the debug switches. |
| `invalidate` | `(entity) => void` | Call before writing into a Pixi object the renderer cannot see. |
| `stats` | `() => RenderStats` | The counters: frame timing, draw calls, render passes, `drawn`, texture memory (`textureMb`, and by kind `textureMbSplit`), the kept pictures and the `Source`s. |
| `capture` | `(options?) => Promise<Captured \| undefined>` | A PNG of the canvas after the next frame. Dev builds only. |
| `monitor` | `PerfMonitorApi` | The performance log of an agent build: `stream`, `frames`, `mark`, `event`, `setResolution`. |

`monitor.setResolution(n)` works in every build: it is how a player's graphics setting is applied
from an effect.

## Events

### Emits

| Event | Payload | When |
|---|---|---|
| `renderer:device-lost` | `{ kind: "webgpu" \| "webgl"; reason: string }` | The GPU device or context was lost. `lifecycle` is pushed. |
| `renderer:warm-progress` | `{ done: number; total: number }` | The pipeline warm-up moved: at most once a drawn frame, never with `warm: 0`. |

### Listens to

None that a game sees.

## Example

```ts file="page.ts" check
import { createApp, screen } from "@moku-labs/game";

// A game with a screen names the element the canvas goes into.
const app = createApp({
  plugins: [...screen],
  pluginConfigs: { renderer: { mount: "#game", background: 0x10161d, onDemand: true } }
});
await app.start();

app.renderer.host.kind(); // "webgpu" in Chrome, "webgl" on an older device
app.renderer.viewport.size().safeArea;
app.renderer.stats().drawn; // frames drawn per second
```

:::gotchas
- **No static `pixi.js` import in a game.** The [lint rule](/docs/game/guides/lint/) `lazy-imports` refuses it. Ask `host.pixi()` for the module the renderer loaded.
- **The mount has no border, padding, scrollbar or transform.** The canvas takes its border box.
- **Compare `viewport.size()` with `===`.** It is replaced only when the frame changes, and a write into it throws.
:::

## Related

- [world](/docs/game/plugins/world/): the entities it draws.
- [effects](/docs/game/plugins/effects/): particles and filters on the views.
- [Screens](/docs/game/guides/screens/): the reference size and layers.
