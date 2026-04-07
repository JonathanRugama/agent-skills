---
name: etl-code-review
description: Reviews SQL Server ETL stored procedures across data integrity, performance, and maintainability axes. Use when reviewing stored procedures that implement ETL logic — for PRs or legacy audit. Use when evaluating INSERT...SELECT, MERGE, CTEs, temp tables, or any T-SQL ETL pattern.
---

# ETL Code Review

## Overview

Specialized code review for SQL Server stored procedures that implement ETL (Extract, Transform, Load) logic. Extends the five-axis framework from `code-review-and-quality` with three ETL-specific axes: data integrity, ETL reliability, and performance at scale. Supports two modes: PR Review for new changes and Legacy Audit for existing processes.

## When to Use

- Reviewing stored procedures with ETL logic (INSERT...SELECT, MERGE, CTEs, temp tables, batch processing)
- Auditing legacy ETL processes to identify data integrity, performance, or reliability risks
- Before promoting ETL changes to production
- After data incidents to find root cause in ETL logic
- When onboarding to an existing ETL codebase

**When NOT to use:**

- Ad-hoc queries or reporting — use `code-review-and-quality` directly
- OLAP/cube processing — out of scope
- Application CRUD stored procedures (non-ETL) — use `code-review-and-quality`

## The Eight-Axis ETL Review

### Base Axes (from `code-review-and-quality` — apply these first)

1. **Correctness** — Does the ETL do what the spec says? Are edge cases handled?
2. **Readability & Simplicity** — Can another engineer understand the data flow without explanation?
3. **Security** — Is dynamic SQL parameterized? Are secrets out of code? See `security-and-hardening`.

### ETL-Specific Axes

#### 4. Data Integrity

Does the ETL preserve data correctness through every transformation?

- Are NULLs handled explicitly (not silently dropped or converted)?
- Are data types compatible between source and target (no implicit conversions)?
- Are duplicates detected before insert?
- Are referential integrity constraints respected?
- Are row counts validated pre and post load?
- Are transformation rules documented and verifiable?

#### 5. ETL Reliability

Will the ETL recover gracefully from failures?

- Is every DML operation wrapped in TRY...CATCH?
- Are transactions scoped correctly (not too broad, not missing)?
- Is the process idempotent (re-running produces the same result)?
- Are watermarks/checkpoints updated only after successful commit?
- Does the procedure log each step with row counts and status?
- Can a partial failure be detected and restarted?

#### 6. Performance & Scalability

Will the ETL perform at production volume?

- Are operations set-based (no cursors for row-by-row processing)?
- Is `SELECT *` avoided (explicit column lists)?
- Are temp tables indexed before large joins?
- Has the execution plan been reviewed (Index Seek vs Index Scan)?
- Are large operations batched to avoid lock escalation?
- Is `SET NOCOUNT ON` present?
- Are there implicit type conversions in JOINs or WHERE clauses?
- For volume-sensitive queries: tested with production-scale data?

#### 7. Data Lineage & Traceability

Can the data flow be traced from source to target?

- Is the source-to-target mapping clear from the code or documentation?
- Are transformation rules explicit (not buried in nested CASE expressions)?
- Are audit columns populated (CreatedDate, ModifiedDate, ETL_BatchID)?
- Is the execution logged with enough detail to reconstruct what happened?
- Can you answer "where did this row come from?" for any target row?

#### 8. Maintainability & Standards

Will this be maintainable by the next engineer?

- Does it follow naming conventions? (See `references/etl-sql-checklist.md`)
- Is the procedure modular (< 500 lines, single responsibility)?
- Are magic numbers and hardcoded values replaced with parameters or config tables?
- Is the header comment block present with source, target, and frequency?
- Are environment-specific references abstracted (synonyms, config tables)?

## PR Review Process

### Step 1: Understand the Data Flow

Before reading code, map the data flow:

```
SOURCE TABLE(S)       →  TRANSFORMATIONS      →  TARGET TABLE(S)
stg_Customer_Raw         Dedup, type convert,     dbo.DimCustomer
                         SCD Type 2 logic
```

Identify: What data moves? From where to where? What transformations apply?

### Step 2: Review Error Handling First

Error handling in ETL is equivalent to "review tests first" in application code — it reveals how the author thinks about failure:

```
- Is there TRY...CATCH?
- Is there a transaction with proper ROLLBACK?
- Is each step logged individually?
- What happens on partial failure?
- Is the error re-raised (THROW) after logging?
```

If error handling is absent or incomplete, flag it as **Critical** before proceeding.

### Step 3: Apply the Eight-Axis Review

Walk through the stored procedure with all eight axes. Load `stored-procedures-review.md` for the detailed checklist:

```
For each significant DML operation:
  1. Correctness: Does this match the source-to-target mapping?
  2. Readability: Can I follow the transformation logic?
  3. Security: Any dynamic SQL without parameterization?
  4. Data Integrity: NULLs handled? Types compatible? Duplicates checked?
  5. Reliability: Transaction scope correct? Idempotent?
  6. Performance: Set-based? Indexed? Execution plan reviewed?
  7. Lineage: Can I trace this data back to its source?
  8. Maintainability: Follows conventions? Documented? Modular?
```

### Step 4: Categorize Findings

Use the same severity labels as `code-review-and-quality`:

