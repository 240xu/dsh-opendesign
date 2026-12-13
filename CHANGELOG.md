# Changelog

## 0.1.0

- First release: live binding of `llm-pi-ai.providers` and
  `agent-default-model` from a source DSH profile into the `open-design`
  profile via Loader `!!js` expressions.
- Configurable source (`DSH_OPEN_DESIGN_SOURCE`,
  `DSH_OPEN_DESIGN_SOURCE_PROFILE`).
- Fail-closed behavior when the source is missing or reshaped.
