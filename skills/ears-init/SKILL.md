---
name: ears-init
description: Manually initialize EARS maintenance for a Cursor plugin by scanning its markdown, asking about contradictions and ambiguities, and producing a Plan that cleans up the markdown and builds the spec/ folder. Use only when the user explicitly asks to initialize EARS, set up an EARS spec, or run ears-init.
disable-model-invocation: true
---

# EARS Init

Initialization runs once per plugin repo and only when the user asks for it. Its output is a **Plan**. Until the user executes that Plan, init does not write any files.

Before you start, read `../../references/ears-syntax.md` and `../../references/spec-format.md`.

## 1. Locate the plugin root
1. Look for `.cursor-plugin/plugin.json` in the workspace root, then in its subdirectories.
2. If you find more than one, use AskQuestion to ask which plugin to initialize.
3. If you find none, use AskQuestion to confirm the workspace root should be treated as the plugin root.
4. If `spec/EARS.md` already exists, then ask whether to re-initialize (a full rebuild) or to stop and use `ears-compile` (an incremental update).

## 2. Inventory
List every in-scope file according to the scan scope in `spec-format.md`. Assign each file a section code (MF, RU, SK, AG, RF, or OT).

## 3. Extract logic
For each file, take its headings and numbered steps and treat each one as a function. Inside each function, find every sentence that carries logic: modal verbs, conditionals, ordering constraints, prohibitions, defaults, and tool or skill invocations. Draft one EARS statement for each logical unit, with Source line ranges, Depends, and Triggers. Build a draft glossary of subjects and terms.

Keep the drafts in memory or in the Plan. **Do not write `spec/` yet.**

## 4. Cross-check
Run every contradiction class C1–C6 from `ears-syntax.md` across all draft statements, both within each file and across files. For every finding, record:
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
3. **Spec build.** Describe the `spec/` files to create, with the full statement list for each section.
4. **Todos.** These include, in order:
   - "Apply markdown cleanups"
   - "Run ears-compile (full)"
   - "Write decisions.md and open-questions.md"
   - "Verify chains and IDs"

When the user executes the Plan, follow `../ears-compile/SKILL.md` in full mode.
