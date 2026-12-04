# SQL Server – MERGE Statement

## 1. Overview

The `MERGE` statement combines `INSERT`, `UPDATE`, and `DELETE` operations into a single statement by comparing a **Source** table with a **Target** table.

**Common Use Cases:**
- Data Synchronization
- ETL Processes
- Incremental Data Loading
- Data Maintenance

## 2. Syntax

```sql
MERGE TargetTable AS T
USING SourceTable AS S
    ON T.ID = S.ID

WHEN MATCHED THEN
    UPDATE SET
        T.Name = S.Name

WHEN NOT MATCHED BY TARGET THEN
    INSERT (ID, Name)
    VALUES (S.ID, S.Name)

WHEN NOT MATCHED BY SOURCE THEN
    DELETE;
```

## 3. Matching Conditions

| Condition | Description | Action |
|---|---|---|
| `WHEN MATCHED` | Record exists in both tables | UPDATE |
| `WHEN NOT MATCHED BY TARGET` | Record exists only in Source | INSERT |
| `WHEN NOT MATCHED BY SOURCE` | Record exists only in Target | DELETE |

## 4. Key Features

- Combines multiple data modification operations.
- Supports conditional updates using `AND`.
- Tracks affected rows using the `OUTPUT` clause.
- Useful for synchronizing source and target datasets.
- Supports ETL and incremental loading workflows.

## 5. Additional Concepts

- **Source & Target:** Source contains incoming data; Target is the destination table.
- **ON Clause:** Defines the matching condition between tables.
- **OUTPUT Clause:** Tracks changes using `$action`, `inserted`, and `deleted`.
