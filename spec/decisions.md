# Decisions

## D-001 — 2026-12-10 — Compile-to-check handoff is not a cycle
- Class: C3 Cycle (candidate)
- Statements: SK-ears-compile-008, SK-ears-check-006, SK-ears-check-008
- Question: check triggers compile, and compile can hand back to check. Is this loop unbounded?
- Answer: No. The handoff ends at a user AskQuestion, and compile does not write until that question is answered.
- Effect: Annotated Appendix A. No source edits.

## D-002 — 2026-12-10 — "repo root" means plugin root
- Class: C6 Naming
- Statements: RU-ears-guard-001, RF-spec-format-001
- Question: The plan said "repo root" in some places and "plugin root" in others.
- Answer: Use "plugin root" as defined in `spec-format.md`.
- Effect: The rules already say "plugin root". Added the alias to the glossary.
