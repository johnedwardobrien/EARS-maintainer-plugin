---
name: ears-init
description: Manually initialize EARS maintenance for a Cursor plugin by scanning its markdown, asking about contradictions and ambiguities, and producing a Plan that cleans up the markdown and builds the spec/ folder. Supports --target=<folder> to initialize only specific folders. Use only when the user explicitly asks to initialize EARS, set up an EARS spec, or run ears-init.
disable-model-invocation: true
---

# EARS Init

Initialization runs only when the user asks for it. Its output is a **Plan**. Until the user executes that Plan, init does not write any files.

Before you start, read `../../references/ears-syntax.md` and `../../references/spec-format.md`.

## 0. Targeting
Usage: `/ears-init [--target=<folder>[,<folder>...]]...`

1. Collect every `--target=` value. The flag can be repeated (`--target=skills/foo --target=rules`), and each flag can hold comma-separated values (`--target=skills/foo,rules`).
2. If any `--target=` value is given, the run is **targeted**: only the named folders are initialized. Otherwise the run is **untargeted** and covers the whole plugin.
3. Resolve each value relative to the plugin root (step 1). Ignore a leading `./` and a trailing `/`.
4. Validate every value before doing anything else. A value is invalid if it does not exist, is a file rather than a folder, or resolves outside the plugin root.
5. If any value is invalid, then stop before inventory and show help:
   - each invalid value and why it failed,
   - up to 3 of the closest existing folders under the plugin root, by name similarity,
   - the usage line above with one example, such as `/ears-init --target=skills/foo --target=rules`.

   Then use AskQuestion to offer the suggested folders, "run untargeted", or "cancel". Do not run with only the valid targets.

## 1. Locate the plugin root
1. Look for `.cursor-plugin/plugin.json` in the workspace root, then in its subdirectories.
2. If you find more than one, use AskQuestion to ask which plugin to initialize.
3. If you find none, use AskQuestion to confirm the workspace root should be treated as the plugin root.
4. If `spec/EARS.md` already exists, then continue in **coverage mode**: files already recorded in `spec/sources.json` are not re-extracted, and existing statements are never changed or renumbered.

## 2. Inventory
List every in-scope file according to the scan scope in `spec-format.md`. When the run is targeted, keep only files under the targeted folders. `.cursor-plugin/plugin.json` is included only when `.cursor-plugin` is a target. Assign each file a section code (MF, RU, SK, AG, RF, or OT).

In coverage mode, split the files into **initialized** (recorded in `sources.json`) and **new**.

## 3. Extract logic
For each new file (every file, when no spec exists), take its headings and numbered steps and treat each one as a function. Inside each function, find every sentence that carries logic: modal verbs, conditionals, ordering constraints, prohibitions, defaults, and tool or skill invocations. Draft one EARS statement for each logical unit, with Source line ranges, Depends, and Triggers. Build a draft glossary of subjects and terms.

For each initialized file, compare each heading and numbered step against that file's statements in `EARS.md`. Draft statements only for logical units that have no coverage, and list them as coverage gaps.

Keep the drafts in memory or in the Plan. **Do not write `spec/` yet.**

## 4. Cross-check
Run every contradiction class C1–C6 from `ears-syntax.md` across all draft statements, both within each file and across files. When the run is targeted, check only statements from the targeted folders. In coverage mode, also check the drafts against the existing statements for those files. For every finding, record:
- the class,
- the IDs involved,
- the quoted source text,
- the proposed resolution options.

## 5. Ask
1. Group the findings by file, and put C1/C2 findings first.
2. Ask through AskQuestion with up to 4 questions per call. Each question must quote the conflicting text and offer concrete resolutions. When the source text implies a recommended option, put that option first.
3. Keep asking until every finding is either answered or explicitly deferred. Deferred findings go to `open-questions.md`.

## 6. Create the Plan
Call CreatePlan. The plan body must contain these parts, in this order:
1. **EARS Findings and Proposed Spec Updates.** Give the finding counts by class, the decisions taken, and anything deferred.
2. **Markdown cleanup.** List the exact edit for each file (old text to new text) that puts the resolved answers into the source.
3. **Coverage gaps.** In coverage mode, list the statements to add for initialized files. Otherwise write "None".
4. **Spec build.** Describe the `spec/` files to create or update, with the full statement list for each section. When the run is targeted, add the targeted folders to `scope` in `sources.json`. When the run is untargeted, remove `scope` so the whole plugin is in scope.
5. **Todos.** These include, in order:
   - "Apply markdown cleanups"
   - "Run ears-compile (full)" when no spec existed, or "Run ears-compile (incremental)" in coverage mode
   - "Write decisions.md and open-questions.md"
   - "Verify chains and IDs"

When the user executes the Plan, follow `../ears-compile/SKILL.md` in full mode if no spec existed, and otherwise in incremental mode, adding the new files' statements and the coverage-gap statements.
