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

## D-003 — 2026-12-12 — Targeted init persists a scope
- Class: C1 Direct
- Statements: SK-ears-compile-001, RF-spec-format-002, SK-ears-init-010, SK-ears-init-011
- Question: After a targeted init, should the target folders be saved so later compiles and checks stay within them?
- Answer: Yes. Save them as a `scope` array in `spec/sources.json` that every skill respects.
- Effect: Added `--target=` to `ears-init`, `scope` to `spec-format.md`, and scope handling to `ears-compile` and `ears-check`. Retired SK-ears-compile-001 (replaced by SK-ears-compile-013). Added SK-ears-init-010, 011, 016, 018, SK-ears-check-010, RF-spec-format-003, and OT-README-002.

## D-004 — 2026-12-12 — Init on an existing spec runs in coverage mode
- Class: C1 Direct
- Statements: SK-ears-init-004, SK-ears-init-008, SK-ears-init-009
- Question: What should `ears-init` do when `spec/EARS.md` already exists, targeted or not?
- Answer: Skip files already recorded, only check that `EARS.md` covers them and add statements for gaps, fully extract unrecorded files, and never renumber existing statements. Applies to every run.
- Effect: Retired SK-ears-init-004, 008, and 009 (replaced by SK-ears-init-014, 019, and 017). Added SK-ears-init-012 and 015.

## D-005 — 2026-12-12 — Targeted cross-check limits
- Class: C5 Ambiguity
- Statements: SK-ears-init-006, SK-ears-init-013
- Question: In a targeted init, which statements should C1–C6 checks cover?
- Answer: Only statements from the targeted folders.
- Effect: Added SK-ears-init-013.
