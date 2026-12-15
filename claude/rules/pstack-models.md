# pstack model configuration (unified across Claude Code, Codex, and Antigravity in T3 Code).
# One line per role. Delete a line to fall back to the skill default.
# T3 Code syntax: <providerInstanceId>/<modelId> [<optionId>=<value> ...] or inherit-parent / auto.
# Standalone Claude Code (outside T3 Code): strip claudeAgent/ (map to opus/fable/sonnet/haiku + effort) and omit model for non-Claude providers.
# defaults: 3
# budget: large (xhigh)
feature, refactoring: claudeAgent/claude-opus-5-5 effort=xhigh
bug-fix: claudeAgent/claude-opus-5-5 effort=xhigh
perf-issue: claudeAgent/claude-opus-5-5 effort=xhigh
hillclimb: claudeAgent/claude-opus-5-5 effort=xhigh
judgment and prose: claudeAgent/claude-opus-5-5 effort=xhigh
arena runners: claudeAgent/claude-opus-5-5 effort=high, antigravity/gemini-4-neon thought_level=xhigh, codex/gpt-6.3-astra reasoningEffort=high
arena cross-judge pool: codex/gpt-6.3-astra reasoningEffort=high, antigravity/gemini-4-neon thought_level=xhigh, claudeAgent/claude-opus-5-5 effort=high
swarm workers: claudeAgent/claude-opus-5-5 effort=high
interrogate reviewers: claudeAgent/claude-opus-5-5 effort=high, antigravity/gemini-4-neon thought_level=xhigh, codex/gpt-6.3-astra reasoningEffort=high
