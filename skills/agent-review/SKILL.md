---
name: agent-review
description: >-
  Resolve the active story and dispatch the 0-context, read-only agent-review
  subagent to run a pre-code readiness gate or post-code acceptance gate. Use
  when the user asks to review a story, check readiness, verify acceptance
  criteria, or audit current git changes against a story.
---

# Agent Review

Thin orchestration wrapper that resolves the target story, selects the review gate, and dispatches the structurally read-only, 0-context `agent-review` subagent.

## Workflow

### 1. Resolve the target story

Resolve the story strictly in this order:

1. **Explicit argument:** Use the story ID (e.g., `ST-004`) or file path provided by the user and locate `docs/stories/ST-###-*.md`.
2. **Git branch name:** Run `git branch --show-current` and parse the first `ST-###` pattern (case-insensitive). Locate the matching file in `docs/stories/`.
3. **Sole active story:** Scan `docs/stories/*.md` for frontmatter `status: in-progress`. If exactly one story matches, select it.
4. **Prompt user:** If zero or multiple stories match, stop and ask the user which story to target before dispatching the subagent.

### 2. Determine review mode (`readiness` vs `acceptance`)

- If the user explicitly specified `readiness` or `acceptance` (or a `diff_ref`), honor it.
- Otherwise auto-detect:
  - Check working tree changes (`git status --porcelain`) and branch commits ahead of the default branch (`git rev-parse --abbrev-ref HEAD` and `git merge-base HEAD main` or `master` if applicable).
  - If there are code diffs against the base branch or uncommitted code changes, default to `acceptance` (and capture the base ref as `diff_ref` when comparing a feature branch).
  - Otherwise default to `readiness`.

### 3. Dispatch the 0-context subagent

Invoke the `agent-review` subagent (`TypeName: "agent-review"`) using `invoke_subagent`.

**Critical isolation rule:** Pass **only** the structured parameters below in the subagent prompt. Never forward prior conversation history, implementation rationale, caveats, or opinions from the main thread:

```text
mode: <readiness | acceptance>
story_path: <relative path to docs/stories/ST-###-slug.md>
diff_ref: <optional base branch or commit range, omit if not applicable>
```

### 4. Present the verdict verbatim

- When the subagent returns, present its verdict, findings, and criteria coverage **verbatim** to the user.
- Do **not** auto-edit any story or code files unless the user explicitly asks you to apply specific fixes.
