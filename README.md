# ai-context

ai-context is a reusable template for planning and building software with [Claude Code](https://code.claude.com/docs). It gives a project a place for product decisions, shared code rules, and a feature workflow with explicit review points.

This README describes this repository. It is not copied into your project.

## What is in the repository

| Path | What it is | Goes into your project |
| --- | --- | --- |
| [CLAUDE.md](CLAUDE.md) | How the agent works: approval, safety, libraries, verification, and Git | Yes |
| [.claude/rules/](.claude/rules/) | Code, UI, and data rules. UI and data rules load only with matching files | Yes, except `template-maintenance.md` |
| [.claude/skills/feature/](.claude/skills/feature/) | The `/feature` skill, its actions, and the spec template | Yes |
| [.claude/skills/cleanup/](.claude/skills/cleanup/) | The `/cleanup` skill for housekeeping checks | Yes |
| [.claude/settings.json](.claude/settings.json) | Blocks reading private `.env` files, asks before `git push`, and turns off AI attribution | Yes |
| [.mcp.json](.mcp.json) | MCP servers: Context7 for documentation and an optional read-only Neon entry | Yes |
| [context/](context/) | Project overview template, active feature record, and folders for specs and fixes | Yes |
| [optional-rules/](optional-rules/) | Rules for particular stacks, such as [web.md](optional-rules/web.md) and [i18n-rtl.md](optional-rules/i18n-rtl.md) | Only the ones you choose, into `.claude/rules/` |
| [docs/project-setup.md](docs/project-setup.md) | Instructions the agent follows to set up your project | No |

## Quick start

1. Discuss your idea with Claude Code: the problem, who has it, what belongs in the first version, and any stack choices.
2. In the same conversation, ask for the overview:

   > Read https://github.com/ShakThePrime/ai-context and follow `docs/project-setup.md`. Use our decisions to write only `context/project-overview.md` in my project, then stop for my review.

3. After you approve the overview, ask for the workspace:

   > Set up my project's workspace from https://github.com/ShakThePrime/ai-context, following `docs/project-setup.md`.

4. Set up the [MCP servers](docs/project-setup.md#mcp-servers). Context7 is used when the agent works with libraries and packages.
5. Commit the setup files on your project's local `dev` branch, then run `/feature plan`.

To give the agent a design to follow, put files of any type in `context/design/`. See [design references](docs/project-setup.md#design-references).

## Plan and build a feature

| Request | What happens |
| --- | --- |
| `/feature plan` | Writes specs from the approved overview. Commit them on `dev` so they can be loaded |
| `/feature load m0-01-baseline-check` | Makes that spec the active feature and waits for you |
| `/feature load <short description>` | Loads a small task without a spec file |
| `/feature start` | Creates or resumes the work branch and pauses after each goal for your review |
| `/feature test`, `/feature review` | Runs the relevant checks or reviews the changes against the spec |
| `/feature explain` | Explains the result and how the main changes work |
| `/feature complete` | Verifies the work, commits related changes in groups, and merges into local `dev` |

Spec names combine the milestone, a sequence number, and a short slug. `m1-02-date-only-conversion` is the second spec in milestone `M1`.

## Contribute to this template

Open a pull request against `main`. [template-maintenance.md](.claude/rules/template-maintenance.md) describes how to keep the files consistent.

## License

This template is released under the [MIT License](LICENSE).
