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
