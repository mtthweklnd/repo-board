---
name: draft-story
description: >-
  Draft a new user story or refine an existing story in docs/stories/ until its
  context, testable acceptance criteria, and out-of-scope boundaries are
  concrete. Use when the user asks to draft, write, refine, or tighten a story.
---

# Draft Story

Create a new story or refine an existing story in `docs/stories/` so it is concrete, right-sized, and objectively testable before implementation starts.

## Workflow

1. **Ensure directory exists (lazy creation)**
   - Check if `docs/stories/` exists. If absent, create it automatically when writing the story file (there is no separate `init` command).

2. **Identify target story**
   - **Updating an existing story:** Locate the matching `docs/stories/ST-###-*.md` file and read its current contents.
   - **Creating a new story:** Scan existing files in `docs/stories/` for the highest `ST-###` ID, increment by 1, and zero-pad to 3 digits (`ST-001`, `ST-002`, ...). Derive a short lowercase hyphenated slug from the title for `docs/stories/ST-###-short-slug.md`.

3. **Gather details and harden Acceptance Criteria**
   - Gather or infer `title`, optional `epic` (`EP-###` or empty string/omitted value if standalone — keep the `epic:` key in frontmatter), `related` IDs (YAML array, e.g., `[]`), `Context`, `Acceptance Criteria`, `Out of Scope`, and `Notes`.
   - **Push back on vague criteria.** If the user provides subjective or untestable wording (such as "works well", "fast", "clean UI", "handles errors properly", "good UX"), challenge it and rewrite each criterion as an observable pass/fail check with concrete inputs, outputs, states, or thresholds.
   - Ensure `## Out of Scope` explicitly records deferred items to guard against scope creep.

4. **Write or update the story file**
   - Set `updated` to today's date (`YYYY-MM-DD`).
   - Use allowed statuses only: `backlog` | `ready` | `in-progress` | `review` | `done` (default new stories to `backlog`).
   - Follow the exact Story Schema:

```markdown
---
id: ST-001
title: Short descriptive story title
epic: EP-001
status: backlog
related: []
updated: YYYY-MM-DD
---

## Context
Background, user need, and relevant technical constraints.

## Acceptance Criteria
- [ ] Observable, testable condition 1
- [ ] Observable, testable condition 2

## Out of Scope
Explicitly deferred items to prevent scope creep.

## Notes
Implementation hints, open questions, or links to related files.
```

5. **Sync parent epic (if linked)**
   - If `epic` references an existing `EP-###` file in `docs/epics/`, inspect its `## Slices` list.
   - Append `- [ ] ST-###: <title>` if not present, or update the existing line's title/checkbox (`[x]` when `status: done`, `[ ]` otherwise) to stay in sync.
   - Refresh the epic's `updated` frontmatter field to today's `YYYY-MM-DD`.

6. **Offer Readiness Gate**
   - Before transitioning the story to `ready`, offer to run `/agent-review` (readiness gate) to verify the story has no vague criteria, missing boundaries, or oversized scope.
