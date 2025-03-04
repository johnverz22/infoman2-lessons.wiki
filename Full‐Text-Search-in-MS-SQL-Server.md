## What is Full-Text Search?
Full-Text Search (FTS) in SQL Server is a powerful feature that allows searching text-based data efficiently. Unlike basic SQL `LIKE` queries, full-text search provides advanced capabilities such as ranking, stemming, and phrase searching.

## Why Use Full-Text Search?
- **Improved Performance**: Faster searches on large text data.
- **Advanced Querying**: Supports searching for phrases, words in different forms, and ranking results.
- **Relevance Ranking**: Orders results based on keyword proximity and frequency.
- **Wildcard and Thesaurus Support**: Expands searches beyond exact word matches.

---

## Setting Up Full-Text Search

### Step 1: Enable Full-Text Search
Ensure that Full-Text Search is installed in your SQL Server instance. You can check using:

```sql
SELECT FULLTEXTSERVICEPROPERTY('IsFullTextInstalled');
```

A return value of `1` means it's installed.

---

## Creating a Sample Database and Table

```sql
CREATE DATABASE ForumDB;
USE ForumDB;

CREATE TABLE Posts (
    PostID INT PRIMARY KEY IDENTITY,
    Title NVARCHAR(200) NOT NULL,
    Content NVARCHAR(MAX) NOT NULL,
    CreatedAt DATETIME DEFAULT GETDATE()
);
```

---

## Step 2: Create a Full-Text Catalog

```sql
CREATE FULLTEXT CATALOG ForumCatalog;
```

A full-text catalog stores full-text indexes for one or more tables.

---

## Step 3: Create a Full-Text Index

```sql
CREATE FULLTEXT INDEX ON Posts(Title, Content)
KEY INDEX PK__Posts__ID ON ForumCatalog;
```

This creates a full-text index on the `Title` and `Content` columns.

---

## Performing Full-Text Searches

### 1. Basic Full-Text Search with `CONTAINS`
Find posts that contain the word "database":

```sql
SELECT * FROM Posts WHERE CONTAINS(Content, 'database');
```

### 2. Phrase Search
Find posts containing the exact phrase "SQL Server":

```sql
SELECT * FROM Posts WHERE CONTAINS(Content, '"SQL Server"');
```

### 3. Search for Multiple Words (OR Condition)
Find posts containing either "database" or "performance":

```sql
SELECT * FROM Posts WHERE CONTAINS(Content, 'database OR performance');
```

### 4. Using `FREETEXT` for Natural Language Search
Find posts that contain words similar to "optimization":

```sql
SELECT * FROM Posts WHERE FREETEXT(Content, 'optimization');
```

### 5. Ranking Search Results with `CONTAINSTABLE`
Retrieve results with ranking based on relevance:

```sql
SELECT p.PostID, p.Title, KEY_TBL.RANK
FROM Posts p
INNER JOIN CONTAINSTABLE(Posts, Content, 'performance') AS KEY_TBL
ON p.PostID = KEY_TBL.[KEY]
ORDER BY KEY_TBL.RANK DESC;
```

---

## Managing Full-Text Indexes

### Rebuilding the Full-Text Index
If data changes frequently, update the index:

```sql
ALTER FULLTEXT INDEX ON Posts START FULL POPULATION;
```

### Removing a Full-Text Index
To delete an index:

```sql
DROP FULLTEXT INDEX ON Posts;
```

To remove the catalog:

```sql
DROP FULLTEXT CATALOG ForumCatalog;
```

---

## Best Practices for Full-Text Search
- Use full-text search for large text-based datasets instead of `LIKE` queries.
- Regularly update full-text indexes for accurate search results.
- Optimize queries by limiting results with `TOP` or `OFFSET`.
- Use `CONTAINSTABLE` for ranked search results.
- Avoid using full-text search for small, structured data—indexes work better.