| Prefix | Meaning | Author Action |
|--------|---------|---------------|
| *(no prefix)* | Required change | Must address before merge |
| **Critical:** | Blocks merge | Data corruption risk, silent failure, SQL injection |
| **Nit:** | Minor, optional | Naming preference, formatting |
| **Optional:** / **Consider:** | Suggestion | Alternative approach worth considering |
| **FYI** | Informational | Context for future reference |

**ETL-specific Critical triggers:**
- Missing TRY...CATCH on any DML operation
- No transaction on multi-step operations
- SQL injection via string concatenation in dynamic SQL
- No row count validation (silent data loss risk)
- Cursor used where set-based operation is feasible
- NOLOCK applied to ETL source queries (dirty reads)

### Step 5: Verify

```
- [ ] Execution plan reviewed for key queries (actual plan, not estimated)
- [ ] Error handling covers all failure paths
- [ ] Data lineage documented (source → transform → target)
- [ ] Rollback strategy confirmed (what happens if step 3 of 5 fails?)
- [ ] Row count validation present at each significant step
- [ ] Naming conventions and standards followed (see references/etl-sql-checklist.md)
```

## Legacy Audit Process

When auditing existing ETL stored procedures (not a PR review):

### Step 1: Inventory

Catalog all objects in the ETL process:

```
OBJECTS TO CATALOG:
- Stored procedures: [list with dependencies]
- Source tables/views: [list with source systems]
- Staging tables: [list]
- Target tables: [list]
- SQL Agent jobs: [list with schedules]
- Linked servers: [if any]
```

### Step 2: Dependency Map

Map the execution order and data dependencies:

```
Job: Daily_Customer_ETL (02:00 AM)
  ├── Step 1: usp_ETL_Extract_Customer    [CRM → stg_Customer_Raw]
  ├── Step 2: usp_ETL_Validate_Customer   [stg_Customer_Raw → stg_Customer_Clean]
  ├── Step 3: usp_ETL_Load_DimCustomer    [stg_Customer_Clean → DimCustomer]
  └── Step 4: usp_ETL_Load_FactOrders     [depends on DimCustomer]
```

### Step 3: Risk Assessment

Evaluate each stored procedure against the eight axes. Prioritize findings:

| SP Name | Lines | Error Handling | Data Validation | Performance Risk | Priority |
|---------|-------|---------------|-----------------|------------------|----------|
| usp_ETL_Load_DimCustomer | 450 | TRY...CATCH ✓ | Row counts ✓ | Index Scan on JOIN | Medium |
| usp_ETL_Extract_Orders | 1200 | None ✗ | None ✗ | Cursor ✗ | **Critical** |

### Step 4: Remediation Plan

Output a prioritized action list:

```
REMEDIATION PLAN:

Critical (fix immediately):
1. [SP Name] — Add TRY...CATCH and transaction handling
2. [SP Name] — Replace cursor with set-based MERGE

Important (fix this sprint):
3. [SP Name] — Add row count validation between steps
4. [SP Name] — Split 1200-line SP into modular procedures

Suggestion (backlog):
5. [SP Name] — Refactor temp table usage for better index utilization
6. [SP Name] — Add watermark pattern for incremental loads
```

## Common Rationalizations

| Rationalization | Reality |
|---|---|
| "The SP works fine, it doesn't need review" | Legacy SPs accumulate invisible tech debt: blocking, silent data corruption, performance degradation as volume grows. "Works" today doesn't mean "works correctly" or "works at scale." |
| "It's just an INSERT, not complex" | An INSERT without validation can corrupt data in cascade. Code simplicity does not imply low risk — a one-line INSERT into the wrong table is catastrophic. |
| "I can't do TDD with stored procedures" | You can validate with test data, T-SQL assertions, and pre/post result comparison. The `test-driven-development` Prove-It pattern applies: reproduce the data scenario, verify the transformation. |
| "Auditing legacy is too much work" | Audit incrementally — one SP per sprint. Each audit prevents potential production incidents. The cost of an unaudited ETL failure far exceeds the audit cost. |
| "The query plan looks good" | An optimal plan with 1K rows can be catastrophic with 10M. Always validate execution plans with representative production volume. Plans change with data distribution. |
| "We'll add error handling later" | Later never comes. An ETL without TRY...CATCH will fail silently in production, and you'll discover the problem through corrupted data, not an error alert. |

## Red Flags

- Stored procedures with > 500 lines without modularization
- Cursors where a set-based approach works
- No transactions on multi-step ETL operations
- String concatenation in dynamic SQL (SQL injection risk)
- No logging or error handling (missing TRY...CATCH)
- No data validation between source and target
- ETL processes without documented data lineage
- MERGE without concurrency handling (missing HOLDLOCK)
- `SELECT *` in any part of the ETL pipeline
- `NOLOCK` applied indiscriminately to ETL source queries
- Magic numbers or hardcoded dates in transformation logic
- Row counts never checked after DML operations
- Single transaction wrapping entire multi-hour ETL process

## Verification

After review is complete:

- [ ] All eight axes evaluated (5 base + 3 ETL-specific)
- [ ] `stored-procedures-review.md` checklist completed for detailed items
- [ ] Findings categorized with severity labels (Critical, Important, Nit, FYI)
- [ ] Data lineage documented (source → transformation → target)
- [ ] Execution plan reviewed for critical queries
- [ ] Error handling and rollback strategy verified
- [ ] Standards checked against `references/etl-sql-checklist.md`
- [ ] For legacy audit: remediation plan with priorities delivered
