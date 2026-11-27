# Repo Board

<p align="center">
  <img src="assets/logo.svg" alt="Repo Board" width="125" />
</p>

An opinionated, local-only Antigravity plugin for Kanban-style Agile delivery and the planning-to-code handoff. Work items live as versioned Markdown + YAML files directly under `docs/` in your repository—no external issue tracker or MCP integration required.

## Included Components

### Skills
- `/draft-story` — Draft a new story or refine an existing one in `docs/stories/` with observable behavioral acceptance criteria (happy, error/edge, and negative cases), rationalized out-of-scope boundaries, and `[blocking]` / `[non-blocking]` open questions.
- `/create-slices` — Shape a new or under-specified epic (problem framing, assumption testing, parked ideas) and decompose it into thin, independently deliverable vertical story slices in `docs/stories/`.
- `/agent-review` — Resolve the active story and dispatch the 0-context read-only `agent-review` subagent for pre-code readiness or post-code acceptance audits.
- `/board-status` — Summarize Kanban flow across `docs/epics/` and `docs/stories/` and surface flow hygiene warnings (WIP limits, missing criteria, stale items, broken links).

### Subagent
- `agent-review` (`agents/agent-review.md`) — Fresh 0-context, read-only audit subagent restricted to file inspection and read-only Git commands. Produces structured `PASS` / `PASS_WITH_WARNINGS` / `BLOCKED` verdicts.

### Rules
- `rules/AGENTS.md` — Always-on, strictly non-blocking advisory guardrails for start-of-work readiness nudges, wrap-up review/status reminders, active story resolution, and YAML frontmatter schema discipline.

## Target Repository Layout

Work items are created lazily under `docs/` on the first write by `/draft-story` or `/create-slices` (no `init` step needed):

```text
docs/
├── epics/
│   └── EP-001-short-slug.md
└── stories/
    └── ST-001-short-slug.md
```

Allowed statuses: `backlog` | `ready` | `in-progress` | `review` | `done`.

## Validation & Local Installation

```bash
# Validate plugin manifest, skills, rules, and subagent definitions
agy plugin validate --strict .

# Install locally for testing
agy plugin install .

# Verify installation
agy plugin list --json
```
