---
title: upscale
description: "Task plugin for video upscaling. One video in, the same video at a higher resolution out, and the one-off facade app.upscale.*."
section: Tasks
order: 25.5
---

## What it does

`upscale` is the task plugin for video upscaling. It owns the contract every upscale provider
implements: `UpscaleRequest`, `UpscaleResult`, `UpscaleJobPoll` and `UpscaleHandler`. It exposes a
small typed facade, `app.upscale.*`, for one-off upscaling, cost estimates and provider discovery.

Providers that serve this task today:

| Provider | Plugin | Models |
|---|---|---|
| `fal` | [fal](/docs/ai/plugins/fal/) | Topaz: `starlight-fast-2`, `starlight-precise-2.6`, `proteus` |

## How it works

A handler has `estimate`, plus either `execute` (one call) or the async pair `submit` + `poll`, or
both. The two paths use the forms differently:

| Path | Prefers | On a crash |
|---|---|---|
| `runner` | `submit` + `poll`. The job id is journaled. | Resumes by polling the live job. Never submits again. |
| `app.upscale.generate` | `execute`. Without it, an in-memory `submit` then `poll` loop every `config.pollIntervalMs`. | Nothing is journaled. The job is lost. |

In the facade loop, `done` returns the result without the `state` field, `failed` throws the
poll's `error` as it is, and an abort during the wait rejects at once with the signal's reason.

`estimate` runs at plan time, before the runner resolves references. So it takes an
`UpscaleEstimateRequest`, whose `video` may still be `{ $ref }` or `{ $file }`.

The registry carries handlers as `unknown`. This plugin narrows them with the runtime guard
`isUpscaleHandler`. The plugin is stateless. No lifecycle hooks, no events.

## Config

`pluginConfigs.upscale`.

| Option | Type | Default | Description |
|---|---|---|---|
| `defaultProvider` | `string` | `"fal"` | Provider the facade uses when a call names none. |
| `pollIntervalMs` | `number` | `5000` | Delay between polls in the facade's submit/poll loop, ms. |

```ts check
import { createApp } from "@moku-labs/ai";

const app = createApp({
  pluginConfigs: { upscale: { defaultProvider: "fal", pollIntervalMs: 2000 } }
});
```

:::callout{tone="warn"}
The runner does not read this config. A build file item with no `provider` runs on the build
file's `defaults.provider`, else the task's first registered provider. The runner polls every
`runner.pollIntervalMs`.
:::

## API

Mounted at `app.upscale`, reachable with `ctx.require(upscalePlugin)`.

| Method | Signature | Description |
|---|---|---|
| `generate` | `(request: UpscaleRequest, opts?: { provider?: string; signal?: AbortSignal }) => Promise<UpscaleResult>` | One-off upscale. Direct, not journaled. `signal` cancels the provider call or the poll wait. |
| `estimate` | `(request: UpscaleEstimateRequest, opts?: { provider?: string }) => { usd: number }` | Cost estimate without a call. The same handler `estimate()` the runner's budget gate uses. |
| `providers` | `() => string[]` | Registered upscale providers, in registration order. |

An unknown provider, or a registered value that fails the shape check, throws:

```text
[ai] No upscale provider named "<name>" is registered.
  Available: <comma list or "none">.
```

### `UpscaleRequest`

| Field | Type | Required | Description |
|---|---|---|---|
| `video` | `UpscaleFile` | yes | The source video, `{ path, mimeType, hash }`. In a build file, a `$ref` or a `$file`. |
| `model` | `string` | yes | Provider-scoped model alias, e.g. `"starlight-fast-2"`. Part of the artifact key. |
| `factor` | `number` | yes | 1 to 4. 1.5 turns 720x1280 into 1080x1920. |
| `seconds` | `number` | yes | Length of the source. Sets the estimate and `costUsd`. |
| `params` | `Record<string, unknown>` | no | Provider params. Each provider documents the keys it reads. |

### `UpscaleResult`

| Field | Type | Description |
|---|---|---|
| `video` | `Uint8Array` | The upscaled video bytes. |
| `mimeType` | `string` | MIME type of `video`, e.g. `video/mp4`. |
| `costUsd` | `number` | Actual cost, USD. |
| `meta` | `Record<string, unknown>?` | Metadata only. |

### `UpscaleJobPoll`

`{ state: "pending" }`, `{ state: "done" } & UpscaleResult`, or `{ state: "failed"; error: unknown }`.

## Example

The durable path is a build file. The runner journals the job id, so an aborted run resumes by
polling:

```yaml file="final.moku.yaml"
version: 1
name: final
items:
  - id: ep01
    task: upscale
    provider: fal
    input:
      model: starlight-fast-2
      video: { $file: cuts/ep01.mp4 }
      factor: 1.5
      seconds: 62.4
```

The facade is the direct path. Nothing is journaled:

```ts file="upscale.ts" check
import { app } from "./app";

await app.start();

const { usd } = app.upscale.estimate({ video: { $file: "cuts/ep01.mp4" }, model: "proteus", factor: 1.5, seconds: 10 });
console.log(usd);

const result = await app.upscale.generate({
  video: { path: "cuts/ep01.mp4", mimeType: "video/mp4", hash: "a".repeat(64) },
  model: "starlight-fast-2",
  factor: 1.5,
  seconds: 62.4
});
await Bun.write("ep01-1080.mp4", result.video);

console.log(app.upscale.providers()); // ["fal"]
await app.stop();
```

A custom provider registers an `UpscaleHandler` under `"upscale"`. The async pair is enough:

```ts file="acme-upscale.ts" check
import { createPlugin, registryPlugin } from "@moku-labs/ai";
import type { Upscale } from "@moku-labs/ai";

declare function startJob(request: Upscale.UpscaleRequest): Promise<string>;
declare function checkJob(jobId: string): Promise<Upscale.UpscaleJobPoll>;

const handler: Upscale.UpscaleHandler = {
  estimate: request => ({ usd: request.seconds * 0.05 }),
  submit: async request => ({ jobId: await startJob(request) }),
  poll: async jobId => checkJob(jobId)
};

export const acmeUpscalePlugin = createPlugin("acmeUpscale", {
  depends: [registryPlugin],
  onInit: ctx => {
    ctx.require(registryPlugin).register("upscale", "acme", handler);
  }
});
```

:::gotchas
- **`generate` is not journaled.** A crash in the facade's poll loop loses the job. Build files go through [runner](/docs/ai/plugins/runner/), which resumes by polling.
- **`model` is required, with no fallback.** The runner hashes the item's input as written. A model defaulted inside a provider would not be part of the artifact key.
- **`seconds` is yours to state.** It sets the price, and the video is not measured.
- **Files must be resolved for `generate`.** Only `estimate` takes `$ref` and `$file`.
:::

## Events

### Emits

None.

### Listens to

None.

## Depends on

- [registry](/docs/ai/plugins/registry/): `resolve("upscale", provider)` and `providers("upscale")`.

## Related

- [video](/docs/ai/plugins/video/): the clips to upscale.
- [runner](/docs/ai/plugins/runner/): the durable path for the same handlers.
- [fal](/docs/ai/plugins/fal/): the provider and its models.
