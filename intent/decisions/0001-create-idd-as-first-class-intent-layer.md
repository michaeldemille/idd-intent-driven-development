# Decision: Create IDD as a First-Class Intent Layer

## Status

Accepted

## Context

This project began from a discussion about how to support long-term software development, especially for projects that need to evolve beyond quick one-off AI-assisted apps.

The central observation was that most codebases already contain intent, but it is scattered and fragile. It lives in issue threads, PR descriptions, architecture docs, test names, comments, commit messages, chat conversations, planning docs, and the memory of people on the team. Over time, that intent is lost. Future contributors and AI agents are left to infer purpose from code and tests alone.

That inference is often not enough. Code says what the system currently does. Tests protect selected behavior. Neither fully preserves why the system exists, what it must remain true to, what tradeoffs shaped it, or how it should safely evolve.

## Decision

Define Intent Driven Development (IDD) as a software development practice that treats intent as a first-class artifact beside code and tests.

The initial thesis is:

> Code runs the system. Tests protect behavior. Intent preserves meaning.

IDD should make intent versioned, reviewable, searchable, and close to the code it governs. It should serve both humans and AI agents.

The repo will initially focus on three core areas:

1. **Intent structure**: how intent is organized in a repository, including top-level repo intent and scoped intent for domains, features, surfaces, workflows, modules, and decisions.
2. **SDLC workflow**: how development changes move through intent, tests, code, review, drift detection, and derived artifacts.
3. **README and public explanation**: the why, how, and what of IDD as an open-source specification and practice model.

## Initial Structural Choices

Use Markdown as the baseline format for intent documents.

Use `.intent.md` for scoped intent files. This keeps files compatible with Markdown tooling while making intent explicit.

Use YAML frontmatter for lightweight machine-readable metadata such as:

- `id`
- `scope`
- `status`
- `owners`
- `related_code`
- `related_tests`
- `related_intents`

Organize intent around **intent scope** rather than a single rigid taxonomy. A scope can be a repo, domain, feature, surface, workflow, module, quality concern, or decision.

Use an `intent/` directory as the default home for the intent layer.

## Initial Workflow Choices

The core IDD workflow is:

```text
Intent -> Tests -> Code -> Review -> Derived Artifacts
```

For meaningful changes:

1. Write or update the relevant intent.
2. Derive tests from behavioral contracts, invariants, and edge cases.
3. Implement code that satisfies tests and preserves intent.
4. Review code, tests, and intent together.
5. Detect drift when these layers no longer agree.
6. Regenerate downstream artifacts when needed.

The central review question is:

> Do the code, tests, and intent still describe the same system?

## Expected Benefits

IDD should make it easier to:

- Preserve project knowledge over time.
- Review changes against purpose instead of only implementation.
- Generate QA tests and manual test steps from intended behavior.
- Generate help documentation and support knowledge from richer source material.
- Ground AI coding agents in the repository's actual purpose and constraints.
- Build AI support bots and product knowledge graphs from maintained project intent.
- Onboard new contributors without relying only on tribal memory.
- Detect when code, tests, docs, and product meaning have drifted apart.

## Non-Goals

IDD does not replace tests.

IDD does not replace code comments, architecture decision records, or product documentation, though it can connect to and strengthen each of them.

IDD does not require every function to have its own intent file.

IDD does not require a custom file extension, custom parser, AI provider, test framework, or project management system.

IDD should not become documentation theater. Intent must be useful, close to the work, and actively reviewed.

## Consequences

The project should dogfood IDD from the beginning. The repo should contain its own product, architecture, quality, glossary, templates, examples, and decision records.

The initial specification should remain lightweight enough that a team can adopt it manually before tooling exists.

Future tooling and AI skills should build on the core loop rather than distracting from it.

## Future Work

Near-term work:

- Refine the root README into a compelling open-source project introduction.
- Refine `spec/structure.md` into a clear v0 specification.
- Refine `docs/workflow.md` into a practical SDLC guide.
- Expand `docs/agent-skills.md` into implementable skill definitions.
- Add examples for a small app, a backend service, and a documentation/support workflow.

Later work:

- Define a formal frontmatter schema.
- Create drift detection tools.
- Create AI agent skills for creating, updating, and reviewing intent.
- Generate QA plans, help docs, support knowledge bases, release notes, and onboarding guides from intent.
- Explore graph representations of intent relationships.

## Revisit When

Revisit this decision if:

- Markdown proves insufficient as a baseline format.
- `.intent.md` creates adoption or tooling problems.
- The scope model becomes too vague for real teams.
- Tooling requires a stronger schema than the initial frontmatter convention.
- IDD needs to distinguish normative specification from optional practice guidance more clearly.

