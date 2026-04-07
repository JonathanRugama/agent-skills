# Stored Procedures ETL Review Checklist

Detailed review checklist for SQL Server stored procedures that implement ETL logic. Load this checklist during Step 3 of the PR Review Process or Step 3 of the Legacy Audit Process.

## Data Flow Patterns

### INSERT...SELECT

- [ ] Column list explicit in both INSERT and SELECT (no `SELECT *`)
- [ ] Column order matches between INSERT and SELECT
- [ ] Data types compatible without implicit conversion
- [ ] NULLable source columns handled (ISNULL, COALESCE, or explicit WHERE filter)
- [ ] Target table constraints won't reject valid data (CHECK, UNIQUE, FK)
- [ ] Row count captured after insert: `SET @RowsInserted = @@ROWCOUNT`

### MERGE

- [ ] ON clause produces a unique match (no many-to-many joins)
- [ ] HOLDLOCK hint used to prevent race conditions under concurrency
- [ ] WHEN NOT MATCHED BY SOURCE handled explicitly (or documented why omitted)
- [ ] Output clause captures affected rows for audit/logging
- [ ] Tested with empty source, empty target, and duplicate key scenarios

```sql
-- Safe MERGE pattern
MERGE dbo.DimCustomer AS tgt
USING stg_Customer AS src
    ON tgt.CustomerID = src.CustomerID
WHEN MATCHED AND (tgt.Email <> src.Email OR tgt.Phone <> src.Phone) THEN
    UPDATE SET tgt.Email = src.Email, tgt.Phone = src.Phone, tgt.ModifiedDate = SYSDATETIME()
WHEN NOT MATCHED BY TARGET THEN
    INSERT (CustomerID, Email, Phone, CreatedDate)
    VALUES (src.CustomerID, src.Email, src.Phone, SYSDATETIME())
OPTION (HOLDLOCK);  -- prevent race conditions

SET @RowsMerged = @@ROWCOUNT;
```

### CTEs (Common Table Expressions)

