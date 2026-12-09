# Kakcent — greenfield project documentation

**Status:** Sprint 0 draft for product-owner review, 2026-11-10. No repository, database, deployment, or application implementation is asserted by these documents.

## Source of truth

- `software-requirements-specification.md`: functional requirements FR-01–FR-15 and nonfunctional requirements; full scope retained.
- `requirements-governance.md`: scope decisions and change control.
- `system-architecture.md`, `database-migration-strategy.md`: proposed greenfield technical baseline.
- `project-structure.md`: folder layout and the import rules enforced by ESLint.
- `design-system.md`: tokens, typography, components and UI patterns for all interface work.
- `implementation-roadmap.md`, `initial-backlog.md`: milestone plan and Sprint 0.
- `decision-log.md`: unresolved product/architecture decisions; **proposals are not approvals**.
- `documentation-review.md`: audit, transformation and verification evidence.
- `tooling-setup-plan.md`: step-by-step plan for hosting, email, monitoring, analytics, bot protection and backups on free plans, and the options for protecting `main`.
- `system-overview.md`: actors, use cases, user flows and the database ERD, for presenting the project.

## Project stance

Kakcent is a **new standalone application**, not a migration, fork, or rebrand of Finora. Previous Finora-specific defects, reconciliation tasks, and migration requirements are removed from active Kakcent delivery scope. Original legacy review notes are retained only as a non-actionable historical reference in `legacy-code-stabilization.md`.

## Version control

Copy these files into the future Kakcent repository under `docs/`, review and approve in a pull request, and link that PR to Linear KAK-5. No GitHub repository or PR has been created as part of this documentation package.
