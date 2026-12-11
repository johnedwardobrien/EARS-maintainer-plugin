---
name: ears-update-plan
description: Required format for any Plan that changes a plugin repo containing spec/EARS.md. Puts EARS findings and proposed master-document updates at the top of the plan. Use whenever creating or updating a plan in an EARS-initialized repo.
---

# EARS Plan Format

Run `../ears-check/SKILL.md` steps 1–4 first. Resolve every question before you call CreatePlan.

The plan body must **open** with this section, and nothing may come before it:

```markdown
## EARS Findings and Proposed Spec Updates

**Touched statements:** <n> (consistent <a>, extends <b>, modifies <c>, contradicts <d>)

### Conflicts and resolutions
| ID | Class | Issue | Resolution (D-NNN) |
| --- | --- | --- | --- |

### Proposed EARS.md changes
```diff
+ SK-foo-007 — When <trigger>, the agent shall <response>.
- SK-foo-003 — The agent shall <old response>.
+ SK-foo-008 — The agent shall <new response>.   (replaces SK-foo-003, retired)
```

### Open questions carried forward
- Q-NNN — <text> (or "None")
```

After that section, write the normal plan: the overview, the steps, and the files to change.

## Required todos
- The last todo must be: "Run ears-compile (incremental) and verify EARS.md matches the proposed changes".
- If any decisions were taken, add the todo "Append decisions to spec/decisions.md".

## Constraints
- Do not create the plan while a contradiction is still unresolved. Ask first, or record the item explicitly as deferred.
- When no statements are touched, the section still appears and reads "No existing EARS statements affected" together with the proposed additions.
