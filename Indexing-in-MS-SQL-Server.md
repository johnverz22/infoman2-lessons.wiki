## What is an Index?
An index in MS SQL Server is a database object that improves the speed of data retrieval. It functions like an index in a book, helping the database find data faster.

## Types of Indexes in MS SQL Server

1. **Clustered Index** - Sorts and stores data rows in order based on the indexed column.
2. **Non-Clustered Index** - Creates a separate structure for index data and includes a pointer to the actual data.
3. **Unique Index** - Ensures that values in a column are unique.
4. **Filtered Index** - Optimizes queries by indexing only a subset of rows.
5. **Full-Text Index** - Used for searching large text fields.
6. **XML Index** - Used to index XML data.
7. **Spatial Index** - Used for spatial data types.

---

## Creating a Sample Database and Table
```sql
CREATE DATABASE ForumDB;
USE ForumDB;

CREATE TABLE Posts (
    PostID INT PRIMARY KEY IDENTITY,
    Title NVARCHAR(255) NOT NULL,
    Content NVARCHAR(MAX) NOT NULL,
    Author NVARCHAR(100) NOT NULL,
    CreatedAt DATETIME DEFAULT GETDATE()
);
```

---

## 1. Clustered Index
Each table can have only one clustered index because it determines the physical order of data.

### Use Case:
- Improves performance when retrieving sorted data or range-based queries.

```sql
CREATE CLUSTERED INDEX IX_Posts_CreatedAt
ON Posts (CreatedAt);
```

### Query Performance Improvement:
```sql
SELECT * FROM Posts ORDER BY CreatedAt;
```

---

## 2. Non-Clustered Index
A non-clustered index does not affect the physical order of data but speeds up lookups.

### Use Case:
- Optimizes queries that search for specific values.

```sql
CREATE NONCLUSTERED INDEX IX_Posts_Title
ON Posts (Title);
```

### Query Performance Improvement:
```sql
SELECT * FROM Posts WHERE Title = 'SQL Indexing';
```

---

## 3. Unique Index
A unique index ensures that a column contains only distinct values.

### Use Case:
- Enforces uniqueness in fields like email addresses or usernames.

```sql
CREATE UNIQUE INDEX IX_Posts_Title_Unique
ON Posts (Title);
```

---

## 4. Filtered Index
A filtered index improves performance by indexing only a subset of data.

### Use Case:
- Optimizes queries filtering specific values.

```sql
CREATE NONCLUSTERED INDEX IX_Posts_Recent
ON Posts (CreatedAt)
WHERE CreatedAt >= DATEADD(YEAR, -1, GETDATE());
```

### Query Performance Improvement:
```sql
SELECT * FROM Posts WHERE CreatedAt >= DATEADD(YEAR, -1, GETDATE());
```

---

## 5. Full-Text Index
A full-text index improves search performance for large text fields.

### Use Case:
- Enables fast searches for keywords in large text columns.

```sql
CREATE FULLTEXT CATALOG ftCatalog;
CREATE FULLTEXT INDEX ON Posts(Content)
KEY INDEX PK__Posts__ID;
```

### Query Performance Improvement:
```sql
SELECT * FROM Posts WHERE CONTAINS(Content, 'SQL');
```

---

## Best Practices for Indexing
- **Use indexes wisely** – Too many indexes can slow down write operations.
- **Index frequently searched columns** – Focus on columns used in `WHERE`, `JOIN`, and `ORDER BY` clauses.
- **Monitor index usage** – Use `sys.dm_db_index_usage_stats` to check index performance.
- **Rebuild or reorganize indexes** – Over time, indexes become fragmented and should be maintained.
- **Avoid over-indexing** – Adding too many indexes can slow down `INSERT`, `UPDATE`, and `DELETE` operations.
