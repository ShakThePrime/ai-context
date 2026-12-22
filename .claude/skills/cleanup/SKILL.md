---
name: cleanup
description: Report housekeeping problems in the repository, and fix the ones the owner picks. Run only when asked.
argument-hint: check|run
disable-model-invocation: true
---

# Cleanup

Mode: `$ARGUMENTS`. Treat an empty value as `check`.

Look for:

1. Unused files, imports, exports, and dependencies.
2. Leftover debug output, commented-out code, stale TODOs, and suppressed type or lint errors that are no longer needed.
3. Files in `context/`, README files, and setup docs that no longer match the project.
4. `History` entries in `context/current-feature.md` that are out of order.
5. Variable names missing from the example environment file, compared with the names the code reads. Do not open private environment files.

Use the project's configured tools where they exist. Report numbered findings with their paths.

- `check`: change nothing.
- `run`: after the report, ask which numbers to fix, then fix only those.
