---
id: idd-product
scope: repo
status: draft
owners:
  - maintainers
---

# IDD Product Intent

## Product Purpose

Define Intent Driven Development as an adoptable software development practice and open specification.

IDD should help teams preserve the purpose, constraints, and expected evolution of software directly beside code and tests.

## Primary Users

- Software teams maintaining long-lived products.
- Engineers onboarding to unfamiliar systems.
- Technical leads reviewing product and architecture changes.
- QA teams deriving test plans from intended behavior.
- Documentation and support teams deriving user-facing knowledge.
- AI coding agents that need project-specific context before modifying code.

## Core Outcomes

- A team can add an intent layer to an existing repo without changing its language, framework, or build system.
- Contributors can understand what a part of the system is trying to remain true to.
- Reviewers can evaluate whether code, tests, and intent agree.
- AI agents can use intent as durable context instead of inferring purpose only from implementation.
- Downstream artifacts such as QA plans, help docs, and support knowledge can be generated from richer source material.

## Product Principles

- Intent should be useful before it is complete.
- Intent should live in the repo and be reviewed with code.
- Intent should be structured enough for tools but readable without tools.
- Intent should explain purpose, constraints, tradeoffs, and safe evolution.
- IDD should reduce repeated rediscovery, not create documentation theater.

## Non-Goals

- IDD does not replace tests.
- IDD does not replace architecture decision records, though it can include them.
- IDD does not require a particular programming language, framework, project management tool, or AI provider.
- IDD does not require every function to have an intent document.

## Adoption Constraints

Adoption must be incremental. A team should be able to start with one `intent/` directory and a small number of high-value intent files.

## Open Questions

- How strict should the initial specification be about required sections?
- Should the project eventually define a machine-readable schema for intent frontmatter?
- What should qualify as IDD compliance for tools and repositories?

