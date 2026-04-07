# ETL SQL Server Checklist

Quick reference for SQL Server ETL stored procedures. Use alongside the `etl-code-review` skill.

## Table of Contents

- [Naming Conventions](#naming-conventions)
- [Security](#security)
- [Logging Standards](#logging-standards)
- [Documentation](#documentation)
- [Source Control](#source-control)
- [Environment Management](#environment-management)

## Naming Conventions

- [ ] Stored procedures use `usp_ETL_` prefix (e.g., `usp_ETL_Load_DimCustomer`)
- [ ] Procedure names follow `usp_ETL_{Action}_{Target}` pattern (Load, Transform, Extract, Merge)
- [ ] Staging tables use `stg_` prefix (e.g., `stg_Customer_Raw`)
- [ ] Temp tables use descriptive names: `#tmp_CustomerDedup` not `#temp1`
- [ ] Variables use `@camelCase` with clear intent: `@rowsInserted` not `@r`
- [ ] Error log tables use `ETL_Log` or `ETL_ErrorLog` prefix
- [ ] Control/config tables use `ETL_Config_` or `ETL_Control_` prefix

## Security

- [ ] Dynamic SQL uses `sp_executesql` with parameters — never string concatenation
- [ ] Stored procedures execute with minimum required permissions
- [ ] No passwords, connection strings, or secrets hardcoded in T-SQL
- [ ] Linked server credentials stored in SQL Server credential store, not in code
- [ ] `EXECUTE AS` clause uses least-privilege principal when needed
- [ ] Cross-database references use explicit schema qualification
- [ ] Sensitive columns (SSN, credit card) masked or encrypted at ETL boundary

## Logging Standards

Every ETL stored procedure must log execution metadata. Required fields:

```sql
CREATE TABLE dbo.ETL_ExecutionLog (
    LogID           INT IDENTITY(1,1) PRIMARY KEY,
    ProcName        NVARCHAR(256)   NOT NULL,
    StepName        NVARCHAR(256)   NOT NULL,
    RowsAffected    INT             NULL,
    Status          NVARCHAR(20)    NOT NULL,  -- 'Started','Success','Error'
    ErrorMessage    NVARCHAR(4000)  NULL,
    StartTime       DATETIME2       NOT NULL DEFAULT SYSDATETIME(),
    EndTime         DATETIME2       NULL,
    ExecutedBy      NVARCHAR(128)   NOT NULL DEFAULT SYSTEM_USER
);
```

- [ ] Every SP logs start and end with row counts
- [ ] Every step within a multi-step SP logs individually
- [ ] Error handler logs full error details (ERROR_MESSAGE, ERROR_LINE, ERROR_PROCEDURE)
- [ ] Log entries include enough context to reconstruct the data flow
- [ ] Logging does NOT include sample data rows (PII risk)

## Documentation

Every ETL stored procedure must include a header comment block:

```sql
/*
============================================================
 Procedure:   usp_ETL_Load_DimCustomer
 Description: Loads customer dimension from staging to DW.
              Handles SCD Type 2 for address changes.
 Source:      stg_Customer_Raw (from CRM extract)
 Target:      dbo.DimCustomer
 Frequency:   Daily, 02:00 AM via SQL Agent Job
 Author:      [Name]
 Created:     [Date]
 Modified:    [Date] - [Name] - [Change description]
============================================================
*/
```

- [ ] Header includes source and target tables
- [ ] Header includes execution frequency and trigger mechanism
- [ ] Transformation logic documented inline where non-obvious
- [ ] Data lineage traceable from header (source → target)
- [ ] Change history maintained in header comments

## Source Control

- [ ] All ETL stored procedures stored in version control
- [ ] DDL scripts for staging and target tables included
- [ ] Deploy scripts are idempotent (`CREATE OR ALTER` or `IF EXISTS DROP`)
- [ ] No environment-specific values in committed scripts
- [ ] SQL Agent job definitions exported and versioned
- [ ] Rollback scripts provided for schema changes

## Environment Management

- [ ] Connection strings and server names resolved via synonyms or config tables — not hardcoded
- [ ] Environment-specific values (server names, database names) in `ETL_Config` table or SQLCMD variables
- [ ] Linked server references abstracted behind synonyms or views
- [ ] Dev/staging/prod parity verified — same schema, same SP signatures
- [ ] Deploy process applies same scripts to all environments (no manual edits per environment)
