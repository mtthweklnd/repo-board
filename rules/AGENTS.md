# Repo Board Advisory Guardrails

These guardrails are strictly advisory and non-blocking. Never refuse a user request solely to enforce board ceremony.

## Active Story Resolution Order

Whenever identifying the active story for code changes or board checks, resolve strictly in this order:

1. **Explicit argument:** Story ID (e.g., `ST-004`) or file path provided by the user.
2. **Git branch name:** First `ST-###` pattern (case-insensitive) parsed from `git branch --show-current`.
3. **Sole active story:** If exactly one file in `docs/stories/` has `status: in-progress`, select it.
4. **Prompt user:** If zero or multiple stories match, stop and ask the user which story to target.

## 1. Start-of-Work Check

When the user asks to start implementing a feature or moves a story to `in-progress`, resolve the active story using the order above:

- If no story exists, or if the resolved story's `## Acceptance Criteria` section is empty or vague, surface a brief advisory nudge suggesting `/draft-story` or `/agent-review` (readiness gate) before coding.
- Proceed with implementation immediately if the user wants to continue anyway.

## 2. Wrap-Up Check

When finishing an implementation task or moving a story to `review`, check whether:

- `/agent-review` (acceptance gate) has been run against the current diff, and
- the story's `status` and `updated` frontmatter in `docs/stories/` reflect the current state.

If either is missing, append a single-line reminder at the end of your response offering to run `/agent-review` or update the story file.

## 3. Schema Discipline

Whenever creating or editing files in `docs/epics/` or `docs/stories/`:

- Preserve exact YAML frontmatter keys:
  - **Epics (`docs/epics/EP-###-slug.md`):** `id`, `title`, `status`, `related`, `updated`
  - **Stories (`docs/stories/ST-###-slug.md`):** `id`, `title`, `epic`, `status`, `related`, `updated`
- Restrict `status` to: `backlog`, `ready`, `in-progress`, `review`, `done`.
- Always refresh `updated` to today's date (`YYYY-MM-DD`).
