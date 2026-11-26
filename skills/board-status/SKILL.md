---
name: board-status
description: >-
  Summarize current Kanban workflow status from docs/epics/ and docs/stories/
  and flag board hygiene issues (WIP limits, missing acceptance criteria, stale
  items, broken references). Use when the user asks for board status, work in
  progress, backlog overview, or Kanban hygiene checks.
---

# Board Status

Inspect `docs/epics/*.md` and `docs/stories/*.md` to present a concise Kanban status summary and flag workflow hygiene issues.

## Workflow

1. **Discover work items**
   - Check `docs/epics/` and `docs/stories/`.
   - If neither directory exists or both contain no Markdown files, report that the board is currently empty and suggest starting with `/create-slices` or `/draft-story`.
   - Parse YAML frontmatter (`id`, `title`, `epic`, `status`, `related`, `updated`) and inspect `## Acceptance Criteria` and `## Slices` sections across all epic and story files.

2. **Summarize Epics and Stories**
   - **Epics summary** (if any exist): List each epic's `id`, `title`, `status`, slice progress (e.g., `2/5 done` based on linked stories), and `updated` date.
   - **Stories by status:** Group all stories strictly in Kanban flow order:
     1. `in-progress`
     2. `review`
     3. `ready`
     4. `backlog`
     5. `done`
   - For each story, display `id`, `title`, linked `epic` (or `—` if standalone), and `updated` date. Omit empty status groups or note `(none)` cleanly.

3. **Flag Flow Hygiene Issues**
   Check for and report every applicable issue in a dedicated **Hygiene Warnings** section (or state `None` if clean):
   - **WIP limit warning:** More than one story currently has `status: in-progress`.
   - **Missing Acceptance Criteria:** Any `ready` or `in-progress` story is missing a `## Acceptance Criteria` heading or has no checklist items (`- [ ]` / `- [x]`) underneath it.
   - **Stale active work:** Any `in-progress` or `review` story whose `updated` date is older than 7 days relative to today (report the date and age in days).
   - **Broken references:**
     - A story's `epic` field references an `EP-###` ID with no matching file in `docs/epics/`.
     - Any ID listed in `related` (on an epic or story) has no matching file in `docs/epics/` or `docs/stories/`.
     - An epic's `## Slices` checklist references an `ST-###` ID with no matching file in `docs/stories/`.
   - **Schema drift:** Any epic or story with an invalid `status` (outside `backlog`, `ready`, `in-progress`, `review`, `done`) or missing required frontmatter fields.