- [ ] Recursive CTEs have MAXRECURSION limit set
- [ ] CTEs used for readability, not as performance optimization (they don't materialize)
- [ ] For large datasets: consider temp table with index instead of CTE
- [ ] CTE not referenced multiple times in the same query (causes re-execution)

### Temp Tables vs Table Variables

| Use Temp Tables (#) When | Use Table Variables (@) When |
|---|---|
| > 1,000 rows expected | < 1,000 rows expected |
| Need indexes for joins | Simple pass-through, no joins |
| Need statistics for query optimizer | Used in single statement |
| Multi-step processing | Return value from function |

- [ ] Temp tables have explicit CREATE TABLE (not SELECT INTO) when indexes needed
- [ ] Indexes created on temp tables before large joins
- [ ] Table variables not used with > 1,000 rows (optimizer assumes 1 row)
- [ ] Temp tables cleaned up in error handler or at procedure end

## Performance Checklist

### Required Settings

- [ ] `SET NOCOUNT ON` at procedure start (reduces network chatter)
- [ ] `SET XACT_ABORT ON` for consistent transaction rollback behavior
- [ ] `SET ANSI_NULLS ON` and `SET QUOTED_IDENTIFIER ON` for consistent behavior

### Query Patterns

- [ ] No cursors — use set-based operations (INSERT...SELECT, MERGE, UPDATE...FROM)
- [ ] If cursor unavoidable: uses FAST_FORWARD (read-only, forward-only) and is documented why
- [ ] No `SELECT *` — explicit column list everywhere
- [ ] No correlated subqueries in large datasets — use JOIN or CTE
- [ ] WHERE clauses are SARGable (no functions on indexed columns)
- [ ] `EXISTS` used instead of `COUNT(*) > 0` for existence checks
- [ ] `UNION ALL` used instead of `UNION` when duplicates are acceptable

### Index and Plan Awareness

- [ ] Execution plan reviewed for key operations (actual plan, not estimated)
- [ ] No Index Scans on large tables where Index Seek is possible
- [ ] No implicit type conversions in JOIN or WHERE clauses (causes scan)
- [ ] `OPTION (RECOMPILE)` used for parameter-sniffing-sensitive queries
- [ ] `MAXDOP` hint used when parallelism needs control
- [ ] Statistics are current on tables involved in complex joins

### Batch Processing

- [ ] Large operations (> 100K rows) processed in batches to avoid lock escalation
- [ ] Batch size configurable (parameter or config table, not hardcoded)
- [ ] Each batch committed independently (partial progress preserved on failure)
- [ ] Progress logged per batch for monitoring

```sql
-- Batch processing pattern
DECLARE @BatchSize INT = 10000, @RowsAffected INT = 1;

WHILE @RowsAffected > 0
BEGIN
    DELETE TOP (@BatchSize) FROM dbo.StagingTable
    OUTPUT DELETED.* INTO dbo.TargetTable
    WHERE ProcessedFlag = 0;

    SET @RowsAffected = @@ROWCOUNT;
    -- Log progress per batch
END
```

## Error Handling

### Required Pattern

Every ETL stored procedure must implement this structure:

```sql
CREATE OR ALTER PROCEDURE dbo.usp_ETL_Load_DimCustomer
    @ExecutionID UNIQUEIDENTIFIER = NULL
AS
BEGIN
    SET NOCOUNT ON;
    SET XACT_ABORT ON;

    DECLARE @ProcName NVARCHAR(256) = OBJECT_NAME(@@PROCID);
    DECLARE @Step NVARCHAR(256);
    DECLARE @RowCount INT;

    BEGIN TRY
        -- Step 1: Validate source data
        SET @Step = 'Validate source data';
        EXEC dbo.usp_ETL_LogStep @ProcName, @Step, NULL, 'Started';

        -- validation logic here

        SET @RowCount = @@ROWCOUNT;
        EXEC dbo.usp_ETL_LogStep @ProcName, @Step, @RowCount, 'Success';

        -- Step 2: Transform and load
        SET @Step = 'Transform and load';
        EXEC dbo.usp_ETL_LogStep @ProcName, @Step, NULL, 'Started';

        BEGIN TRANSACTION;
        -- ETL logic here
        COMMIT TRANSACTION;

        SET @RowCount = @@ROWCOUNT;
        EXEC dbo.usp_ETL_LogStep @ProcName, @Step, @RowCount, 'Success';

    END TRY
    BEGIN CATCH
        IF @@TRANCOUNT > 0 ROLLBACK TRANSACTION;

        EXEC dbo.usp_ETL_LogStep @ProcName, @Step, NULL, 'Error',
            @ErrorMessage = ERROR_MESSAGE(),
            @ErrorLine = ERROR_LINE();

        THROW;
    END CATCH
END
```

### Error Handling Checklist

- [ ] Every SP wrapped in TRY...CATCH
- [ ] CATCH block checks `@@TRANCOUNT` before ROLLBACK
- [ ] Error details logged: ERROR_MESSAGE(), ERROR_LINE(), ERROR_PROCEDURE()
- [ ] THROW used (not RAISERROR) to re-raise original error
- [ ] Transaction scope is minimal (don't wrap entire SP if only some steps need it)
- [ ] Nested SPs handle transactions correctly (check @@TRANCOUNT before BEGIN TRAN)

## Data Validation Patterns

### Pre-Load Validation

- [ ] Source row count captured before processing
- [ ] Null checks on required fields: `SELECT COUNT(*) FROM stg WHERE RequiredField IS NULL`
- [ ] Duplicate detection on business keys: `SELECT BizKey, COUNT(*) ... HAVING COUNT(*) > 1`
- [ ] Data type range validation (dates in valid range, numbers within bounds)
- [ ] Referential integrity pre-check (FK values exist in parent table)
- [ ] Threshold check: if source row count deviates > X% from expected, raise alert

### Post-Load Validation

- [ ] Target row count matches expected (source rows +/- known exclusions)
- [ ] Spot-check aggregates match between source and target (SUM, COUNT DISTINCT)
- [ ] No orphan records created (FK integrity)
- [ ] Audit columns populated (CreatedDate, ModifiedDate, ETL_BatchID)
- [ ] Row count delta logged and compared to historical baseline

## Idempotency Patterns

### Full Reload (Truncate + Load)

```sql
-- Safe for dimension tables with full source snapshot
TRUNCATE TABLE dbo.DimProduct;
INSERT INTO dbo.DimProduct (...) SELECT ... FROM stg_Product;
```

- Use when: full source snapshot available, table small enough, no FK constraints

### Incremental with Watermark

```sql
-- Load only rows newer than last successful run
DECLARE @LastWatermark DATETIME2;
SELECT @LastWatermark = LastSuccessfulLoad FROM dbo.ETL_Control WHERE TableName = 'FactSales';

INSERT INTO dbo.FactSales (...)
SELECT ... FROM stg_Sales WHERE ModifiedDate > @LastWatermark;

-- Update watermark only after successful load
UPDATE dbo.ETL_Control SET LastSuccessfulLoad = SYSDATETIME() WHERE TableName = 'FactSales';
```

- Use when: source has reliable modified date, large tables, incremental updates

### Delete + Insert (Partition Swap Pattern)

```sql
-- Replace a specific date partition
DELETE FROM dbo.FactSales WHERE SaleDate = @ProcessDate;
INSERT INTO dbo.FactSales (...) SELECT ... FROM stg_Sales WHERE SaleDate = @ProcessDate;
```

- Use when: reprocessing specific partitions, MERGE not appropriate

### Checklist

- [ ] Re-running the SP with same input produces same result (idempotent)
- [ ] Watermark/checkpoint updated only AFTER successful commit
- [ ] Failed partial runs don't leave inconsistent state
- [ ] Control table tracks last successful execution per process

## Anti-Patterns

| Anti-Pattern | Problem | Fix |
|---|---|---|
| Cursor row-by-row processing | O(n) performance, lock escalation | Set-based INSERT...SELECT or MERGE |
| `SELECT INTO` without indexes | Full table scan on subsequent joins | Explicit CREATE TABLE + indexes + INSERT |
| `NOLOCK` applied everywhere | Dirty reads, phantom rows, data corruption | Use appropriate isolation level (READ COMMITTED SNAPSHOT) |
| Dynamic SQL via string concatenation | SQL injection, plan cache pollution | `sp_executesql` with typed parameters |
| No TRY...CATCH | Silent failures, partial data loads | Always wrap in TRY...CATCH with logging |
| Hardcoded dates/server names | Breaks across environments, fragile | Parameters, config tables, or synonyms |
| Implicit type conversion in JOINs | Index bypass, full table scan | Explicit CAST/CONVERT to matching types |
| No @@ROWCOUNT validation | Silent data loss or unexpected empty loads | Capture and validate after every DML step |
| Single massive transaction | Lock escalation, blocking, long recovery | Batch processing with per-batch commits |
| `EXEC('SELECT ...' + @input)` | SQL injection, no parameterization | `EXEC sp_executesql @sql, @params, @input` |
