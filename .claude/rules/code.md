# Code

## Organization

- Follow existing naming, formatting, and module boundaries. Reuse nearby code and patterns before adding new ones.
- Keep business rules separate from presentation, transport, and storage when they can be tested on their own.
- Use the project's type system and configuration. Narrow uncertain input at its boundary and keep interface contracts explicit.
- Prefer small changes with clear names and one responsibility per unit. Add an abstraction only for a concrete need.
- Keep unrelated cleanup out of a change.
- Prefer early returns and named steps over nested ternaries and dense one-liners. Spell names out instead of abbreviating.
- Leave no unused code, imports, or dependencies behind.
- Write no comments, except to give a reason the code cannot show.
- Do not change a persisted or external name, such as a storage key, a serialized field, or a registered class name, when renaming code around it.
- Read a folder's README before changing that folder, and update the README when the change makes it outdated. If the README and the code disagree, the code is current.

## Tests

- Link tests to acceptance criteria and [domain rules](../../context/project-overview.md#domain-rules).
- Cover the relevant success, boundary, failure, and permission cases. A fix needs a test of the corrected behavior.
- Use test data and configured test environments.
- Run only checks that the repository defines or documents, with the package manager it uses.
