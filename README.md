# EARS (Easy Approach to Requirements Syntax) Chained Statement Maintainer

A Cursor plugin that keeps another Cursor plugin logically consistent. It turns every logic-bearing markdown file (skills, rules, references, agents, commands) into one master document of chained EARS statements and checks each later change against that document.

## What it does
What it does is fairly simple: it ingests and converts your all of the logic containing files in folder such as skills, rules, references, etc., distills and converts the prose markdown into [EARS statements](https://alistairmavin.com/ears/), and then creates a chained document that enumerates every file and discernible function. The result is a one large master document that is then consulted during future changes. Logical contradictions or gaps throughout the plugin are surfaced for resolution, and if all contradictions or gaps are resolved then the EARS master document is updated along with your changes to stay in sync. This helps provide a TDD-like (Test-Driven Development) style approach to making large 

## How to use
You must manually init your plugin by calling the /ears-init skill in your plugin's repo. After that, it will consult the EARS master document automatically on every new change and new plan.

To initialize only some folders, pass `--target=`, for example `/ears-init --target=skills/foo --target=rules` or `/ears-init --target=skills/foo,rules`. The targeted folders are saved as `scope` in `spec/sources.json`, and later checks and compiles stay within them. If any target is not a valid folder, init stops and shows help with the invalid values, the closest matching folders, and the usage line. Running `/ears-init` again on an existing spec skips files that are already initialized: it only checks that the master document covers them and adds any missing statements.

Check out my [blog post](https://www.johnobrien.dev/posts/ears-easy-approach-to-requirements-syntax-master-ledgers-for-syndicating-logical-coherence-in-markdown-plugins) that breaks down the reasons I created this plugin, including why it's uniquely called for to address gaps in large Cursor plugins. The same strategy could be refactored for other platforms (Codex, etc).

Please submit any issues. Feel free to fork.

## Lifecycle

1. **Install.** Nothing happens yet. The rules do nothing until `spec/EARS.md` exists.
2. **Initialize manually.** Ask the agent to "initialize EARS" (the `ears-init` skill). It scans the markdown, asks you about every contradiction or ambiguity it finds, and then produces a Plan. That Plan includes the markdown cleanups and the spec build. To start with only some folders, run `/ears-init --target=<folder>` (repeatable, or comma-separated). You can run it again later with other targets: folders that are already initialized are skipped, and only their coverage gaps are filled.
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

## More Background

Based on the work of [Alistair Mavin and the team at Rolls-Royce](https://alistairmavin.com/ears/). EARS is essentially a lightweight formatting for standardizing logical syllogisms to leverage them as sources of truth for syndicating prose markdown logical continuity throughout Cursor plugin repos. The idea is that when Cursor plugins get big enough, trusting that your prose markdown stays logically consistent over time gets more difficult. An EARS master document provides a way to instantiate a distilled form of your plugin's markdown prose in a single document that is easier, and vastly cheaper to maintain, and more importantly, to build trust. It also creates a defensive scaffolding for Cursor plugins to survive maintenance ownership changes. New maintainers can see exactly how their approach to logic might be clashing with the previous maintainers, and adapt accordingly. This as opposed to new maintainers, or current ones, for that matter, having to parse changes and Plans to intuit places where changes to markdown are likely to cause side effects with other parts of the plugin's workflow. Maintainers can continue to do what they were doing before, but with the added guardrail of knowing a source of truth for the logic exists in a persisted state that is easy to parse, easy to read, and easy to reference, for both people and LLM's.

This is a **Proof Of Concept.** Try it out on a test branch of your plugin first to observe and review the master document. Depending on AI model chosen and how big your plugin is today, the first initialization and any issue remediation found through that might have larger costs. You can use the --target= flag for targeting single folders to test it out and review the results (see below). For example, my initialization on an entire 120k word Cursor plugin found 99 issues, 15 "major" logical contradictions. It cost a little over $100 using Opus 5.5 medium to remediate them all once I had provided answers to resolve the contradictions (circa December, 2026). After that the costs ideally for targeted changes shouldn't greatly inflate your regular plugin development costs. The EARS master doc can be removed at any time from your plugin with no cost (since it's only an additional QA layer, your plugin should never become dependent on it).
