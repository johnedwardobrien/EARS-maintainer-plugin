# EARS Syntax Reference

Every statement has exactly one subject, written as "the <system>", and exactly one `shall` clause. Subjects must be terms defined in `spec/glossary.md`.

## Patterns

| Pattern | Keyword | Template |
| --- | --- | --- |
| Ubiquitous | none | The <system> shall <response>. |
| Event-driven | When | When <trigger>, the <system> shall <response>. |
| State-driven | While | While <state>, the <system> shall <response>. |
| Unwanted behavior | If / then | If <condition>, then the <system> shall <response>. |
| Optional feature | Where | Where <feature is present>, the <system> shall <response>. |
| Complex | combined | While <state>, when <trigger>, the <system> shall <response>. |

When clauses are combined, they always appear in this order: Where, While, When / If. `shall not` expresses a prohibition.

## Converting source prose

| Source wording | EARS form |
| --- | --- |
| "always", "must", "every" | Ubiquitous `shall` |
| "never", "do not", "must not" | `shall not` |
| "when X", "after X", "on X" | Event-driven |
| "while", "during", "as long as" | State-driven |
| "if X fails", "otherwise", "unless" | Unwanted behavior (rewrite "unless X" as "If not X") |
| "if configured", "where available" | Optional feature |
| "should", "prefer" | `shall` + `[Strength: preferred]` |
| "may", "can" | Not a requirement. Record it only if it gates other logic. |

These vague terms must not survive into a statement: appropriate, as needed, usually, etc., reasonable, quickly, some. Each one becomes a clarification question.

## Statement block

```markdown
- **SK-ears-check-002** — When a request is received, the agent shall list every statement ID the request affects.
  - Source: `skills/ears-check/SKILL.md#L12-L14`
  - Depends: RU-ears-guard-001
  - Triggers: SK-ears-check-003
  - Strength: required
```

## IDs

The format is `<SECTION>-<file-slug>-<NNN>`.

| Section | Code |
| --- | --- |
| Manifest | MF |
| Rules | RU |
| Skills | SK |
| Agents and commands | AG |
| References | RF |
| Other markdown | OT |

- `file-slug` is the skill folder name, or the file name with no extension.
- `NNN` is a zero-padded number that is never reused.
- If a statement is removed, mark it `~~ID~~ (retired YYYY-MM-DD: reason)`. Do not delete it.

## Chaining

- `Depends:` lists the IDs whose conditions must hold before this statement applies.
- `Triggers:` lists the IDs that this statement's response starts.
- Every referenced ID must exist. A dangling reference counts as an orphan finding.

## Contradiction classes

| Class | Definition |
| --- | --- |
| C1 Direct | Same subject and an overlapping condition, but `shall X` versus `shall not X` (or two mutually exclusive responses). |
| C2 Overlap | Two triggers can be true at the same time and require incompatible responses, with no precedence stated. |
| C3 Cycle | A Triggers chain loops without a terminating condition. |
| C4 Orphan | A reference to a missing ID, file, skill, or tool. |
| C5 Vague | A vague term, or a missing actor, trigger, or response. |
| C6 Naming | The same concept appears under different terms, or different concepts share one term. |
