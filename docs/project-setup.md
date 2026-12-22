# Project setup for coding agents

Use this guide when the owner shares `ai-context` after discussing a project idea. Follow the scope of the current request. Treat the project description, examples, and statements about what the eventual product should do as inputs to the overview.

Write new files and new content in English, including the overview, feature and fix specs, rules, comments, and filenames. This applies even when the owner speaks another language. Preserve required localized UI strings and exact names or quoted values. Reply to the owner in the conversation language.

| Owner request | Authorized work |
| --- | --- |
| Review this template | Read the repository and explain the relevant workflow. |
| Prepare `project-overview.md` | Read the template and write only `context/project-overview.md` in the destination project. |
| Set up the workspace | Prepare the requested overview and shared workflow files, including `.gitignore`. |
| `feature plan` | Produce English specs from the agreed overview and, where present, the design files in `context/design/`. |
| `feature start` or an explicit request to implement a loaded feature | Follow the feature workflow for implementation. |

If the owner asks you to review the repository so you can create an overview, follow the overview scope. During overview preparation and workspace setup, leave product code, scaffolding, dependencies, builds, and Git state alone. A product description or repo link does not authorize implementation.

Use the deliverable and scope agreed in the conversation to interpret a general request to apply the template. If it remains unclear whether the owner wants an overview or workspace setup as well, ask one focused question before editing. An explicit workspace setup request includes the shared files listed below. The template's `README.md` describes the template repository. It is not an instruction for the target project.

## Prepare the overview

1. Read the preceding discussion and any notes the owner provided. Use the latest agreed decisions. Ask for the discussion or a summary if neither is available.
2. Read the [project overview template](../context/project-overview.md). Keep every core section, delete the optional sections that do not apply, and fill the rest with the project's goals, audience, MVP scope, flows, domain rules, and agreed stack. Walk through the first usable flow from a new user's starting state. Record unresolved choices, conflicts, and tentative ideas under **Open questions, decisions, and references**. For each decision that blocks a milestone, identify the affected flow, such as how a new user gets access when the first milestone requires sign-in. Use `N/A` for an inapplicable field inside a section that stays.
3. Write only `context/project-overview.md` in the owner's project workspace or designated copy. When an overview already exists, keep details that still apply and update it with agreed decisions. If there is no writable project destination, return the completed Markdown and its intended path.
4. Report the overview and ask the owner to review it. For a project with a user interface, mention the optional design folder described below. For an overview-only request, keep filesystem edits limited to the overview and wait for the owner's reply.

## Prepare the project files

Follow this section only when the owner explicitly requests workspace setup.

Get the files from a local clone or download of the template and copy them unchanged. Do not recreate a file from memory or from a summary of a web page. If you cannot get the exact files, give the owner the list instead.

### Files to copy

