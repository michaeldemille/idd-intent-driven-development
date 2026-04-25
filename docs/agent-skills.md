# AI Agent Skills for IDD

IDD gives AI agents richer source material than code and tests alone. The first generation of IDD agent skills should focus on maintaining the core loop before generating downstream artifacts.

## Core Skills

### `create-intent`

Create a new scoped intent document for a domain, feature, surface, workflow, module, or decision.

Inputs:

- Scope type.
- Scope name.
- Related code paths.
- Related tests.
- Product or technical context.

Outputs:

- A `.intent.md` file using the standard template.
- Suggested tests and review questions.

### `update-intent`

Update existing intent for a planned behavior, product, architectural, or operational change.

Outputs:

- Modified intent sections.
- Changed invariants or behavioral contract items.
- Suggested test updates.
- Staleness warnings for related derived artifacts.

### `derive-tests`

Generate or suggest tests from intent.

Inputs:

- One or more intent files.
- Existing test structure.

Outputs:

- Test plan.
- Candidate unit, integration, or end-to-end tests.
- Edge cases and invariants that lack coverage.

### `review-against-intent`

Review a code and test diff against the relevant intent files.

Outputs:

- Possible intent violations.
- Missing test coverage.
- Intent files that may need updates.
- Derived artifacts that may be stale.

### `detect-intent-drift`

Scan changed files and identify likely mismatches between code, tests, and intent.

Outputs:

- Code changes without related intent updates.
- Intent changes without related tests.
- Tests that appear to contradict unchanged intent.
- Intent metadata with broken path references.

## Later Skills

Once the core loop is stable, IDD can support higher-level generation:

- `generate-qa-plan`
- `generate-help-docs`
- `generate-support-kb`
- `generate-release-notes`
- `generate-onboarding-guide`
- `map-architecture`

These should be built after the structure and workflow are stable enough to trust.

