# pstack model configuration (unified across Claude Code, Codex, and Antigravity in T3 Code).
# One line per role. Delete a line to fall back to the skill default.
# T3 Code syntax: <providerInstanceId>/<modelId> [<optionId>=<value> ...] or inherit-parent / auto.
# Standalone Claude Code (outside T3 Code): strip claudeAgent/ (map to opus/fable/sonnet/haiku + effort) and omit model for non-Claude providers.
# defaults: 3
# budget: medium (high)
feature, refactoring: claudeAgent/claude-opus-5-6 effort=high
bug-fix: claudeAgent/claude-opus-5-6 effort=high
perf-issue: claudeAgent/claude-opus-5-6 effort=high
hillclimb: claudeAgent/claude-opus-5-6 effort=high
judgment and prose: claudeAgent/claude-opus-5-6 effort=high
arena runners: claudeAgent/claude-opus-5-6 effort=medium, antigravity/gemini-4-neon thought_level=high, codex/gpt-6.3-astra reasoningEffort=medium
arena cross-judge pool: codex/gpt-6.3-astra reasoningEffort=medium, antigravity/gemini-4-neon thought_level=high, claudeAgent/claude-opus-5-6 effort=medium
swarm workers: codex/gpt-6.3-astra reasoningEffort=medium
interrogate reviewers: claudeAgent/claude-opus-5-6 effort=medium, antigravity/gemini-4-neon thought_level=high, codex/gpt-6.3-astra reasoningEffort=medium
