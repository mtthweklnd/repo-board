---
name: create-slices
description: >-
  Shape a new epic in docs/epics/ and break down an epic into thin,
  independently deliverable vertical story slices in docs/stories/. Use when
  the user wants to frame an epic, stress-test epic assumptions, slice a
  feature, or decompose work into reviewable stories.
---

# Create Slices

Shape or load an epic in `docs/epics/` and decompose it into thin, independently deliverable vertical story slices in `docs/stories/`.

## Workflow

1. **Ensure directories exist (lazy creation)**
   - On write, automatically create `docs/epics/` and `docs/stories/` if either is missing.

2. **Load or shape the target epic**
   - **Existing, well-framed epic** (or when the user explicitly asks to skip shaping): Read `docs/epics/EP-###-*.md`, review its `## Goal`, `## Scope`, and existing `## Slices`, and proceed to Step 3.
   - **New or under-specified epic — Pre-Epic Shaping:**
     - Scan `docs/epics/` and `docs/stories/` for overlapping, related, or previously deferred work so prior art surfaces early.
     - Spar conversationally — ask one high-leverage question at a time rather than dumping an intake form:
       - **Frame the problem before solutions:** When the user leads with a solution, ask what user or system problem it solves and express `## Goal` as an observable outcome rather than an output.
       - **Push past the first idea:** Acknowledge the initial direction, then surface 2–3 distinct alternatives (including simpler or subtractive options) and distinguish real constraints from unexamined conventions.
       - **Test the riskiest assumption:** Name the single assumption that would invalidate the epic if wrong, and ask whether a tiny validation or spike slice should run first.
       - **Capture parked ideas:** Collect interesting deferred ideas as explicit exclusions in `## Scope` (each with a brief *why* rationale) so good ideas are preserved without inflating scope.
     - **Shaping gate:** Confirm the framed outcome, riskiest assumption, and scope boundaries (including parked ideas) with the user before proposing slices.
     - For a new epic, scan `docs/epics/` for the highest `EP-###` ID, increment by 1, and zero-pad to 3 digits (`EP-001`, `EP-002`, ...), and note any `related` IDs.

3. **Propose vertical slices**
   - Break the epic into **vertical slices** that each deliver observable end-to-end value rather than horizontal technical layers (avoid slices like "create database schema", "build backend API", "wire up frontend").
   - Apply the cut test to keep each slice reviewable in a single PR: if cutting a capability still delivers core end-to-end value, defer it to a later slice.
   - Order slices from the thinnest foundational end-to-end path ("walking skeleton")—or a small validation spike first if shaping surfaced a high-risk unknown—to incremental enhancements.
   - For each proposed slice, show its title, core user/system outcome, and initial behavioral acceptance criteria summary.

4. **Confirm slices with the user**
   - Present the proposed slice plan and ask the user to confirm, reorder, split, merge, or adjust slices **before** writing story files.

5. **Write the epic and story files**
   - After user confirmation:
     - Determine the next sequential `ST-###` ID from the highest existing ID in `docs/stories/` (zero-padded to 3 digits) and assign consecutive IDs to the new slices.
     - Create each `docs/stories/ST-###-short-slug.md` using the exact Story Schema with `epic: EP-###`, `status: backlog`, `related: []`, and `updated: YYYY-MM-DD`, populating concrete `Context`, behavioral `Acceptance Criteria` checklist items (happy path plus key error, edge, and negative cases), `Out of Scope` entries with brief *why* rationale, and `Notes` (including any architectural-insurance constraints and `[blocking]` / `[non-blocking]` open questions).
     - Write or update `docs/epics/EP-###-short-slug.md` using the exact Epic Schema, recording concrete inclusions and exclusions/parked ideas (with rationale) in `## Scope`, populating `## Slices` with `- [ ] ST-###: <story title>` entries, and refreshing `updated: YYYY-MM-DD`.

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
Observable user or system outcome this epic achieves and why it matters.

## Scope
Concrete inclusions and explicit exclusions/parked ideas (with brief rationale).

## Slices
- [ ] ST-001: First vertical slice
- [ ] ST-002: Second vertical slice
```

6. **Next steps**
   - Summarize the created/updated epic and story file paths, and offer to refine the first slice with `/draft-story` or audit it with `/agent-review` (readiness gate).
