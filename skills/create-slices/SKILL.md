---
name: create-slices
description: >-
  Create a new epic in docs/epics/ or break down an existing epic into thin,
  independently deliverable vertical story slices in docs/stories/. Use when
  the user wants to plan an epic, slice a feature, or decompose work into
  reviewable stories.
---

# Create Slices

Create or load an epic in `docs/epics/` and decompose it into thin, independently deliverable vertical story slices in `docs/stories/`.

## Workflow

1. **Ensure directories exist (lazy creation)**
   - On write, automatically create `docs/epics/` and `docs/stories/` if either is missing.

2. **Create or load the target epic**
   - **Existing epic:** Read `docs/epics/EP-###-*.md` and review its `## Goal`, `## Scope`, and any existing `## Slices`.
   - **New epic:** Scan `docs/epics/` for the highest `EP-###` ID, increment by 1, and zero-pad to 3 digits (`EP-001`, `EP-002`, ...). Gather or confirm `title`, `## Goal` (user/system outcome and why it matters), `## Scope` (concrete inclusions and exclusions), and any `related` IDs.

3. **Propose vertical slices**
   - Break the epic into **vertical slices** that each deliver observable end-to-end value rather than horizontal technical layers (avoid slices like "create database schema", "build backend API", "wire up frontend").
   - Size each slice so it can be implemented, tested, and reviewed in a single PR.
   - Order slices from thinnest foundational end-to-end path ("walking skeleton") to incremental enhancements.
   - For each proposed slice, briefly show its proposed title, core user/system outcome, and initial acceptance criteria summary.

4. **Confirm slices with the user**
   - Present the proposed slice plan and ask the user to confirm, reorder, split, merge, or adjust slices **before** writing story files.

5. **Write the epic and story files**
   - After user confirmation:
     - Determine the next sequential `ST-###` ID from the highest existing ID in `docs/stories/` (zero-padded to 3 digits) and assign consecutive IDs to the new slices.
     - Create each `docs/stories/ST-###-short-slug.md` using the exact Story Schema with `epic: EP-###`, `status: backlog`, `related: []`, and `updated: YYYY-MM-DD`, populating concrete initial `Context`, testable `Acceptance Criteria` checklist items, `Out of Scope`, and `Notes`.
     - Write or update `docs/epics/EP-###-short-slug.md` using the exact Epic Schema, populating `## Slices` with `- [ ] ST-###: <story title>` entries and refreshing `updated: YYYY-MM-DD`.

### Epic Schema

```markdown
---
id: EP-001
title: Short descriptive epic title
status: backlog
related: []
updated: YYYY-MM-DD
---

## Goal
What user or system outcome this epic achieves and why it matters.

## Scope
Concrete boundaries of what is included and excluded.

## Slices
- [ ] ST-001: First vertical slice
- [ ] ST-002: Second vertical slice
```

6. **Next steps**
   - Summarize the created/updated epic and story file paths, and offer to refine the first slice with `/draft-story` or audit it with `/agent-review` (readiness gate).
