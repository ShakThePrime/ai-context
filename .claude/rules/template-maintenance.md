# Maintaining this template

These rules apply only to the `ai-context` repository. Do not copy this file into a target project.

## One home per rule

| Content | Home |
| --- | --- |
| How the agent behaves | `CLAUDE.md` |
| Code quality | `.claude/rules/`, and `optional-rules/` for stack-specific rules |
| Workflow steps | `.claude/skills/feature/` |
| Facts about one project | `context/` |
| Setting up a target project | `docs/project-setup.md` |

State a rule in its home only. Other files link to it. `README.md` describes this repository only. It is never copied into a target project and holds no rule that the agent needs there.

## Changing a rule or a path

- Search the repository for every mention before changing it.
- Update the dependent files in the same change, including `README.md` and `docs/project-setup.md`.
- Keep the template independent of any stack. Stack-specific content belongs in `optional-rules/`.
- A new shared file needs an entry in the README table and in the setup copy list.
- Finish by checking that relative links resolve and no old name or path remains.
