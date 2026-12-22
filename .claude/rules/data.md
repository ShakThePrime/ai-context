---
paths:
  - "**/{api,server,db,database,migrations,models,repositories}/**"
  - "**/*.{sql,prisma}"
---

# Data and server boundaries

- Validate external input at the boundary.
- Enforce authentication and resource-level authorization on the server wherever access is required. Apply ownership constraints in data access.
- Return useful client-facing errors. Keep sensitive values out of responses and logs, and use placeholders in example configuration.
- In a migration, account for existing data.
- Make a request or job safe to retry when it can run again.
