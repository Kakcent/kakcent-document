# Kakcent documentation

**កាក់សេន (Kakcent)** is a Khmer-first personal finance app for Cambodia. It keeps dollars
and riel side by side, works on a phone like an app (PWA), and shows what is really left
to spend today. It is a standalone application, not a migration, fork or rebrand of
Finora.

- **Live app:** https://kakcent.vercel.app
- **Code:** [Kakcent/Kakcent](https://github.com/Kakcent/Kakcent)

## Start here

| If you want to…                       | Read                                                                            |
| ------------------------------------- | ------------------------------------------------------------------------------- |
| Understand the product in ten minutes | [System overview](system-overview.md): actors, features, flows, database        |
| Know exactly what the app must do     | [Requirements (SRS)](software-requirements-specification.md)                    |
| Change the code                       | [Project structure](project-structure.md), then [Git workflow](git-workflow.md) |
| Change anything on screen             | [Design system](design-system.md)                                               |
| Know why something was built as it is | [Decision log](decision-log.md)                                                 |

## Product

| Document                                                                       | What it covers                                                                                                                  |
| ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------- |
| [Software requirements specification](software-requirements-specification.md) | Functional requirements FR-01 to FR-15 with their build status, non-functional requirements, acceptance criteria and exclusions |
| [System overview](system-overview.md)                                          | Actors, use cases, user flows and the database ERD, for presenting the project                                                  |
| [Use cases and user flows](use-cases.md)                                       | One detailed use case per feature (UC-01 to UC-20) and the user flows on a phone                                                |

## Design

| Document                            | What it covers                                                                     |
| ----------------------------------- | ---------------------------------------------------------------------------------- |
| [Design system](design-system.md)   | Colour tokens, typography, spacing, components and UI patterns for all screen work |
| [Brand identity](brand-identity.md) | Name, meaning, logo and palette; the source logo is in [`brand/`](brand/)          |

## Engineering

| Document                                  | What it covers                                                                     |
| ----------------------------------------- | ---------------------------------------------------------------------------------- |
| [Project structure](project-structure.md) | Folder layout, the import rules ESLint enforces, and how to add a feature          |
| [Git workflow](git-workflow.md)           | Branches, the path to `main`, commit rules and the checks that enforce them        |
| [Decision log](decision-log.md)           | Architecture decisions (money, AI, offline, jobs, transfers, locale, slip storage) |

## Operations

| Document                                    | What it covers                                                                                                |
| ------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| [Tooling setup plan](tooling-setup-plan.md) | Hosting, email, scheduled jobs, monitoring, analytics, bot protection and backups on free plans, with status |

## Keeping these docs current

- The code is the source of truth. When a document and the code disagree, the document
  needs a fix.
- Update a document in the same week as the code it describes, and link the app's pull
  request in the commit message.
- These documents moved here from the app repository's `docs/` folder on 2026-12-20,
  with their full history.
