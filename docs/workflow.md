# IDD Workflow

Intent Driven Development adds an explicit intent layer to the software development lifecycle.

The core loop is:

```text
Intent -> Tests -> Code -> Review -> Derived Artifacts
```

## 1. Propose Intent

Before meaningful implementation, create or update the relevant intent document.

The intent should describe:

- The purpose of the change.
- The user or stakeholder outcome.
- The behavioral contract.
- Important invariants and edge cases.
- Non-goals.
- Design rationale and tradeoffs.
- How future contributors should safely change the area.

For small fixes, this may mean updating one sentence in an existing intent file. For larger changes, it may mean creating a new scoped intent document.

## 2. Derive Tests

Tests should be derived from the behavioral contract, invariants, and edge cases.

The goal is not to test every sentence. The goal is to protect the most important claims made by the intent.

Useful test sources include:

- Behavioral contract items.
- Invariants.
- Edge cases.
- Regression risks.
- Change policy requirements.

## 3. Implement Code

Implementation should satisfy the tests and preserve the stated intent.

When the best implementation conflicts with existing intent, update the intent intentionally instead of letting the mismatch remain hidden.

## 4. Review Three Layers

IDD code review checks code, tests, and intent together.

Reviewers should ask:

- Does the code satisfy the stated intent?
- Do the tests protect the important parts of the intent?
- Does the intent still describe the system after this change?
- Are any non-goals, invariants, or change policies being violated?
- Are related docs, QA notes, or support notes now stale?

## 5. Detect Drift

Drift is any meaningful mismatch between code, tests, and intent.

Common drift patterns:

- Code changed without a corresponding intent update.
- Intent changed without updated tests.
- Tests changed in a way that contradicts intent.
- User-facing docs changed without a product or support intent update.
- A decision record is no longer true but has not been superseded.

Drift does not always mean something is wrong. It means the project needs a conscious decision.

## 6. Generate Derived Artifacts

Once code, tests, and intent are aligned, downstream artifacts can be generated or updated with better grounding.

Examples:

- QA test plans.
- Help documentation.
- Support knowledge bases.
- Release notes.
- Onboarding guides.
- Architecture maps.
- AI agent operating instructions.

These artifacts should be treated as projections of intent, not replacements for it.

## PR Checklist

For substantial changes, a PR should answer:

- Which intent files were created or changed?
- Which tests enforce the changed intent?
- Which code paths are governed by the changed intent?
- Which derived artifacts may need regeneration?
- If intent was not changed, why does the existing intent still hold?

