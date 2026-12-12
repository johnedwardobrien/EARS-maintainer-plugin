---
name: ears-compile
description: Build or incrementally rebuild a plugin's spec/ folder (EARS.md master document, sources.json, glossary, decisions, open questions) from its markdown. Use when executing an ears-init Plan, after any change to a plugin that has spec/EARS.md, or when the user asks to recompile the EARS spec.
---

# EARS Compile

This skill turns the plugin's markdown into `spec/`, following `../../references/spec-format.md` and `../../references/ears-syntax.md` exactly.

## Modes
- **Full.** Use this when `spec/` does not exist or when the user asked for a rebuild. It processes every in-scope file within `scope` in `sources.json`, or every in-scope file if `scope` is absent.
- **Incremental** (the default when `spec/sources.json` exists). It processes only drifted files: those with a changed hash, new files, and deleted files.

## Steps
1. **Hash.** Compute the sha256 of every in-scope file (limited to `scope` when present) and compare the results with `sources.json` to find the drift set.
2. **Extract.** For each drifted file, re-derive its functions and statements.
   - Keep the existing ID of any statement whose meaning is unchanged, even if its wording or lines moved.
   - Give changed meanings new IDs, taken from that file's `nextId`, and retire the old IDs.
   - Retire every statement that belonged to a deleted file.
3. **Normalize.** Rewrite subjects to glossary terms. If you see a new alias, add it to `glossary.md`. If a new concept appears, add a glossary row for it.
4. **Link.** Recompute Depends and Triggers for the statements that changed and for any statement that references them. Then rebuild Appendix A (cross-file chains).
5. **Validate.** Run C1–C6 checks for the changed statements against the whole spec.
   - **Full mode** (inside an init Plan): the findings should already be resolved. If new findings appear, add them to `open-questions.md` and report them.
   - **Incremental mode:** if a finding is C1–C3, then stop before writing and hand it to `ears-check` step 4 (Ask). Write C4–C6 findings to `open-questions.md`.
6. **Write.** Update `EARS.md` (keeping section, file, and function order, and updating the header timestamp and count) and `sources.json` (hashes, statements, `nextId`, `compiledAt`). If a user decision was applied, append it to `decisions.md`.
7. **Report.** Summarize what changed: the number of statements added, changed, and retired, the open questions, and the files touched.

## Constraints
- Never edit source markdown during compile. Source edits are made only through an approved Plan or an answered question.
- Never reuse an ID that has been retired.
- Keep the output deterministic: the same sources must produce the same `EARS.md`, except for timestamps.