| Path | Notes |
| --- | --- |
| `CLAUDE.md` | |
| `.claude/rules/code.md`, `ui.md`, `data.md` | Selected [optional rules](#recommend-optional-rules) go in the same folder |
| `.claude/skills/feature/`, `.claude/skills/cleanup/` | The whole folders |
| `.claude/settings.json` | |
| `.mcp.json` | |
| `context/project-overview.md` | The overview written for this project, not the blank template |
| `context/current-feature.md` | |
| `context/features/`, `context/fixes/` | With their `.gitkeep` files |

Never copy `README.md`, `LICENSE`, `.github/`, `docs/`, `.claude/rules/template-maintenance.md`, or the `optional-rules/` folder itself.

### Steps

1. Copy the missing files from the table. Preserve the instructions, specs, and active feature record already in the project.
2. If the project already has a `CLAUDE.md`, preserve its project-specific rules and tool-generated sections, such as the output of `/init`. Add only what is missing.
   - If the shared workflow rules are neither present nor linked, put them in `.claude/rules/agent-workflow.md`, which Claude Code loads automatically. Use the template's `CLAUDE.md` as the source, rebase its relative links, and check that they resolve.
   - Reuse an existing shared workflow file where it already covers the same rules. If a template rule conflicts with an existing rule, ask the owner how to resolve it.
3. If the project already has an `.mcp.json` or `.claude/settings.json`, add the missing entries and keep the existing ones. Remove the `neon` server if the project does not use Neon.
4. Fill the **Project** section of `CLAUDE.md` from the overview and the project's manifests. Keep a placeholder, or write `N/A`, where the answer is not known yet.
5. Create or update the destination's `.gitignore` using [the version control rules](#version-control). Verify that team context remains trackable and that local output and private files for the actual stack are ignored.
6. If the project has a formatter, offer to run it after every edit with a hook in `.claude/settings.json`. Replace the command with the project's own, and add it only when the owner agrees:

   ```json
   "hooks": {
     "PostToolUse": [
       {
         "matcher": "Edit|Write",
         "hooks": [
           { "type": "command", "command": "cd \"$CLAUDE_PROJECT_DIR\" && npm run format --silent" }
         ]
       }
     ]
   }
   ```

7. When the owner asks to refresh an existing setup, compare every file in [the copy table](#files-to-copy) with the current template. Apply the requested updates and preserve the project's own rules and specs.

If there is no writable project destination, give the owner the files to copy and any applicable `.gitignore` entries. Provide the completed overview as Markdown if they requested it. Feature specs, product code, tool setup, and Git actions belong to later requests.

## MCP servers

The template's `.mcp.json` configures Context7 and a read-only Neon server. Give the owner these steps:

1. Start `claude` in the project and approve the project servers when asked.
2. Run `/mcp` to check them. Neon signs in through the browser on first use.
3. Run `claude mcp list` and check that `context7` shows as connected.

Context7 works without an API key at a lower rate limit. To use a key, add `"headers": { "Authorization": "Bearer ${CONTEXT7_API_KEY}" }` to the `context7` entry and set `CONTEXT7_API_KEY` in the shell. Keep the key itself out of `.mcp.json`. [Claude Code MCP setup](https://code.claude.com/docs/en/mcp)

## Version control

- Track `CLAUDE.md`, `.claude/rules/`, `.claude/skills/`, `.claude/settings.json`, `.mcp.json`, and everything under `context/`, including design files. Narrow an ignore rule that hides them, such as a blanket `.claude/` or `context/` rule or a global image extension rule.
- Keep the existing `.gitignore` rules and add entries for local files and generated output of the actual stack, such as dependency folders, build output, coverage, and test reports.
- Ignore private environment files, credentials, and local agent state, including `.claude/settings.local.json` and `CLAUDE.local.md`. When ignoring `.env.*`, keep sanitized examples such as `!.env.example`.
- Keep dependency lockfiles tracked. Keep credentials out of `.mcp.json` and use environment variable references.
- Verify with `git check-ignore --no-index` on sample local files and team paths. If a private file is already tracked, report its path without opening it or changing history.

## Recommend optional rules

Inspect [optional-rules/](../optional-rules/) and match the rules to the agreed stack. Give the owner the source path, the destination under the project's `.claude/rules/`, and a short reason. For example, a browser UI can use [web.md](../optional-rules/web.md) at `.claude/rules/web.md`.

Copy a rule during workspace setup when the owner has requested it or authorized you to choose. Preserve existing rules in the destination, and adjust the `paths` patterns of copied and shared rules to the project's folders. For overview-only work, suggest rules in the reply.

If no rule or project document covers a recurring coding or verification need, propose a project rule: what it covers, why it is needed, and its path. Write it only after approval.

Under **Project rules beyond the shared ones** in the overview, link the added rules. Mark rules awaiting a copy or approval as pending, and state the condition when a choice depends on an open stack decision. Use `N/A` when none apply.

## Design references

Design references are optional. The owner can put design files in `context/design/`. Any file type and any source is accepted, such as images, mockups, HTML or component code, PDFs, design tokens, or written notes.

1. If `context/design/` exists and contains files, inspect them and treat them as the primary design or reference for the UI. Link each file under **Design references** in the overview and note which screen, state, or design detail it defines.
2. Use the design files for how the UI looks and the overview for how it behaves. If they conflict, or a file's purpose is unclear, ask the owner. Report any file you cannot open.
3. If the folder is missing or empty, tell the owner once that they can add design files there, then continue without waiting. Help write a prompt for a design tool only when the owner asks.

## Hand off for review

Report the overview path or provide the completed Markdown. Summarize the files prepared, open decisions, and optional rules awaiting a copy or approval. Give the next action for the current stage.

Once the overview is approved, check the planning inputs on local `dev`. Inspect the Git status and the branch contents to verify that the intended overview, shared setup files, and any design files are committed there. Report the exact missing or uncommitted paths if preparation is still pending. Once those inputs are ready, ask the owner whether to run `feature plan`. Explain that it creates ordered English Markdown specs under `context/features/` and links the applicable design files. Wait for an explicit planning request before writing specs.

During workspace setup, report whether Context7 is usable for this project. If it is missing or the connection is unverified, point the owner to [MCP servers](#mcp-servers). Keep that separate from the prerequisites for documentation-only planning. Follow [CLAUDE.md](../CLAUDE.md) and the [feature workflow](../.claude/skills/feature/SKILL.md) for subsequent work.
