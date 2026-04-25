# Intent Directory

This directory contains the intent layer for this repository.

Intent files preserve why the system exists, what it must remain true to, and how it should evolve. They are reviewed beside code and tests.

## Conventions

- Use Markdown for intent files.
- Use `.intent.md` for scoped intent documents.
- Keep intent close to the scope it governs.
- Link intent files to related code and tests through frontmatter.
- Update intent when behavior, product meaning, architectural constraints, or change policy changes.

## Recommended Sections

Scoped intent files should generally include:

- Purpose
- User Outcome
- Behavioral Contract
- Invariants
- Edge Cases
- Non-Goals
- Design Rationale
- Change Policy
- QA Notes
- Support Notes
- Open Questions

Use the templates in [`templates/`](templates/) when creating new intent files.

