# EARS (Easy Approach to Requirements Syntax) Chained Statement Maintainer

A Cursor plugin that keeps another Cursor plugin logically consistent. It turns every logic-bearing markdown file (skills, rules, references, agents, commands) into one master document of chained EARS statements and checks each later change against that document.

Based on the work of [Alistair Mavin and the team at Rolls-Royce](https://alistairmavin.com/ears/). EARS is essentially a lightweight formatting for standardizing logical syllogisms to leverage them as sources of truth for syndicating prose markdown logical continuity in AI plugin repos (like Cursor plugins).

## Lifecycle

1. **Install.** Nothing happens yet. The rules do nothing until `spec/EARS.md` exists.
2. **Initialize manually.** Ask the agent to "initialize EARS" (the `ears-init` skill). It scans the markdown, asks you about every contradiction or ambiguity it finds, and then produces a Plan. That Plan includes the markdown cleanups and the spec build.
3. **Execute the Plan.** This runs `ears-compile`, which writes `spec/` at the plugin root.
4. **Always on.** From then on, `rules/ears-guard.mdc` runs `ears-check` before every edit or plan. Contradictions are put to you as questions. Every plan begins with "EARS Findings and Proposed Spec Updates" (`ears-update-plan`).

## Spec folder

| File | Purpose |
| --- | --- |
| `spec/EARS.md` | Master document of EARS statements, ordered by section, then file, then function |
| `spec/sources.json` | Source inventory with hashes, used to detect drift |
| `spec/decisions.md` | Log of resolved contradictions and clarifications |
| `spec/open-questions.md` | Unresolved items |
| `spec/glossary.md` | Canonical subjects and terms |

For the formats, see `references/ears-syntax.md` and `references/spec-format.md`. This repo's own `spec/` is a worked example.
