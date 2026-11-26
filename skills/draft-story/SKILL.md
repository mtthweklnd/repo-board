---
name: draft-story
description: >-
  Draft a new user story or refine an existing story in docs/stories/ until its
  context, behavioral acceptance criteria, and out-of-scope boundaries are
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

3. **Gather details and harden Acceptance Criteria & Scope**
   - Gather or infer `title`, optional `epic` (`EP-###` or empty string/omitted value if standalone — keep the `epic:` key in frontmatter), `related` IDs (YAML array, e.g., `[]`), `Context`, `Acceptance Criteria`, `Out of Scope`, and `Notes`. Ask one high-leverage question at a time rather than dumping a full intake list upfront.
   - **Harden Acceptance Criteria:**
     - Push back on vague or subjective wording ("works well", "fast", "clean UI", "handles errors properly", "good UX") and rewrite each item as an observable pass/fail check with concrete inputs, outputs, states, or thresholds.
     - Describe **observable behavior rather than internal implementation** (avoid prescribing specific internal helpers, schemas, or UI widgets unless they are the requirement).
     - Cover the **happy path**, **error and edge states**, and relevant **negative cases** (what must not happen).
   - **Harden Scope & Notes:**
     - In `## Out of Scope`, record deferred items alongside a brief *why* rationale (e.g., deferred to a later slice, separate epic, premature complexity) to guard against scope creep.
     - In `## Notes`, capture implementation hints, **architectural-insurance** constraints (future capabilities out of scope now that the design should still accommodate), and tag any open questions as `[blocking]` (must resolve before coding starts) or `[non-blocking]` (safe to resolve during implementation).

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
- [ ] Observable happy-path behavior with concrete inputs/outputs
- [ ] Error or edge-state behavior (e.g., invalid input, empty state)
- [ ] Negative case (what must not happen)

## Out of Scope
- Deferred item — brief rationale (e.g., handled in a later slice)

## Notes
- Architectural insurance: future capability to avoid blocking
- [blocking] Open question that must be answered before coding
- [non-blocking] Open question safe to resolve during implementation
```

5. **Sync parent epic (if linked)**
   - If `epic` references an existing `EP-###` file in `docs/epics/`, inspect its `## Slices` list.
   - Append `- [ ] ST-###: <title>` if not present, or update the existing line's title/checkbox (`[x]` when `status: done`, `[ ]` otherwise) to stay in sync.
   - Refresh the epic's `updated` frontmatter field to today's `YYYY-MM-DD`.

6. **Offer Readiness Gate**
   - Before transitioning the story to `ready`, offer to run `/agent-review` (readiness gate) to verify the story has no vague criteria, missing boundaries, or oversized scope.
