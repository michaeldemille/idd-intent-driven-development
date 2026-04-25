# IDD Structure

This document defines the core repository structure for Intent Driven Development.

## Design Goals

The intent layer should be:

- **Versioned**: stored in the repo and reviewed with code.
- **Close**: organized near the product, domain, and technical areas it governs.
- **Readable**: understandable by humans without special tooling.
- **Processable**: structured enough for AI agents and tools to parse.
- **Durable**: focused on purpose, constraints, and evolution rather than transient implementation details.

## File Format

IDD uses Markdown as the default file format.

Scoped intent files should use the `.intent.md` suffix:

```text
password-reset.intent.md
billing.intent.md
checkout-api.intent.md
```

This keeps intent compatible with existing editors, Git diffs, code review tools, static site generators, and AI context pipelines while still making intent files explicit.

Custom extensions may be explored later, but Markdown should remain the baseline interchange format.

## Directory Layout

Recommended layout:

```text
intent/
  README.md
  product.md
  architecture.md
  glossary.md
  quality.md
  domains/
  features/
  surfaces/
  workflows/
  decisions/
  templates/
  examples/
```

Projects may omit directories that do not apply. The structure should serve the repo, not the other way around.

## Top-Level Intent

Top-level intent describes the project as a whole.

### `intent/README.md`

Explains how IDD is used in this repository, including local conventions and review expectations.

### `intent/product.md`

Describes the product purpose, target users, user outcomes, product principles, and non-goals.

### `intent/architecture.md`

Describes major system boundaries, architectural principles, integration patterns, important tradeoffs, and constraints.

### `intent/glossary.md`

Defines domain language. This helps keep code, docs, tests, support material, and AI-generated outputs aligned.

### `intent/quality.md`

Describes cross-cutting quality expectations such as reliability, performance, security, privacy, accessibility, and observability.

## Scoped Intent

Scoped intent documents describe a bounded part of the system.

The core abstraction is **intent scope**. A scope can be a domain, feature, user surface, workflow, API, module, or critical function.

Use the scope that best matches how people reason about the system.

### Domains

Domain intent captures durable business or product rules.

Examples:

```text
intent/domains/billing.intent.md
intent/domains/authentication.intent.md
```

### Features

Feature intent captures user-facing capabilities.

Examples:

```text
intent/features/password-reset.intent.md
intent/features/subscription-cancellation.intent.md
```

### Surfaces

Surface intent captures user or system interaction points such as pages, APIs, CLIs, integrations, and admin tools.

Examples:

```text
intent/surfaces/checkout-page.intent.md
intent/surfaces/public-api.intent.md
```

### Workflows

Workflow intent captures multi-step user or system processes that may cross multiple features or modules.

Examples:

```text
intent/workflows/new-user-onboarding.intent.md
intent/workflows/invoice-reconciliation.intent.md
```

### Decisions

Decision records capture historical choices. They explain why a path was chosen, which alternatives were rejected, and what would cause the decision to be revisited.

Decision records do not need the `.intent.md` suffix if they follow an ADR-style numbering convention.

Example:

```text
intent/decisions/0001-use-provider-webhooks-as-source-of-truth.md
```

## Intent Document Anatomy

A scoped intent document should include:

- **Purpose**: why this scope exists.
- **User Outcome**: what user or stakeholder outcome it supports.
- **Behavioral Contract**: what must be true from the outside.
- **Invariants**: rules that must not be broken.
- **Edge Cases**: important awkward, failure, or boundary scenarios.
- **Non-Goals**: what is intentionally out of scope.
- **Design Rationale**: why this shape or tradeoff exists.
- **Change Policy**: how future contributors should safely change this area.
- **QA Notes**: scenarios QA should verify.
- **Support Notes**: how behavior should be explained to users.
- **Open Questions**: known uncertainties or unresolved decisions.

Not every section needs to be long. Empty ritual is worse than missing detail. The goal is to preserve useful intent.

## Frontmatter

Intent documents should use YAML frontmatter for lightweight metadata:

```yaml
---
id: subscription-cancellation
scope: feature
status: active
owners:
  - billing
related_code:
  - app/billing/
related_tests:
  - tests/billing/
related_intents:
  - intent/domains/billing.intent.md
---
```

Recommended fields:

- `id`: stable unique identifier.
- `scope`: one of `repo`, `domain`, `feature`, `surface`, `workflow`, `module`, `decision`, or `quality`.
- `status`: `draft`, `active`, `deprecated`, or `superseded`.
- `owners`: teams or people responsible for the intent.
- `related_code`: paths governed by this intent.
- `related_tests`: tests derived from or protecting this intent.
- `related_intents`: other intent files that provide context.

## Drift Rules

IDD treats drift as a review signal.

- Code changed but intent did not: ask whether existing intent still holds.
- Intent changed but tests did not: ask whether new or changed coverage is needed.
- Tests changed against unchanged intent: ask whether the behavioral contract has changed.
- Docs or support material changed against unchanged intent: ask whether user-facing meaning has changed.

