## What is a View?

A **view** is a virtual table in SQL Server that is based on the result of a SQL query. It does not store data physically but provides a way to simplify complex queries and enhance security by restricting direct access to tables.

## Why Use Views?

- **Simplify Queries**: Predefine complex queries for easier access.
- **Security**: Restrict access to specific columns or rows.
- **Data Abstraction**: Hide complex joins and calculations.
- **Consistency**: Provide a stable interface for accessing data.

---

## Creating a Sample Database and Tables

```sql
CREATE DATABASE ForumDB;
USE ForumDB;

CREATE TABLE Users (
    UserID INT PRIMARY KEY IDENTITY,
    Username NVARCHAR(50) UNIQUE NOT NULL,
    Email NVARCHAR(100) UNIQUE NOT NULL,
    CreatedAt DATETIME DEFAULT GETDATE()
);

CREATE TABLE Posts (
    PostID INT PRIMARY KEY IDENTITY,
    UserID INT FOREIGN KEY REFERENCES Users(UserID),
    Title NVARCHAR(100) NOT NULL,
    Content TEXT NOT NULL,
    CreatedAt DATETIME DEFAULT GETDATE()
);
```

---

## 1. Creating a Basic View

This view displays all user details except their email for privacy reasons.

```sql
CREATE VIEW vw_Users AS
SELECT UserID, Username, CreatedAt FROM Users;
```

### Using the View

```sql
SELECT * FROM vw_Users;
```

---

## 2. Creating a View with Joins

This view combines user and post details.

```sql
CREATE VIEW vw_UserPosts AS
SELECT U.UserID, U.Username, P.PostID, P.Title, P.CreatedAt
FROM Users U
JOIN Posts P ON U.UserID = P.UserID;
```

### Using the View

```sql
SELECT * FROM vw_UserPosts;
```

---

## 3. Creating a View with Filtering

This view shows only recent posts from the last 30 days.

```sql
CREATE VIEW vw_RecentPosts AS
SELECT * FROM Posts WHERE CreatedAt >= DATEADD(DAY, -30, GETDATE());
```

### Using the View

```sql
SELECT * FROM vw_RecentPosts;
```

---

## 4. Updating Data Through a View

If a view includes all necessary columns from a single table, updates are possible.

```sql
UPDATE vw_Users SET Username = 'NewName' WHERE UserID = 1;
```

However, updates may not work on views with joins, computed columns, or aggregated data.

---

## 5. Indexed Views (Materialized Views)

An **indexed view** stores results physically, improving performance for complex queries.

```sql
CREATE VIEW vw_PostCounts
WITH SCHEMABINDING AS
SELECT UserID, COUNT(PostID) AS PostCount
FROM dbo.Posts
GROUP BY UserID;

CREATE UNIQUE CLUSTERED INDEX IX_PostCounts ON vw_PostCounts(UserID);
```

### Using the View

```sql
SELECT * FROM vw_PostCounts;
```

---

## 6. Dropping a View

To remove a view, use:

```sql
DROP VIEW vw_Users;
```

---

## Best Practices for Using Views

- Use views to simplify access to frequently used queries.
- Avoid nesting views inside other views for better performance.
- Create indexed views only when necessary, as they consume storage.
- Use `WITH SCHEMABINDING` to prevent table modifications that break the view.
- Restrict direct table access using views for security.