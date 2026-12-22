# Code

## Organization

- Follow existing naming, formatting, and module boundaries. Reuse nearby code and patterns before adding new ones.
- Keep business rules separate from presentation, transport, and storage when they can be tested on their own.
- Use the project's type system and configuration. Narrow uncertain input at its boundary and keep interface contracts explicit.
- Prefer small changes with clear names and one responsibility per unit. Add an abstraction only for a concrete need.
- Keep unrelated cleanup out of a change.

## Tests

- Link tests to acceptance criteria and [domain rules](../../context/project-overview.md#domain-rules).
- Cover the relevant success, boundary, failure, and permission cases. A fix needs a test of the corrected behavior.
- Use test data and configured test environments.
- Run only checks that the repository defines or documents, with the package manager it uses.
