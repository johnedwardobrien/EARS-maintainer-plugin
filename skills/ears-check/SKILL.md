---
name: ears-check
description: Check a user request or pending change in an EARS-initialized plugin repo against spec/EARS.md, ask the user to resolve contradictions or ambiguities, then keep the spec in sync. Use automatically before any edit or plan in a repo whose root contains spec/EARS.md.
---

# EARS Check

This skill applies only when `spec/EARS.md` exists at the plugin root.

## 1. Load
Read `spec/EARS.md`, `spec/glossary.md`, and `spec/open-questions.md`. If `sources.json` shows drift, which means someone edited files outside the agent, then run `../ears-compile/SKILL.md` in incremental mode first. If `sources.json` has a `scope` array, then make no EARS claims about files outside it, and say they are outside the spec's scope.

## 2. Map the request
Translate the request into candidate EARS statements, using the glossary terms. Then list every existing statement ID that the request touches. A statement counts as touched if it shares a subject and an overlapping trigger, state, or response with the request, or if it lies on a Depends or Triggers chain that the request touches.

## 3. Classify
Give each touched ID exactly one classification:

| Class | Meaning | Action |
| --- | --- | --- |
| consistent | The request does not alter the statement | Proceed |
| extends | The request adds new statements and leaves this one intact | Proceed; add the statements on recompile |
| modifies | The request intentionally changes the statement | Confirm with the user if the request does not explicitly say so |
| contradicts | Classes C1–C3 against this statement | Ask (step 4) |

Treat any C5 vagueness in the request itself as ambiguity that needs to be asked about.

## 4. Ask
If any statement is classified contradicts, needs a modifies confirmation, or is ambiguous, then use AskQuestion **before making any edit or creating a plan**.
- Quote the existing statement ID and text alongside the conflicting part of the request.
- Offer these options:
  - keep the existing rule and adjust the request,
  - change the rule to match the request,
  - scope both, by adding a condition that separates them,
  - defer (the item goes to `open-questions.md`).

## 5. Act
- **If a plan is being created**, follow `../ears-update-plan/SKILL.md`.
- **Otherwise**, make the change. Then run `ears-compile` in incremental mode and append each decision to `decisions.md`.
- Report every touched ID in one line, for example: "EARS: 3 consistent, 1 extended (SK-foo-004), 0 conflicts."
