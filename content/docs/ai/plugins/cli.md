---
title: cli
description: "The moku bin: eight commands, the project config and an exit-code contract."
section: Pipeline
order: 14
---

## What it does

The package ships the `moku` bin. It loads the project config, calls `createApp`, `start`,
`app.cli.dispatch(argv)` and `stop`, then exits with the returned code.

## Commands

| Command | What it does |
|---|---|
| `moku new [name]` | Writes `<name>.moku.yaml` and its JSON Schema. Default name: `build`. Refuses to overwrite. |
| `moku validate [glob]` | Compiles every match. Offline, no keys. |
| `moku estimate [glob]` | Cost per task and provider, and the total. No key needed. |
| `moku run [glob]` | Runs the matches, with live progress, then exports the done artifacts. |
| `moku export [runId]` | Copies a run's artifacts to named files. Default: the newest run. |
| `moku status [runId]` | One snapshot, or a poll each second. Safe from a second process. |
| `moku compose "<prompt>"` | Generates a build file. |
| `moku call <endpoint>` | Runs one provider endpoint and prints one JSON line. See [moku call](#moku-call). |

| Flag | On | Description |
|---|---|---|
| `--max-cost <usd>` | `run` | The budget ceiling. A bad value exits 3. |
| `--dry-run` | `run` | Plans and prints the estimate. |
| `--out <dir>` | `run`, `export` | Export folder. Default `out`. |
| `--flat` | `run`, `export` | No `<build>/` folder. |
| `--follow` | `status` | Polls until the run ends. |
| `--emit build\|script` | `compose` | The output format. Default `build`. |
| `--out <path>` | `compose` | The file to write. Default: stdout. |
| `--input <json \| @file \| ->` | `call` | Required. The endpoint's body, a JSON object: inline, from a file or from stdin. |
| `--out <file>` | `call` | Writes the answer to this file. stdout then has `out`, not `result`. |
| `--config <path>` | all | The project config to load. |

```sh terminal title="a session"
$ moku compose "narrate a sunset in 3 languages" --out sunset.moku.yaml
$ moku validate
$ moku estimate
$ moku run --max-cost 5 --out assets/audio
$ moku status --follow
```

## moku call

`moku call` is made for scripts and agents. It runs one item of task `call` through the normal run
path, so the journal, retries, lanes and the content cache apply. Today
[fal](/docs/ai/plugins/fal/#call) serves the task.

```sh terminal title="one endpoint"
$ moku call fal-ai/sam-3/image --input '{"image_url":{"$file":"plates/s03.png"},"prompt":"wall"}'
$ moku call fal-ai/sam-3/video-rle --input @clips/s03.json --out mask/s03.json
```

A local file in the input is `{"$file": "<path>"}`, relative to the working directory. stdout is one
JSON line, the type `Cli.CallOutput`. Everything else goes to stderr.

| Line | When |
|---|---|
| `{ ok: true, endpoint, costUsd, reused, runId, result }` | Done. `out` replaces `result` with `--out`. |
| `{ ok: false, endpoint, costUsd: 0, runId, error: { class, message } }` | Anything else. `runId` is `null` when no run started. |

The same endpoint with the same input and file bytes is answered from the cache: `reused` is true
and `costUsd` is 0. After a pause, run the same command again. A submitted job is adopted, not paid twice.

| Exit | `error.class` | When |
|---|---|---|
| `0` | | Done. |
| `1` | the item's error class, `content-policy` or `run` | The item failed or was flagged, or the run failed before the item ran. |
| `3` | `usage` | A bad argument or `--input`. An unknown flag exits 3 with no JSON line. |
| `4` | `paused` | Ctrl-C. |

:::callout
`call` replaces the log sinks of the process: warnings and errors go to stderr, info and debug are
dropped. This matters to a long-lived host that calls `dispatch(["call", …])`.
:::

## Exit codes

`Cli.EXIT_CODES` holds these names.

| Code | Name | Meaning |
|---|---|---|
| `0` | `ok` | Success. |
| `1` | `failure` | A failed run, or any uncaught error. |
| `2` | `validation` | An invalid build file. |
| `3` | `usage` | A bad command, flag or config. |
| `4` | `paused` | Ctrl-C drained to a clean pause. |
| `5` | `budgetStop` | `--max-cost` was reached. |

## Project config

The bin looks in the working directory for `moku.config.ts`, `.mts`, `.js` and `.mjs`, in this
order. The first file wins. `--config <path>` wins over the search. With no file, the defaults apply.

```ts file="moku.config.ts" check
import { defineConfig } from "@moku-labs/ai";

export default defineConfig({
  pluginConfigs: {
    ark: { region: "cn" },
    fal: { upload: "data-uri" },
    runner: { maxAttempts: 5 }
  }
});
```

The default export goes to `createApp` as it is. Only `plugins` and `pluginConfigs` are allowed.
`defineConfig` returns its argument and types it. Node 24 strips the types of a `.ts` file, and Bun
loads it.

A config that does not load prints `[ai] Could not load <path>.` and the reason, then exits 3.

## Config

`pluginConfigs.cli`.

| Option | Type | Default | Description |
|---|---|---|---|
| `plain` | `boolean` | `false` | Plain output. Also on when stdout is not a TTY or `NO_COLOR` is set. |

## API

Mounted at `app.cli`, reachable with `ctx.require(cliPlugin)`.

| Method | Signature | Description |
|---|---|---|
| `dispatch` | `(argv: string[]) => Promise<number>` | Runs one command and returns its exit code. It does not exit the process. |
| `commands` | `() => CommandTree` | The commands and flags as data. |

```ts file="bin.ts" check
import { app } from "./app";

await app.start();
const code = await app.cli.dispatch(["estimate", "**/*.moku.yaml"]);
await app.stop();
process.exit(code);
```

## Events

### Emits

None.

### Listens to

None.

## Depends on

[runner](/docs/ai/plugins/runner/), [buildfile](/docs/ai/plugins/buildfile/), [compose](/docs/ai/plugins/compose/).
