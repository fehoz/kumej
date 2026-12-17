# kumej design notes

These design notes explain why kumej keeps its merge watch report sorted, small and free of runtime dependencies.

Scope: merge watch for Git repositories, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Tags can be lightweight or annotated, with different metadata, so the parser treats that case explicitly.
