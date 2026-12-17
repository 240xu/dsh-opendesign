## 0.3.0

- Store OpenDesign's DSH sessions under their own root (`$DSH_HOME/od-sessions`)
  instead of the shared session store, so OD conversations no longer appear in
  the DSH Web session list as ungrouped entries.
- Set `DSH_OPEN_DESIGN_SESSION_ROOT=shared` to keep the previous shared-store
  behaviour.
- No change to the provider binding or the protocol adapter.

# Changelog

## 0.2.0

- Ship a protocol adapter for DSH 0.3.x: this bundle now includes a fork of
  `@open-design/dsh-runtime` 0.1.0 and disables the upstream rows
  (`open-design-startup`, `open-design-runtime`).
- Fix the answer-text mapping. Upstream listens for the legacy
  `assistant/chunk` event with `text-delta` chunks; DSH 0.3.x emits
  `assistant/message` with `message.content` blocks. Without the fix OpenDesign
  received `usage` but no text and reported
  "Agent completed without producing any output".
- Fix `tool/result`: read `message.toolCallId` / `message.isError` and flatten
  `message.content` instead of the pre-0.3 field layout.
- Accumulate the final answer from `assistant/message` so `result.output` is
  populated.
- Display metadata (locales, icon) from 0.1.1 is unchanged.

## 0.1.1

- Add DSH-required display metadata: exported `locale/en.json` and
  `locale/zh.json` (`meta.title` / `meta.description`) and an original `icon.svg`.
- Extend `files` and `exports` so Plugin Manager can read those resources.
- No behavior change to the provider binding.

## 0.1.0

- First release: live binding of `llm-pi-ai.providers` and
  `agent-default-model` from a source DSH profile into the `open-design`
  profile via Loader `!!js` expressions.
- Configurable source (`DSH_OPEN_DESIGN_SOURCE`,
  `DSH_OPEN_DESIGN_SOURCE_PROFILE`).
- Fail-closed behavior when the source is missing or reshaped.
