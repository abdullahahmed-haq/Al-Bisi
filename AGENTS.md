# AGENTS.md — AI Working Guide

> Unified reference for any AI Coding Agent working on this project.
> Read this file fully before starting any task, and update `tracking/progress.md` when done.

## Project Map

```text
.
├── AGENTS.md              # This file: structure and rules
├── CLAUDE.md              # Imports AGENTS.md (Claude Code compatibility)
├── README.md              # Overview and entry point
├── docs/                  # Documentation, notes, explanations
│   └── project-overview.md
├── plans/                 # Plans, vision, roadmaps
│   └── roadmap.md
├── tracking/              # Progress tracking
│   └── progress.md
├── context/               # Persistent AI context
├── prompts/               # Ready-to-use prompt templates
├── assets/                # Static assets (logos, images, fonts)
└── src/
    ├── features/          # One folder per feature
    │   ├── auth/
    │   ├── booking/
    │   ├── payments/
    │   ├── tickets/
    │   ├── trips/
    │   ├── driver/
    │   └── admin/
    └── shared/            # Code shared across features
```

## Folder & File Roles

| Path | Purpose | Rule |
| --- | --- | --- |
| `README.md` | Overview and entry point | Keep quick links to all key documents |
| `AGENTS.md` | AI guide and project structure | Read first; update when the structure changes |
| `docs/` | Documentation, explanations, notes | Any guide, explanation, or technical note goes here |
| `plans/` | Plans, vision, roadmaps | Any plan or vision goes here |
| `tracking/` | Task and progress tracking | Single source of truth for work status |
| `context/` | Persistent context for the AI | Decisions, glossary, business rules — in small files |
| `prompts/` | Prompt templates | Ready to copy and reuse |
| `assets/` | Design assets | Static files only, never code |
| `src/features/` | Code organized by feature (feature-based) | Each feature is self-contained |
| `src/shared/` | Code shared by two or more features | Never put single-feature code here |

## Working Rules

1. Start every task by reading `README.md`, then `tracking/progress.md`, then only the files relevant to the task.
2. New code goes into the matching `src/features/<feature>/` folder. Each feature owns everything it needs (UI, logic, types, tests) plus a small `README.md` describing its responsibilities.
3. Code shared by two or more features goes into `src/shared/` only.
4. Do not create any code outside `src/`.
5. Keep files small, clear, and single-purpose; prefer files under 150 lines.
6. Naming: use English `kebab-case` for folders and files (e.g. `booking-flow.md`), except standard files like `README.md` and `AGENTS.md`. All documentation is written in English.
7. Do not add libraries or change project configuration without a clear reason, and document any architectural decision in `docs/` or `context/`.

## Tracking Rules

- After each completed task: add it under "Completed Tasks" as `- [x] Task — YYYY-MM-DD`.
- For tasks in progress: record them under "Current Tasks" as `- [ ] Task`.
- Any new idea or note: add it under "New Ideas & Notes" and do not act on it until approved.
- After every update: add a row at the top of the "Latest Updates" table with the date and a short summary.
- Always use `YYYY-MM-DD` for dates.

## Before Finishing Any Task

- [ ] Code lives in `src/features/<feature>/` or `src/shared/`.
- [ ] Related documentation in `docs/` is updated.
- [ ] `tracking/progress.md` is updated (completed / current / latest updates).
