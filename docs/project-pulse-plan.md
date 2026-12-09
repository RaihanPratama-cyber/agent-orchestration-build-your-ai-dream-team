# Project Pulse Plan

## Goal

Build Project Pulse, a small static single-page team status dashboard that shows a summary, recent activity, and a grid of project cards. The dashboard must use only local files, with no external APIs, services, fonts, images, or network dependencies. It should be easy to run locally from VS Code.

## Shared interface contract

- `app/index.html` provides semantic sections for the header, summary, recent activity, and projects, and loads `app/styles.css` and `app/project-data.json`.
- Summary cards use the classes `summary-grid`, `summary-card`, `summary-value`, and `summary-label`.
- Project cards use the class `project-card` and include name, owner, status, progress, priority, due date, and recent activity.
- `app/project-data.json` contains a `projects` array. Each project has `name`, `owner`, `status`, `progress`, `priority`, `dueDate`, and `recentActivity`.
- Status values are `On track`, `At risk`, and `Blocked`. Priority values are `High`, `Medium`, and `Low`.
- `.vscode/launch.json` contains a configuration named `Run Project Pulse Dashboard` that opens `app/index.html` in Chrome.

## Phases

### Phase 1: Plan

The Planner defines the goal, file assignments, shared class and data contract, dependencies, parallel work, risks, and validation criteria in `docs/project-pulse-plan.md`. Implementation does not start until this contract is clear.

### Phase 2: Parallel implementation

The Designer and Coder work in parallel after Phase 1 because they own different files and share the contract above.

### Phase 3: Integration and validation

The Orchestrator reviews the combined files, checks the dashboard against the brief, verifies JSON validity and local-only dependencies, and records the final handoff.

## File assignments and responsibilities

### Designer

- Owns `app/styles.css`.
- Defines the visual system: layout, spacing, typography, colors, summary cards, project cards, status and priority badges, progress bars, responsive breakpoints, visible focus states, and reduced-motion behavior.
- Must style the agreed classes without requiring changes to the Coder's files.
- Checks narrow and wide layouts for overlap, readable contrast, and clear status communication that does not rely on color alone.

### Coder

- Owns `app/index.html`, `app/project-data.json`, and `.vscode/launch.json`.
- Builds semantic, accessible HTML with a header, summary section, recent activity section, and project grid.
- Loads local data from `project-data.json`, renders summary counts and project cards, and provides a useful fallback message if the data cannot be loaded.
- Creates realistic sample projects covering every status and priority.
- Adds the `Run Project Pulse Dashboard` launch configuration pointing at `app/index.html`.
- Keeps the app static and dependency-free.

## Dependencies and parallel work

- Phase 2 depends on Phase 1: the Designer and Coder need the shared class names, data fields, status values, and file ownership before starting.
- Within Phase 2, Designer work on `app/styles.css` and Coder work on `app/index.html`, `app/project-data.json`, and `.vscode/launch.json` can run in parallel because the file scopes do not overlap.
- The Coder's rendering depends on the data fields in `app/project-data.json`; the Designer's selectors depend on the class contract, not on the final HTML file.
- Phase 3 depends on both Phase 2 tracks finishing. Final validation and handoff cannot be completed until HTML, CSS, data, and launch configuration are integrated.

## Risks and mitigations

- **Class or field mismatch:** mitigated by the shared interface contract in this plan.
- **Data fails to load:** the page shows a clear fallback message and the launch configuration supports local preview.
- **Status communicated by color only:** every status and priority is also shown as text.
- **Small-screen overflow:** responsive grid breakpoints and flexible card sizing are part of validation.

## Validation criteria

Validation is complete when all of the following are true:

1. `app/index.html` contains Project Pulse, links `styles.css`, loads `project-data.json`, and renders project cards with status, priority, progress, and recent activity.
2. `app/styles.css` styles `.dashboard` and `.project-card`, including `border-radius` and `box-shadow`, plus responsive, focus-visible, and reduced-motion rules.
3. `app/project-data.json` is valid JSON with at least three projects covering `On track`, `At risk`, and `Blocked`, and each project has name, owner, status, progress, priority, due date, and recent activity.
4. `.vscode/launch.json` is valid JSON, is named `Run Project Pulse Dashboard`, and points to `app/index.html`.
5. The dashboard has no external network dependencies and remains usable at mobile and desktop widths.
6. The Orchestrator records files, responsibilities, validation results, and next steps in the final handoff.
