# Intent Driven Development

Intent Driven Development (IDD) is a software development practice that treats intent as a first-class artifact beside code and tests.

Code runs the system. Tests protect behavior. Intent preserves meaning.

## What Is IDD?

IDD preserves the why, constraints, and expected evolution of software directly beside the code and tests. It gives long-term projects a durable source of truth for what the system is trying to remain true to over time.

In most projects, intent exists only indirectly. It is scattered across issue threads, PR descriptions, old planning docs, comments, commit messages, chat conversations, and the memory of people who may no longer be on the project. The code says what happens now. Tests capture selected expectations. But the deeper reasons behind the system are often lost.

IDD makes that missing layer explicit.

## The Three First-Class Layers

Every long-lived codebase needs three complementary layers:

- **Code**: the executable implementation.
- **Tests**: executable constraints that protect expected behavior.
- **Intent**: durable human-readable and agent-readable context explaining purpose, rules, tradeoffs, and safe evolution.

Intent is not a replacement for code or tests. It is the semantic backbone that helps humans and AI agents understand what the code and tests are supposed to mean.

## Why Intent Matters

Long-term software breaks when intent is lost. Teams make locally reasonable changes that violate deeper product, domain, architectural, or operational assumptions. AI agents can accelerate this problem when they infer intent only from implementation details.

IDD reduces that loss by making intent reviewable, versioned, searchable, and close to the code it governs.

With preserved intent, teams can:

- Generate better test cases and QA plans.
- Review code against purpose, not only syntax and style.
- Onboard contributors faster.
- Ground AI agents in project-specific reasoning.
- Generate help docs, support knowledge bases, and release notes from richer source material.
- Detect drift when code, tests, and intent no longer agree.

## How It Works

An IDD repo contains an `intent/` directory with structured Markdown files. These files describe product purpose, domain rules, architectural decisions, feature behavior, user surfaces, operational expectations, and change policies.

The default convention is:

```text
intent/
  README.md
  product.md
  architecture.md
  glossary.md
  quality.md
  domains/
    billing.intent.md
  features/
    subscription-cancellation.intent.md
  surfaces/
    checkout-page.intent.md
  decisions/
    0001-use-webhooks-as-source-of-truth.md
```

Scoped intent files use the `.intent.md` suffix. They are still plain Markdown, but the suffix makes intent easy to identify, search, review, and process.

## The IDD Workflow

The core workflow is:

```text
Intent -> Tests -> Code -> Review -> Derived Artifacts
```

For meaningful changes:

1. Write or update the relevant intent.
2. Derive tests from the behavioral contract, invariants, and edge cases.
3. Implement the code.
4. Review code, tests, and intent together.
5. Regenerate or update downstream artifacts when needed.

The central review question is:

> Do the code, tests, and intent still describe the same system?

## Repository Contents

- [`spec/structure.md`](spec/structure.md): the proposed structure for intent in a repository.
- [`docs/workflow.md`](docs/workflow.md): the SDLC workflow for practicing IDD.
- [`docs/agent-skills.md`](docs/agent-skills.md): initial AI agent skills that can be built on top of IDD.
- [`intent/templates/`](intent/templates): reusable intent document templates.
- [`intent/examples/`](intent/examples): example intent documents.

## Status

IDD is currently an emerging specification and practice model. The goal of this repo is to define the core structure, workflow, and conventions clearly enough that teams can adopt IDD in real projects and build tooling around it.

