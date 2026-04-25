---
id: idd-architecture
scope: repo
status: draft
owners:
  - maintainers
---

# IDD Architecture Intent

## Purpose

Define the structural choices that make IDD portable across repositories and useful to both humans and AI agents.

## Architectural Principles

- Markdown is the baseline format.
- `.intent.md` identifies scoped intent while preserving Markdown compatibility.
- YAML frontmatter provides lightweight machine-readable metadata.
- Intent is organized by scope rather than by a single mandatory taxonomy.
- The core specification should be small enough to adopt manually before tooling exists.

## System Boundaries

IDD defines:

- Intent file structure.
- Repository organization conventions.
- Review and workflow expectations.
- Agent skill concepts.

IDD does not define:

- A required build system.
- A required issue tracker.
- A required test framework.
- A required AI agent runtime.

## Design Rationale

The first version of IDD favors low-friction adoption over strict formalism. Teams already understand Markdown, Git review, and repo directories. Starting there makes the practice easy to try and gives tooling a stable convention to grow around.

## Change Policy

Changes to file naming, required metadata, or directory structure should preserve backward compatibility where possible and include migration guidance.

## Open Questions

- Should frontmatter fields eventually be validated by a JSON Schema or similar schema format?
- Should intent relationships become graph edges in a formal index file?
- Should generated artifacts record which intent files they were derived from?

