---
name: enforce-engineering-discipline
description: OpenSpec-first disciplined software engineering workflow for Codex and Claude Code. Use when implementing features, fixing bugs, refactoring, adding modules, reviewing changes, writing tests, validating Spec/OpenSpec changes, or synchronizing engineering documentation. Prefer OpenSpec as the source of truth for proposals, specs, designs, tasks, and acceptance criteria; if OpenSpec is unavailable, recommend installing it, then use the bundled manual Spec fallback to maintain equivalent process files. Do not use for one-line edits, pure Q&A, formatting-only changes, or copy edits.
---

# Enforce Engineering Discipline

Use this skill to replace "find a nearby file, make a minimal patch, finish" with a stricter engineering workflow:

1. Anchor non-trivial work in an OpenSpec change or manual Spec fallback.
2. Establish standards.
3. Understand the real code relationships.
4. Define the change boundary.
5. Make precise edits against Spec/OpenSpec tasks.
6. Validate repeatedly.
7. Keep Spec/OpenSpec and supporting documentation in sync.

Do not claim full understanding until the relevant files, callers, callees, base types, framework constraints, and project standards have been inspected.

## Dispatch

Load the matching reference before doing the work:

- **Any non-trivial feature, fix, refactor, review, test, or documentation-impacting task**: read `references/openspec-governance.md`.
- **Authoring or updating proposal, design, specs, tasks, or fallback files**: read `references/spec-standards.md`.
- **OpenSpec CLI is missing or the project cannot be initialized with OpenSpec**: read `references/spec-fallback.md`.
- **Feature work, bug fixes, refactors, or module additions**: read `references/development-workflow.md`.
- **Code review, PR review, or working-tree review**: read `references/review-workflow.md`.
- **Writing tests or validating behavior**: read `references/testing-workflow.md`.
- **Any code change or documentation-affecting task**: read `references/documentation-sync.md`.

For tasks that span multiple categories, load the references in execution order. Example: for a bug fix with tests, read OpenSpec governance first, then development, then testing, and use documentation-sync throughout.

## Mandatory Gates

Do not skip these gates on applicable work:

1. **Spec gate**: confirm OpenSpec is available and initialized, or explicitly enter manual Spec fallback; non-trivial implementation must have an active change with complete required artifacts.
2. **Standards gate**: identify project conventions, architecture notes, coding standards, and relevant prior decisions before editing.
3. **Scope gate**: state the Spec/OpenSpec change, task boundary, affected modules, and acceptance criteria.
4. **Relationship gate**: trace downward dependencies, upward callers, inheritance or interface contracts, and similar local implementations.
5. **Layer gate**: every new line must have an explicit layer owner: interface, orchestration/business, persistence, computation, integration, or cross-cutting utility.
6. **Cleanup gate**: remove obsolete fields, methods, imports, compatibility bridges, tombstone comments, and temporary fallback code.
7. **Validation gate**: run OpenSpec validation when available, or manual Spec fallback checks, plus the smallest meaningful real-path validation first. Repeat fix-and-check loops until no known violations remain, up to three rounds.
8. **Documentation gate**: keep Spec/OpenSpec artifacts authoritative; update supporting logs, reports, architecture, database, or operations docs when the task changes them.

## Blocking Rules

Stop and ask the user when any of these cannot be resolved from the repository:

- OpenSpec CLI is unavailable and the agent has not recommended installation or entered manual Spec fallback.
- The project has no `openspec/` directory and the agent has neither initialized OpenSpec nor created the manual Spec fallback structure.
- Non-trivial implementation has no active Spec/OpenSpec change.
- Required Spec/OpenSpec artifacts are missing or blocked.
- The project standards, framework versions, or dependency source/documentation cannot be identified.
- The task scope, boundary, or acceptance criteria are ambiguous enough to change the implementation.
- The impact appears to cross more than five modules.
- Spec/OpenSpec specs, design, tasks, and code reality conflict.
- `openspec validate "<name>" --strict` fails for the active change, or manual Spec fallback checks fail.
- A self-check still has unresolved violations after three fix-and-check rounds.
- Code and documentation disagree and it is unclear which source is authoritative.
- The project has no usable documentation system and the correct documentation location cannot be determined.

For a new project, recommend installing and initializing OpenSpec first. If that is unavailable, create the manual Spec fallback structure before implementation. If the project also lacks supporting documentation, initialize from `assets/project-doc-template/` after the Spec/OpenSpec structure is in place.

## Prohibited Shortcuts

- Do not infer framework behavior from memory when the exact version can be inspected.
- Do not bypass Spec/OpenSpec and implement non-trivial work directly.
- Do not implement outside the active Spec/OpenSpec tasks unless the artifacts are updated first.
- Do not mark Spec/OpenSpec tasks complete before the implementation and validation are done.
- Do not modify a subclass without reading its parent class, base class, or interface contract.
- Do not edit a callee without checking important callers.
- Do not invent a new abstraction unless it removes real complexity or matches an established local pattern.
- Do not add compatibility code "just in case."
- Do not do unrelated cleanup or opportunistic refactors.
- Do not approve a review because only pure-function tests pass; verify the real path that matters.
- Do not leave code, Spec/OpenSpec specs, and supporting documentation describing different behavior.
