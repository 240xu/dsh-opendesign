# dsh-opendesign

A [DeepSeek Harness](https://github.com/deepseek-ai) bundle that lets
**OpenDesign** read the model configuration of your **own DSH profile**.

OpenDesign drives DSH through a dedicated profile:

```
dsh --profile open-design --models | --probe | --stdio
```

`--models` lists the providers declared by *the profile being booted*. A fresh
`open-design` profile declares none, so OpenDesign shows an empty model picker
and an error about a missing API key.

This bundle binds that profile's provider catalog to the profile you actually
use, **at boot time** — a live read, not a copied configuration.

## How it works

The profile composition is patched with two Loader `!!js` expressions:

| Row | Bound value |
| --- | --- |
| `llm-pi-ai` | `config.providers` from the source profile |
| `agent-default-model` | `config` (default provider/model/reasoning effort) |

Each `!!js` scalar is evaluated **every time DSH starts**. OpenDesign spawns a
fresh `dsh` for each request, so the catalog it reads is always the source
profile's current one — no sync job, no timer, no duplicated file.

Properties:

- **No secrets copied.** Provider entries carry `apiKeyEnv` references; the
  plaintext keys stay in DSH's credentials store.
- **Source untouched.** The source profile's patch file is only read.
- **Fail-closed.** If the source is missing, unreadable, or no longer shaped the
  expected way, the expressions yield `{}`: the catalog is empty. OpenDesign
  never runs against a stale or invented model list.
- **No dependency.** The YAML parser is resolved from the running DSH
  installation, so the bundle keeps working across DSH upgrades.

## Install

```bash
dsh plugin --profile open-design add <path-or-package>
```

Only the profile that OpenDesign boots (`open-design`) needs this bundle.
Installing it into your regular profile would change *your* agent's defaults,
which is not the intent.

## Configuration

| Variable | Meaning | Default |
| --- | --- | --- |
| `DSH_OPEN_DESIGN_SOURCE` | Absolute path of the source patch file | — |
| `DSH_OPEN_DESIGN_SOURCE_PROFILE` | Profile name under `$DSH_HOME/profiles` | `web` |
| `DSH_HOME` | DSH home directory | `$HOME/.dsh` |

Set them in the environment that launches OpenDesign (for example a systemd
`Environment=` line for the OpenDesign service), because that is the process
which spawns `dsh`.

## Session store

OpenDesign runs its own `dsh --profile open-design` process. By default this
bundle keeps those sessions in a **dedicated root** (`$DSH_HOME/od-sessions`),
so OD conversations do not show up in your DSH Web session list as ungrouped
entries, and the two histories stay independent.

| Variable | Meaning |
| --- | --- |
| *(unset)* | Isolated: `$DSH_HOME/od-sessions` |
| `DSH_OPEN_DESIGN_SESSION_ROOT=shared` | Use the shared store (`$DSH_HOME/sessions`) |

Existing sessions are not moved automatically. To migrate, copy the cwd
directories from the shared store into the OD root (session directories are
named after the encoded working directory, so a plain `cp -a` preserves them):

```bash
mkdir -p "$DSH_HOME/od-sessions"
cp -a "$DSH_HOME/sessions/--srv-od-stable-"* "$DSH_HOME/od-sessions/" 2>/dev/null || true
```

Resume works from either location as long as the session's `request.cwd`
matches the directory it was recorded under.

## Requirements

- DSH `^0.3.0-alpha.1` (declared in `engines.dsh`)
- Node.js ≥ 22 in the DSH process (`process.getBuiltinModule`)
- The YAML parser shipped by DSH (`yaml`)

## Verify

```bash
# model catalog the OpenDesign profile will report
dsh --profile open-design --models | jq '.models | length'

# compatibility handshake
dsh --profile open-design --probe
```

Then reopen OpenDesign → Settings → Models & providers → your DSH agent and
refresh. Every model listed comes from the source profile.

## Limits

- Only the **catalog** and the **default model** are bound. Other profile
  settings (system prompt, tools, plugins, permissions) remain the
  `open-design` profile's own.
- OpenDesign may still warn that the DSH version is "not tested"; that is
  OpenDesign's own version allow-list, not a failure of this bundle.
- The source profile must keep its providers under the `llm-pi-ai` row. If you
  restructure that file, update this bundle or set `DSH_OPEN_DESIGN_SOURCE`.

## License

MIT

## Display metadata

`locale/en.json` and `locale/zh.json` provide the bundle's `meta.title` and
`meta.description`; `icon.svg` is the bundle icon. Plugin Manager reads them
through the package's `./locale/*.json` and `./icon` exports without activating
the plugin. No `meta.detail` document is shipped: the plugin page falls back to
this README, as the detail reference allows.

Note that a row override replaces the **complete** `config` of that row, not a
deep merge. This bundle therefore replaces the whole `config` of `llm-pi-ai`
and `agent-default-model` in the profile it is installed into.

## Protocol adapter (0.2.0+)

OpenDesign's own `@open-design/dsh-runtime` 0.1.0 was written against the
pre-0.3 event vocabulary: it turns `assistant/chunk` + `text-delta` into the
JSONL `text` frames OpenDesign consumes. DSH 0.3.x no longer emits
`assistant/chunk` (it emits `assistant/message` with `message.content` blocks),
so OpenDesign receives `usage` but no answer text and reports
"Agent completed without producing any output".

This bundle therefore ships a small fork of that adapter and disables the
upstream rows:

```yaml
- id: open-design-startup
  disabled: true
- id: open-design-runtime
  disabled: true
- insert:
    - id: dsh-opendesign-startup
      name: 'dsh-opendesign/startup'
    - id: dsh-opendesign-runtime
      name: 'dsh-opendesign'
      inject: [openDesignStartup]
```

The fork maps `assistant/message.content` (`text` / `reasoning` blocks) to the
`text` / `thinking` frames, fixes `tool/result` to read `message.toolCallId`,
`message.isError` and flatten `message.content`, and accumulates the final
answer so `result.output` is populated.

If a future DSH release changes those events again, this fork is the place to
update; upstream rows stay disabled so there is no double handling.

### Installing a local checkout

A directory install (`dsh plugin add <directory>`) links the checkout, so
imports of `@deepseek-ai/*` resolve from the directory's real path and fail.
Pack and install the tarball instead:

```bash
npm pack
dsh plugin --profile open-design add ./dsh-opendesign-0.2.0.tgz
```
