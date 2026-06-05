# Spec-Driven Development

This project uses GitHub Spec Kit for spec-driven development with the OpenCode integration.

The project constitution is the highest-authority artifact for meaningful work. It turns Spec Kit
from a generic workflow into a PostgreSQL analytics workflow focused on business correctness,
data integrity, SQL quality, measured performance, AI governance, security, and portfolio-grade
documentation.

## Installed Tooling

- Spec Kit CLI: `specify 0.8.14`
- Agent integration: `opencode`
- Context file: `AGENTS.md`
- Git extension: enabled with sequential branch numbering
- Branch format: `###-kebab-case-feature-name`

## Repository Artifacts

- `.specify/`: Spec Kit scripts, templates, workflow metadata, and project constitution.
- `.opencode/commands/`: OpenCode slash commands for `/speckit.*` workflows.
- `specs/`: generated feature specifications, plans, research, contracts, quickstarts, and tasks.
- `.github/`: GitHub issue and pull request templates aligned to Spec Kit traceability.
- `docs/decisions/`: decision notes for important model, architecture, and trade-off choices.
- `docs/metrics/`: metric definitions, formulas, grain, date logic, and inclusions/exclusions.
- `docs/ai_logs/`: summaries of non-trivial AI-assisted work and human validation.

## Standard Workflow

1. Establish or update governance with `/speckit.constitution`.
2. Create a feature specification with `/speckit.specify <feature description>`.
3. Clarify open questions with `/speckit.clarify` before planning.
4. Create the implementation plan with `/speckit.plan <technical constraints>`.
5. Generate tasks with `/speckit.tasks`.
6. Run `/speckit.analyze` when specs, plans, or tasks need a consistency check.
7. Implement with `/speckit.implement`.
8. Optionally convert tasks to GitHub issues with `/speckit.taskstoissues` when the repository remote is a GitHub URL.

## GitHub Conventions

- Open feature work from a Spec Kit branch, for example `001-add-revenue-metrics`.
- Keep specs under `specs/[###-feature-name]/` and reference that directory in the PR.
- Use pull requests as the review boundary for spec, plan, tasks, implementation, and documentation changes.
- Include verification commands and results in the PR description.
- Use GitHub issues for actionable tasks only when they map back to generated `tasks.md` items.
- Do not create GitHub issues from `/speckit.taskstoissues` unless `origin` points to the intended GitHub repository.

## Feature Directory Checklist

Each feature should contain the relevant generated artifacts:

- `spec.md`: user stories, functional requirements, assumptions, and success criteria.
- `plan.md`: technical context, constitution check, project structure, and implementation strategy.
- `research.md`: decisions and alternatives for uncertain technical choices.
- `data-model.md`: data entities and relationships when data changes are in scope.
- `contracts/`: API, schema, or external interface contracts when applicable.
- `quickstart.md`: manual validation flow for the feature.
- `tasks.md`: ordered implementation tasks grouped by user story.

## Constitution Quality Rules

A high-quality constitution in this repo must be declarative, testable, and enforceable through
Spec Kit artifacts. Each meaningful feature should make the following explicit:

- Business question and expected grain.
- Metric definitions and data inclusions/exclusions.
- PostgreSQL decisions and trade-offs for any additional technology.
- Data model intent, integrity constraints, and tenant/privacy risks.
- SQL review expectations for joins, `NULL`, aggregation level, and `DISTINCT` usage.
- Performance evidence for expensive queries, indexes, and materialized views.
- AI usage summary and human validation for non-trivial AI assistance.
- Documentation updates for decisions, metrics, limitations, and validation steps.

## Quality Gates

- Functional gate: local run or documented limitation, commands, and expected output.
- Data correctness gate: explicit business rules, grain, edge cases, and manual validation path.
- SQL quality gate: readable SQL, intentional joins, deliberate `NULL`, correct aggregation level.
- Performance gate: `EXPLAIN` or `EXPLAIN ANALYZE` evidence when optimization is claimed.
- AI governance gate: reviewed AI output and summarized important prompts/responses.
- Documentation gate: README/docs updated when behavior, setup, architecture, or metrics change.

## Local Notes

- `.env` and `.env.*` are ignored; keep only `.env.example` templates in Git.
- If OpenCode was already running before Spec Kit commands were added, restart OpenCode so project commands are reloaded.
