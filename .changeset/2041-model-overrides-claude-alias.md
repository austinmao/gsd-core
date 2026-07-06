---
type: Fixed
pr: 2042
---
`model_overrides` full Claude model IDs (e.g. `claude-sonnet-5`) are now mapped to their Agent-tool alias (`sonnet`) on the Claude runtime, instead of being returned verbatim. Previously a full-ID override was handed to the Claude Agent tool unrecognized, so the spawned subagent silently inherited the parent session's model. Bare aliases and non-Claude runtimes are unaffected (full IDs still pass through verbatim off-Claude). This applies the same `CLAUDE_POLICY_ID_TO_ALIAS` reconciliation the `model_policy` path already used (#1133/#1144) to the `model_overrides` path.
