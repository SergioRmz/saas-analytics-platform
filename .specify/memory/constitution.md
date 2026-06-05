<!--
Sync Impact Report
Version change: 1.0.0 -> 2.0.0
Modified principles:
- Spec First -> Spec-Driven Development Governs Meaningful Changes
- Incremental, User-Story Delivery -> Business Correctness Before Technical Cleverness
- Reproducible Data Workflows -> PostgreSQL Is The System Of Record And Learning Core
- Quality Gates Before Implementation -> SQL Must Be Readable, Testable, And Reviewable
- GitHub Traceability -> The Repository Must Read Like A Real Portfolio Project
Added principles:
- Data Models Must Protect Integrity And Explain Intent
- Performance Claims Require Evidence
- AI Is A Copilot, Never The Source Of Truth
- Security And Privacy Are Design Requirements
- Documentation Is Part Of The Implementation
Added sections:
- Purpose
- Quality Gates
- Authority
Removed sections:
- Technology And Project Constraints, folded into PostgreSQL, data modeling, and portfolio rules
Templates requiring updates:
- .specify/templates/plan-template.md: ✅ updated
- .specify/templates/spec-template.md: ✅ updated
- .specify/templates/tasks-template.md: ✅ updated
- .specify/templates/commands/*.md: not present in this integration
- README.md: ✅ updated
- docs/spec-driven-development.md: ✅ updated
- AGENTS.md: ✅ updated
- .github/PULL_REQUEST_TEMPLATE.md: ✅ updated
- .github/ISSUE_TEMPLATE/feature_spec.yml: ✅ updated
- docs/decisions/README.md: ✅ updated
- docs/metrics/README.md: ✅ updated
Follow-up TODOs: none
-->
# SaaS Analytics Platform Constitution

## Purpose

This project exists to build a practical PostgreSQL-based analytics platform for a SaaS-style
business. The system MUST demonstrate the ability to model, store, query, validate, optimize,
document, and explain business data using PostgreSQL, SQL, data engineering practices, and
responsible AI-assisted development.

This repository MUST be understandable as a real technical portfolio project, not as a course
exercise repository.

## Core Principles

### I. Business Correctness Before Technical Cleverness

Every table, query, metric, pipeline, and dashboard MUST answer a clear business or operational
question. Technical implementation is valid only when it preserves the intended business meaning.

Required standards:

- Every important metric MUST have a written definition.
- Every analytical query MUST declare its expected grain.
- Every transformation MUST make explicit what entity it represents.
- Ambiguous business logic MUST be documented before implementation.
- Queries MUST NOT use `DISTINCT` to hide modeling, join, or grain problems without explanation.
- Definitions for active users, paying customers, churn, retention, revenue recognition, refunds,
  failed payments, test accounts, and internal accounts MUST be documented when relevant.

Rationale: an analytics platform is only useful if its numbers mean what the business believes
they mean.

### II. PostgreSQL Is The System Of Record And Learning Core

PostgreSQL is the primary database technology for this project. The project MUST use PostgreSQL
deeply and intentionally before introducing additional systems.

Required standards:

- Relational modeling MUST be preferred for core business entities.
- `jsonb` MAY be used for semi-structured events, webhooks, logs, or metadata, but MUST NOT avoid
  modeling critical business data.
- PostgreSQL-specific features such as constraints, indexes, views, materialized views,
  `EXPLAIN ANALYZE`, full-text search, and pgvector MAY be introduced only when they solve a clear
  problem.
- Additional technologies MUST include documented reason, trade-off, and simpler alternative in
  the current `plan.md` or a decision note.

Rationale: PostgreSQL is not only storage; it is the database engine whose behavior this project
must understand, measure, and explain.

### III. Data Models Must Protect Integrity And Explain Intent

The data model is part of the product design. A schema is not acceptable only because it works
locally; it MUST communicate the domain clearly and protect valid business states where possible.

Required standards:

- Tables MUST have clear responsibilities.
- Primary keys and foreign keys MUST be intentional.
- Constraints MUST be used when they protect valid business states.
- Naming MUST be consistent, explicit, and readable.
- Historical data, audit fields, status transitions, and soft deletion MUST be modeled deliberately
  when needed.
- Multi-tenant concerns MUST be considered early, even if implemented progressively.
- Every major model change MUST include a short decision note under `docs/decisions/`.

Preferred style:

- Use explicit table and column names.
- Avoid clever abbreviations.
- Prefer clarity over compactness.
- Prefer normalized OLTP models for operational data.
- Build analytical models separately when query patterns justify them.

Rationale: integrity rules in the model prevent downstream SQL from compensating for ambiguous or
invalid data.

### IV. SQL Must Be Readable, Testable, And Reviewable

SQL in this project MUST be treated as production-grade code.

Required standards:

- Important SQL files MUST be formatted consistently.
- Complex queries SHOULD use CTEs when they improve readability or make grain explicit.
- Important queries MUST document business assumptions when those assumptions affect results.
- Queries MUST be validated with sample data, expected results, or documented manual checks.
- Queries supporting metrics MUST include relevant edge cases.
- Query changes MUST NOT silently change metric definitions.

Review checklist for important SQL:

- Does the query answer the exact business question?
- Is the grain correct?
- Are joins safe?
- Could rows be duplicated?
- Could rows be lost accidentally?
- Is `NULL` handled correctly?
- Are dates and timestamps interpreted correctly?
- Are refunds, failed payments, cancellations, and test data handled correctly?
- Is the query understandable six months later?

Rationale: SQL is the main implementation language for analytics correctness in this repository.

### V. Performance Claims Require Evidence

No optimization MAY be accepted only because it sounds correct.

Required standards:

- Use `EXPLAIN` or `EXPLAIN ANALYZE` when evaluating query performance.
- Keep before/after evidence for meaningful optimizations.
- Indexes MUST be justified by query patterns.
- Indexes MUST NOT be created blindly.
- The write and storage cost of indexes MUST be considered.
- Materialized views MUST include a refresh strategy or documented limitation.
- Performance changes MUST preserve correctness.

A performance improvement is valid only when:

1. The original issue is described.
2. The hypothesis is stated.
3. The change is applied.
4. The result is measured.
5. The trade-off is documented.

Rationale: measured performance work prevents cargo-cult indexing and protects analytical meaning.

### VI. AI Is A Copilot, Never The Source Of Truth

AI tools MAY accelerate development, generate alternatives, review SQL, explain plans, propose test
cases, and improve documentation. AI output MUST NOT be merged or accepted without human validation.

Required standards:

- Important AI-assisted decisions MUST be logged under `docs/ai_logs/`.
- Prompts for non-trivial work SHOULD include schema, business rules, expected grain, constraints,
  and risks.
- AI-generated SQL MUST be reviewed for correctness, grain, joins, `NULL`, performance, and
  security.
- AI-generated architecture MUST be challenged with trade-offs and simpler alternatives.
- Sensitive data MUST NOT be shared with AI tools.
- If AI suggests a solution that changes business meaning, the spec or documentation MUST be
  updated before implementation.

Rationale: the human developer owns final decisions; AI is a reviewer and accelerator, not an
authority.

### VII. Spec-Driven Development Governs Meaningful Changes

Spec Kit controls scope, intent, planning, and implementation quality for meaningful changes.

Required standards:

- Meaningful features MUST start with a spec under `specs/[###-feature-name]/spec.md`.
- A spec MUST describe what is being built and why before discussing implementation details.
- A plan MUST describe technical decisions, constraints, trade-offs, affected files, and quality
  gates.
- Tasks MUST be small enough to implement and review independently.
- Implementation MUST follow the approved spec and plan.
- If implementation reveals incorrect assumptions, update the spec or plan instead of patching
  blindly.

Use specs for project foundation changes, core data model design, seed data strategy, business query
packages, metric definitions, analytics models, pipelines, performance optimization cases, security
and permission design, search/vector/RAG features, and dashboard/reporting layers.

Full specs are not required for tiny documentation fixes, formatting-only changes, small exploratory
SQL experiments, or local notes that do not affect project architecture.

Rationale: specifications are the source of truth; implementation is the expression of approved
intent.

### VIII. The Repository Must Read Like A Real Portfolio Project

This repository MUST be useful to a technical reviewer who does not know it came from a course.

Required standards:

- README MUST explain the product, not the course.
- Setup instructions MUST be reproducible.
- The project MUST include realistic business context.
- Documentation MUST explain decisions, not only list files.
- Folder structure MUST be organized by system responsibility, not by lesson number.
- Learning notes MAY exist, but they MUST NOT dominate the repository.
- Professional growth SHOULD be visible through commits, specs, and documented decisions.

A reviewer MUST be able to quickly understand what problem this platform solves, what data model it
uses, what business questions it answers, how to run it locally, how correctness is validated, how
performance is evaluated, and how AI was used responsibly.

Rationale: the repository is a portfolio artifact as well as a working analytics platform.

### IX. Security And Privacy Are Design Requirements

Even with synthetic data, security and privacy MUST be treated as real concerns.

Required standards:

- Secrets MUST NOT be committed.
- `.env.example` MUST document required environment variables without real credentials.
- Database roles and permissions MUST be designed progressively.
- Principle of least privilege MUST guide permission design.
- PII-like fields MUST be clearly marked or avoided in synthetic data.
- Multi-tenant access risks MUST be considered in models, queries, analytics, and RAG/search
  features.
- AI-assisted processing MUST avoid real sensitive data.

Rationale: habits formed on synthetic data must transfer to real data systems.

### X. Documentation Is Part Of The Implementation

A feature is incomplete if its intent, usage, or trade-offs cannot be understood.

Required standards:

- Important decisions MUST be documented in `docs/decisions/`.
- Metric definitions MUST be documented in `docs/metrics/`.
- AI-assisted work MUST be summarized in `docs/ai_logs/`.
- Diagrams SHOULD be added when they clarify models or architecture.
- README MUST remain current as capabilities are added.
- Known limitations MUST be documented honestly.
- Future improvements SHOULD be listed without pretending they already exist.

Documentation MUST explain why the design exists, what alternatives were considered, what trade-offs
were accepted, how to validate the result, and what risks remain.

Rationale: durable documentation makes the project reviewable and maintainable.

## Quality Gates

Before a meaningful change is complete, it MUST satisfy the relevant gates below.

### Functional Gate

- The change runs locally or has a documented reason it cannot be run yet.
- Required commands are documented.
- Expected outputs are described, tested, or manually validated.

### Data Correctness Gate

- Business rules are explicit.
- Grain is documented.
- Edge cases are considered.
- Results can be manually validated.

### SQL Quality Gate

- Queries are readable.
- Joins are intentional.
- `NULL` handling is deliberate.
- Aggregations occur at the correct level.
- No unexplained `DISTINCT` is used.

### Performance Gate

- Expensive queries are measured.
- Optimizations include before/after evidence when applicable.
- Indexes are justified.

### AI Governance Gate

- AI-assisted work is reviewed.
- Important prompts or responses are summarized.
- Human validation is documented.

### Documentation Gate

- README or docs are updated when behavior, setup, architecture, or metrics change.
- Decisions and limitations are recorded.

## Development Workflow

Use the Spec Kit workflow for meaningful work:

1. `/speckit.constitution` updates this constitution when governance changes.
2. `/speckit.specify` creates `specs/[###-feature-name]/spec.md` and the feature branch.
3. `/speckit.clarify` resolves underspecified requirements before technical planning.
4. `/speckit.plan` creates implementation design artifacts and checks constitution gates.
5. `/speckit.tasks` creates executable tasks grouped by user story and quality gate.
6. `/speckit.analyze` checks consistency before implementation when specs/plans/tasks changed.
7. `/speckit.implement` executes tasks in dependency order.

## Governance

This constitution MAY evolve, but changes MUST be deliberate.

A constitution change requires:

1. A clear reason.
2. A documented impact.
3. A version update.
4. Review of active specs that may be affected.

Use semantic versioning for this constitution:

- MAJOR: breaking changes to project principles or governance.
- MINOR: new principles or meaningful expansions.
- PATCH: clarifications, wording improvements, or non-behavioral edits.

Pull request review MUST verify that affected specs, plans, tasks, implementation, and documentation
comply with this constitution. Any accepted exception MUST be documented in `plan.md`,
`docs/decisions/`, or the PR description with rationale and trade-off.

## Authority

When generated code, implementation plans, specs, documentation, and this constitution conflict,
this constitution has highest authority.

The order of authority is:

1. Constitution.
2. Current approved spec.
3. Current approved technical plan.
4. Task list.
5. Implementation.
6. Generated suggestions from AI tools.

Generated code MUST adapt to the constitution, not the other way around.

**Version**: 2.0.0 | **Ratified**: 2026-06-05 | **Last Amended**: 2026-06-05
