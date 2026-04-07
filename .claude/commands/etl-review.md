---
description: Review SQL Server ETL stored procedures — data integrity, performance, reliability
---

Invoke the agent-skills:etl-code-review skill.

Review the current SQL Server ETL stored procedures across all eight axes:

1. **Correctness** — Does the ETL match the spec? Edge cases handled?
2. **Readability** — Can the data flow be followed without explanation?
3. **Security** — Dynamic SQL parameterized? Secrets out of code? (Use `security-and-hardening` skill)
4. **Data Integrity** — NULLs handled? Types compatible? Row counts validated?
5. **ETL Reliability** — TRY...CATCH? Transactions? Idempotent? Logged per step?
6. **Performance** — Set-based? Indexed? Execution plan clean? Batched for volume?
7. **Data Lineage** — Source-to-target traceable? Transformations documented?
8. **Maintainability** — Naming conventions? Modular? Standards compliant?

Map the data flow first (source → transformations → target), then apply the eight-axis review.
Categorize findings as Critical, Important, or Suggestion.
Output a structured review with specific file:line references and fix recommendations.
Load `stored-procedures-review.md` for the detailed checklist.
Check standards against `references/etl-sql-checklist.md`.
