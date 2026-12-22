# ai-context

ai-context is a reusable template for planning and building web apps with [Claude Code](https://code.claude.com/docs). It gives each project a place to record product decisions, shared coding standards, and a feature workflow with explicit review points.

**Using this repo after discussing an idea with an agent?** Start with the [agent project setup guide](docs/project-setup.md).

**Asking for an overview only?** The agent reads this template and writes only `context/project-overview.md` in your target project. Workspace setup, feature planning, and implementation each require an explicit request.

New project files, including the overview and specs, are written in English. The conversation can stay in your language, and the app can use any localized UI copy the project requires.

## From idea to project overview

1. Discuss your idea with Claude Code. Start with the problem, who has it, what belongs in the MVP, and any stack choices you've already made.
2. Share this repository in the same conversation. A short prompt like the one below points the agent to the setup guide. If you start a new conversation, include a summary of your decisions.
3. Review the overview and recommended coding guides. With access to your project folder, the agent writes `context/project-overview.md` there. Without a writable project folder, it returns the completed Markdown. Open decisions go in **Open questions, decisions, and references**.

> Read https://github.com/ShakThePrime/ai-context and use the decisions from our conversation to create only `context/project-overview.md` in my project. Follow the overview instructions in the agent project setup guide and stop for my review.

## Set up your project repository

When you're ready, ask the agent to set up the workspace. These paths go in the same locations in your project. The agent adds missing files and applies the `.gitignore` rules when it can write to the project. You can also copy them manually. If you already have a `CLAUDE.md`, the agent preserves its rules and tool-generated sections, adds the missing links, and puts any missing shared workflow rules in a separate imported file.

| Path | What it does |
| --- | --- |
| [CLAUDE.md](CLAUDE.md) | Defines the coding, review, verification, and Git workflow. Claude Code loads it in every session. |
| [.claude/settings.json](.claude/settings.json) | Blocks reading private `.env` files, asks before `git push`, and turns off AI attribution in commits and PRs. |
| [.mcp.json](.mcp.json) | Configures the project's MCP servers: Context7 for documentation and an optional read-only Neon entry. |
| [context/project-overview.md](context/project-overview.md) | Holds your product decisions. Use the completed overview from your conversation. |
| [context/coding-standards.md](context/coding-standards.md) | Defines the shared coding standards. |
| [context/current-feature.md](context/current-feature.md) | Tracks the active feature and completion history. |
| [context/features/](context/features/) and [context/fixes/](context/fixes/) | Hold feature specs and fix specs. |
| `context/design/` | Optional folder you create for design files. See [Design references](#design-references). |
| [.claude/skills/feature/](.claude/skills/feature/) | Contains the feature skill (`/feature`) and the instructions for each action. |

The overview holds your product decisions. Keep the shared workflow files as the baseline. The agent updates specs and the active feature record later as you use the workflow. Keep these team files in Git and use `.gitignore` for private files, local state, and generated output for your stack. [Version control rules](context/coding-standards.md#version-control-and-generated-files)

Choose the relevant guides from [context/optional/](context/optional/). Copy them directly into your project's `context/` folder yourself or ask the agent to copy them. Link installed guides under **Additional coding standards** in `project-overview.md`. For example, use [web-ui-standards.md](context/optional/web-ui-standards.md) for a browser UI, including one built with JSX. If a recurring coding or verification need has no suitable guide, the agent can propose one and write it in your project after you approve. Use `N/A` when no guides apply.

### Configure Context7

The coding workflow in [CLAUDE.md](CLAUDE.md) uses Context7 before new library APIs and package installs. You can prepare the overview and feature specs while configuring it.

1. Copy [.mcp.json](.mcp.json) to your project root, or merge its server entries into an existing `.mcp.json`. Remove the `neon` entry if the project does not use Neon.
2. Start `claude` in the project and approve the project servers when asked.
3. Run `/mcp` to check the servers. The Neon entry uses `?readonly=true` and signs in through your browser on first use.
4. Run `claude mcp list` and check that `context7` shows as connected. To confirm the connection, ask Claude to look up documentation for a library you use.

Context7 works without an API key at a lower rate limit. To use a key, add `"headers": { "Authorization": "Bearer ${CONTEXT7_API_KEY}" }` to the `context7` entry and set `CONTEXT7_API_KEY` in your shell. Keep the key itself out of `.mcp.json`. [Claude Code MCP setup](https://code.claude.com/docs/en/mcp)

## Design references

To give the agent a design to follow, create `context/design/` and put your design files there. Any file type from any tool works, such as images, mockups, HTML or component code, PDFs, design tokens, or notes. When the folder has files, the agent treats them as the primary design reference. Without it, planning and implementation continue from the overview and the existing design system. [Design reference rules](docs/project-setup.md#design-references)

## Plan and build a feature

After approving the overview, commit the setup files and any design files on your project's local `dev` branch. If `dev` does not exist, create it from the intended starting point. The agent then asks whether to start feature planning. Request `feature plan` when you're ready. The [feature workflow](.claude/skills/feature/SKILL.md) defines the other actions.

Feature specs in `context/features/` are named by milestone, sequence, and a short kebab-case slug. For example, `m0-01-baseline-check.md` is the first spec in `M0`, and `m1-02-date-only-conversion.md` is the second in `M1`. Numbering starts at `01` in each milestone. To load a spec, use its full filename stem.

| Request | What happens |
| --- | --- |
| `feature plan` | Generates English specs from the approved overview and links relevant design files in UI specs. Record the specs on `dev` so the agent can load them. |
| `feature load m0-01-baseline-check` | Loads `context/features/m0-01-baseline-check.md` into the active feature record and waits for you to start. |
| `feature start` | Creates or resumes the work branch. The agent pauses after each goal and continues when you confirm your review. |
| `feature test` / `feature review` | Runs the relevant checks or reviews the changes against the spec. |
| `feature explain` | Explains the result and how the main changes work. |
| `feature complete` | Verifies the reviewed work, records completion, commits it, and merges it into local `dev`. |

## Contribute to this template

Open a pull request against `main` for changes to the shared template.

## License

This template is released under the [MIT License](LICENSE).
