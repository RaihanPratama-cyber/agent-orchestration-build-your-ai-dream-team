# Project Pulse AI Dream Team

Project Pulse is a small, static, single-page team status dashboard. The repository defines a focused multi-agent team in `.github/agents/`: an Orchestrator, Planner, Designer, and Coder. The Orchestrator leads the team, while the Planner, Designer, and Coder are specialists with separate responsibilities and file scopes.

## Orchestrator

- **Role:** Orchestrator
- **Model:** Claude Opus 5.5 (copilot)
- **Agent definition:** `.github/agents/orchestrator.agent.md`
- **Primary responsibility:** Coordinate the work, delegate tasks to the Planner, Designer, and Coder, keep each specialist within its assigned file scope, combine their results, resolve conflicts, validate the integrated dashboard, and prepare the final handoff.
- **Main outputs:** Sequenced delegation, dependency decisions, validation of `docs/project-pulse-plan.md`, `app/index.html`, `app/styles.css`, `app/project-data.json`, and `.vscode/launch.json`, and `docs/final-handoff.md`.

## Planner

- **Role:** Planner
- **Model:** Claude Opus 5.5 (copilot)
- **Agent definition:** `.github/agents/planner.agent.md`
- **Primary responsibility:** Break the Project Pulse brief into a practical delivery plan with phases, task order, dependencies, file assignments, parallel work, risks, and validation criteria.
- **Main output:** `docs/project-pulse-plan.md`.

## Designer

- **Role:** Designer
- **Model:** Gemini 3.7 Flash (copilot)
- **Agent definition:** `.github/agents/designer.agent.md`
- **Primary responsibility:** Define and implement the visual direction for Project Pulse, including layout, typography, spacing, colors, summary cards, progress indicators, responsive behavior, visible focus states, and reduced-motion support.
- **Main output:** `app/styles.css`, with the HTML class contract in `app/index.html` preserved.

## Coder

- **Role:** Coder
- **Model:** GPT-5.5 (copilot)
- **Agent definition:** `.github/agents/coder.agent.md`
- **Primary responsibility:** Implement the semantic dashboard structure, local sample data, and VS Code launch configuration. The Coder owns the markup, data shape, fetch behavior, fallback behavior, and browser launch setup.
- **Main outputs:** `app/index.html`, `app/project-data.json`, and `.vscode/launch.json`.

## How the agents work together

1. The Orchestrator reads the Project Pulse brief and assigns the first task to the Planner.
2. The Planner creates `docs/project-pulse-plan.md` before implementation begins, because the plan defines the shared HTML structure, class names, data fields, file ownership, and validation criteria.
3. After the plan is approved, the Designer and Coder can work in parallel: the Designer works in `app/styles.css`, while the Coder works in `app/index.html`, `app/project-data.json`, and `.vscode/launch.json`. Separate file scopes prevent avoidable merge conflicts.
4. The shared contract keeps parallel work compatible. The Coder uses the agreed semantic sections and class names, the Designer styles those classes, and both use the same project fields: name, owner, status, progress, priority, and due date.
5. The Orchestrator reviews the combined result, checks that the page works without external services or network dependencies, verifies responsive and accessibility behavior, and records the outcome and next steps in `docs/final-handoff.md`.

The Planner works first because implementation depends on the plan. Designer and Coder work can proceed in parallel after the interface contract is fixed. Final integration and handoff depend on both implementation tracks, so the Orchestrator performs that review last.
