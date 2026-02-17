# AI Best Practices

## 1. Start with clear context
- State the goal, expected output, and constraints.
- Share relevant files, error logs, and environment details.
- Define what "done" looks like before asking for changes.

## 2. Ask for small, verifiable steps
- Prefer focused tasks over large multi-feature requests.
- Ask for a short plan before major refactors.
- Request file-level diffs and explicit assumptions.

## 3. Keep code quality high
- Preserve existing project patterns unless changing them intentionally.
- Favor readable code over clever shortcuts.
- Add tests for new behavior and edge cases.
- Keep commits scoped to one logical change.

## 4. Validate every AI-generated change
- Run linting, type checks, and relevant tests.
- Manually verify critical user flows.
- Confirm no secrets, tokens, or private data are introduced.
- Check that docs and config stay in sync with the code.

## 5. Apply security and privacy defaults
- Never hardcode credentials or API keys.
- Validate and sanitize untrusted input.
- Use least-privilege access patterns for external services.
- Redact sensitive data from logs and screenshots.

## 6. Improve collaboration
- Use descriptive branch names and PR titles.
- In PR descriptions, explain problem, root cause, fix, and validation.
- Keep reviewer context in the repo (docs, comments, tests), not chat history.

## 7. Treat AI as a copilot, not an authority
- Challenge unclear outputs and ask for evidence.
- Request alternatives with tradeoffs when decisions matter.
- If a suggestion seems risky, pause and verify before merging.
