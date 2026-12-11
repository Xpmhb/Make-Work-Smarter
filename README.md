# Make Work Smarter

Workshop skills for running projects, checking work, documenting a brand, and keeping files useful across AI sessions.

## Choose a skill

| Skill | Try it |
|---|---|
| [Grill Me](skills/grill-me/) | “Challenge my launch plan before I commit to it.” |
| [Project Thread Operator](skills/project-thread-operator/) | “Start this project. Track decisions, blockers, and the next action.” |
| [Technical Work Auditor](skills/technical-work-auditor/) | Audit this BigQuery result. Show an independent check and explain what remains uncertain. |
| [Validate Data](skills/validate-data/) | “Check the joins, denominator, and reporting period behind this chart.” |
| [Claim Evidence Review](skills/claim-evidence-review/) | “Compare this executive summary with the source records. Which discrepancies could change the decision?” |
| [Brand Design Guide](skills/brand-design-guide/) | “Start my brand intake. Use our current guide and approved assets, then interview me until we can approve DESIGN.md.” |
| [File & Context Manager](skills/file-context-manager/) | “Map this project to a Unix-style layout, preview useful moves, and prepare a handoff for the next session.” |

## Install for Codex

Download the [repository ZIP](https://github.com/Xpmhb/Make-Work-Smarter/archive/refs/heads/main.zip) and extract it, or clone this repository. Copy a complete folder from `skills/` into `~/.agents/skills/` for personal use or `.agents/skills/` in a project. Start a new session and invoke the folder name with a dollar sign, for example `$brand-design-guide`. Keep each folder's supporting references and license with it.

## Superpowers

[Superpowers by Jesse Vincent and contributors](https://github.com/obra/superpowers) is a companion collection for software projects, including brainstorming, implementation planning, test-driven development, and debugging. Use the [upstream installation guide](https://github.com/obra/superpowers/blob/22f0b463e7a5e579904dd6211a520321035526f7/README.md#installation) to set it up in your coding agent.

**Workshop ZIP users:** [Download the matching Superpowers ZIP](https://github.com/obra/superpowers/archive/22f0b463e7a5e579904dd6211a520321035526f7.zip) separately. **Git users:** from the workshop repository root, run `git submodule update --init -- collections/superpowers` to fetch the pinned collection.

## Additional audit workflows

- **Requirements versus delivery plan.** In a [GitHub Spec Kit](https://github.com/github/spec-kit) project, generate the specification, plan, and tasks, then invoke the installed Analyze command. The [pinned command template](workflows/spec-kit/analyze.md) is included for reference and depends on Spec Kit's generated project files, scripts, and command substitutions.
- **Research manuscripts and citations.** Steven Denney's [Claim–Source Fact Checker](https://github.com/scdenney/open-science-skills/blob/71f2c6f653c8ccee29a4f3511ae39267bfc2b586/plugin/skills/fact-check/SKILL.md) checks manuscripts against a per-source Markdown library. Obtain it from the author under its [CC BY-NC 4.0 license](https://github.com/scdenney/open-science-skills/blob/71f2c6f653c8ccee29a4f3511ae39267bfc2b586/LICENSE). The workshop's Claim Evidence Review is a separate implementation.

## Credits and further reading

- Grill Me bundles interview instructions from [Matt Pocock's skills](https://github.com/mattpocock/skills), with the [MIT license](skills/grill-me/LICENSE).
- Validate Data and its connector notes come from [Anthropic's data plugin](https://github.com/anthropics/knowledge-work-plugins/tree/ac1fedc80c3113d3e2dee55b7c5a17ff887d0c25/data), with the [Apache 2.0 license](skills/validate-data/LICENSE). Supply the query and results or connect an authorized data source for live checks.
- The Analyze template comes from [GitHub Spec Kit](https://github.com/github/spec-kit/blob/b10918fb7769002c678cfdd1c0f18de8b5f4b26e/templates/commands/analyze.md), with the [MIT license](workflows/spec-kit/LICENSE).
- For structured design tokens and interchange, see the [Google Labs DESIGN.md specification](https://github.com/google-labs-code/design.md/blob/main/docs/spec.md).
- For more on retrieving context from files as needed, see [Filesystem Context](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering/tree/main/skills/filesystem-context).
