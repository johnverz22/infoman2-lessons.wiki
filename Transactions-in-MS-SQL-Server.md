## What is a Transaction?
A transaction in SQL Server is a sequence of operations performed as a single unit of work. It ensures data integrity by following the ACID properties:

- **Atomicity**: Either all operations complete successfully, or none do.
- **Consistency**: Data remains in a valid state before and after the transaction.
- **Isolation**: Transactions execute independently of each other.
- **Durability**: Once committed, changes persist even after system failures.

## Transaction Control Statements
- `BEGIN TRANSACTION`: Marks the start of a transaction.
- `COMMIT TRANSACTION`: Saves changes permanently.
- `ROLLBACK TRANSACTION`: Undoes changes if an error occurs.
- `SAVE TRANSACTION`: Creates a savepoint within a transaction.

## Setting Up a Forum App Schema

```sql
CREATE DATABASE ForumDB;
USE ForumDB;

CREATE TABLE Users (
    UserID INT PRIMARY KEY IDENTITY,
    Username NVARCHAR(50) UNIQUE NOT NULL,
    Email NVARCHAR(100) UNIQUE NOT NULL
);

CREATE TABLE Posts (
    PostID INT PRIMARY KEY IDENTITY,
    UserID INT FOREIGN KEY REFERENCES Users(UserID),
    Title NVARCHAR(255) NOT NULL,
    Content TEXT NOT NULL,
    CreatedAt DATETIME DEFAULT GETDATE()
);
```

## Example 1: Basic Transaction (Creating a New Post)
```sql
BEGIN TRANSACTION;

INSERT INTO Users (Username, Email) VALUES ('JohnDoe', 'john@example.com');
INSERT INTO Posts (UserID, Title, Content) VALUES (SCOPE_IDENTITY(), 'Hello World', 'This is my first post!');

COMMIT TRANSACTION;
```
If an error occurs, changes are committed only if all operations succeed.

## Example 2: Rolling Back a Transaction (Preventing Partial Data Entry)
```sql
BEGIN TRANSACTION;
BEGIN TRY
    INSERT INTO Users (Username, Email) VALUES ('JaneDoe', 'jane@example.com');
    -- Simulating an error (violating unique constraint)
    INSERT INTO Users (Username, Email) VALUES ('JaneDoe', 'jane@example.com');
    
    COMMIT TRANSACTION;
END TRY
BEGIN CATCH
    ROLLBACK TRANSACTION;
    PRINT 'Transaction rolled back due to an error';
END CATCH;
```
If an error occurs, the entire transaction is rolled back to prevent inconsistent data.

## Example 3: Using Savepoints
```sql
BEGIN TRANSACTION;

INSERT INTO Users (Username, Email) VALUES ('MikeSmith', 'mike@example.com');
SAVE TRANSACTION SavePoint1;

INSERT INTO Posts (UserID, Title, Content) VALUES (SCOPE_IDENTITY(), 'Another Post', 'Just testing transactions.');

-- Simulating an error
ROLLBACK TRANSACTION SavePoint1;
COMMIT TRANSACTION;
```
Only the user creation is rolled back, while other changes persist.

## Best Practices
- Always use transactions when performing multiple dependent operations.
- Handle errors using `TRY...CATCH` blocks.
- Use `SET XACT_ABORT ON;` to automatically rollback on failure.
- Minimize transaction duration to avoid locks.
