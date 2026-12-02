---
title: dialogue
description: "Task plugin for multi-speaker scenes. One request, the whole mix plus one audio file per line, and the one-off facade app.dialogue.*."
section: Tasks
order: 20.5
---

## What it does

`dialogue` is the task plugin for spoken scenes. It owns the contract every dialogue provider
implements: `DialogueRequest`, `DialogueResult` and `DialogueHandler`. It exposes a small typed
facade, `app.dialogue.*`, for one-off generation, cost estimates and provider discovery.

A scene is several lines by several voices, spoken in one request, so the voices answer each other
in one take. The result is the whole scene plus one file per line, so a game can play a line on its
own. For one voice and one line use [voiceover](/docs/ai/plugins/voiceover/).

Providers that serve this task today:

| Provider | Plugin |
|---|---|
| `elevenlabs` | [elevenlabs](/docs/ai/plugins/elevenlabs/#dialogue) |

## How it works

A handler has `estimate` and `execute`. There is no async `submit`/`poll` form: a scene comes back
in one call.

The registry carries handlers as `unknown`. This plugin narrows them with the runtime guard
`isDialogueHandler`. A malformed registration fails with a clear error, never a crash.

The result's `outputs` are the runner's [named outputs](/docs/ai/plugins/runner/#export). The runner
stores and exports every one with no code for this task.

The plugin is stateless. No lifecycle hooks, no events.

## Config

`pluginConfigs.dialogue`.

| Option | Type | Default | Description |
|---|---|---|---|
| `defaultProvider` | `string` | `"elevenlabs"` | Provider the facade uses when a call names none. |

```ts check
import { createApp } from "@moku-labs/ai";

const app = createApp({
  pluginConfigs: { dialogue: { defaultProvider: "acme" } }
});
```

:::callout{tone="warn"}
`defaultProvider` applies to the facade only. A build file item with no `provider` runs on the
build file's `defaults.provider`, else the task's first registered provider.
:::

## API

Mounted at `app.dialogue`, reachable with `ctx.require(dialoguePlugin)`.

| Method | Signature | Description |
|---|---|---|
| `generate` | `(request: DialogueRequest, opts?: { provider?: string; signal?: AbortSignal }) => Promise<DialogueResult>` | One-off generation. Calls `execute` once. Direct, not journaled. |
| `estimate` | `(request: DialogueRequest, opts?: { provider?: string }) => { usd: number }` | Cost estimate without a call. The same handler `estimate()` the runner's budget gate uses. |
| `providers` | `() => string[]` | Registered dialogue providers, in registration order. |

A handler error is thrown as it is. An unknown provider, or a registered value that fails the
shape check, throws:

```text
[ai] No dialogue provider named "<name>" is registered.
  Available: <comma list or "none">.
```

### `DialogueRequest`

| Field | Type | Required | Description |
|---|---|---|---|
| `lines` | `DialogueLine[]` | yes | The lines in speaking order. |
| `model` | `string` | yes | Provider-scoped model alias, e.g. `"eleven_v4"`. Part of the artifact key. |
| `language` | `string` | no | Language hint, e.g. `"en"`. |
| `settings` | `{ stability?: number; similarity?: number }` | no | Voice settings of the whole scene, each 0 to 1. |
| `seed` | `number` | no | Seed for repeatable takes. |
| `outputFormat` | `string` | no | Provider-scoped format code, e.g. `"mp3_44100_192"`. |
| `params` | `Record<string, unknown>` | no | Raw provider fields, spread last. |

### `DialogueLine`

| Field | Type | Required | Description |
|---|---|---|---|
| `id` | `string` | no | File name of this line, with no extension and no slash. |
| `text` | `string` | yes | Text to speak. Audio tags such as `[tense]` work on models that take them. |
| `voice` | `string` | yes | Provider-scoped voice id. |

### `DialogueResult`

| Field | Type | Description |
|---|---|---|
| `audio` | `Uint8Array` | The whole scene. |
| `mimeType` | `string` | MIME type of `audio`. |
| `costUsd` | `number` | Actual cost, USD. |
| `outputs` | `{ bytes, mimeType, name? }[]` | `outputs[0]` is the whole scene. Then one entry per line with speech, in line order. |
| `lines` | `{ index, id?, startMs, endMs }[]` | The cut window of each line that has a file. |
| `meta` | `Record<string, unknown>?` | Metadata only. |

## Example

The durable path is a build file. [Cast and locales](/docs/ai/plugins/buildfile/#cast-and-locales)
build the scene once per language, each with its own voices:

```yaml file="ep02.moku.yaml"
version: 1
name: ep02
locales: [ru, en]
cast:
  alice:
    voice: TPIitICAZ8CqlGZ81AKm
    locales:
      en: { voice: EXAVITQu4vr4xnSDxMaL }
  daniel:
    voice: 6A9D8WSMm4rFsg2DWFeE
    locales:
      en: { voice: N2lVS1w4EtoT3dr4eOWO }
items:
  - id: voices/quarrel-${locale}
    task: dialogue
    provider: elevenlabs
    locales: true
    input:
      model: eleven_v4
      language: ${locale}
      settings: { stability: 0.5, similarity: 0.75 }
      seed: 7
      lines:
        - { id: "alice-${locale}", $cast: alice,
            text: { ru: "[angry] Я ничего не подписывала!", en: "[angry] I never signed anything!" } }
        - { id: "daniel-${locale}", $cast: daniel,
            text: { ru: "[tired] Нам нужны были деньги.", en: "[tired] We needed the money." } }
```

For `en`, `moku run` writes `out/ep02/voices/quarrel-en.mp3` (the whole scene),
`out/ep02/voices/alice-en.mp3` and `out/ep02/voices/daniel-en.mp3`.

The facade is the direct path. Nothing is journaled:

```ts file="scene.ts" check
import { app } from "./app";

await app.start();

const request = {
  model: "eleven_v4",
  language: "en",
  lines: [
    { id: "alice", text: "[tense] I never signed anything!", voice: "EXAVITQu4vr4xnSDxMaL" },
    { id: "daniel", text: "[tired] We needed the money.", voice: "N2lVS1w4EtoT3dr4eOWO" }
  ]
};

console.log(app.dialogue.estimate(request).usd);

const scene = await app.dialogue.generate(request);
await Bun.write("scene.mp3", scene.audio);
for (const line of scene.outputs.slice(1)) await Bun.write(`${line.name}.mp3`, line.bytes);

console.log(app.dialogue.providers()); // ["elevenlabs"]
await app.stop();
```

A custom provider registers a `DialogueHandler` under `"dialogue"`:

```ts file="acme-dialogue.ts" check
import { createPlugin, registryPlugin } from "@moku-labs/ai";
import type { Dialogue } from "@moku-labs/ai";

declare function callAcme(request: Dialogue.DialogueRequest, signal?: AbortSignal): Promise<Dialogue.DialogueResult>;

const handler: Dialogue.DialogueHandler = {
  estimate: request => ({ usd: request.lines.length * 0.1 }),
  execute: async (request, { signal }) => callAcme(request, signal)
};

export const acmeDialoguePlugin = createPlugin("acmeDialogue", {
  depends: [registryPlugin],
  onInit: ctx => {
    ctx.require(registryPlugin).register("dialogue", "acme", handler);
  }
});
```

:::gotchas
- **`generate` is not journaled.** Build files go through [runner](/docs/ai/plugins/runner/).
- **`model` is required.** The runner hashes the item's input as written. A model defaulted inside a provider would not be part of the artifact key.
- **A line `id` is a file name.** It lands in the folder of the item's `id`. An item whose files collide is skipped by the export.
- **Scene limits are the provider's.** ElevenLabs caps the characters and the voices of a scene, and `moku estimate` refuses a scene over a cap.
:::

## Events

### Emits

None.

### Listens to

None.

## Depends on

- [registry](/docs/ai/plugins/registry/): `resolve("dialogue", provider)` and `providers("dialogue")`.

## Related

- [voiceover](/docs/ai/plugins/voiceover/): one voice, one line.
- [buildfile](/docs/ai/plugins/buildfile/#cast-and-locales): `cast` and `locales`.
- [runner](/docs/ai/plugins/runner/): the durable path for the same handlers.
- [elevenlabs](/docs/ai/plugins/elevenlabs/#dialogue): the provider.
