## What is a Trigger?
A trigger is a special type of stored procedure in SQL Server that automatically executes in response to certain events on a specified table or view.

### Types of Triggers:
1. **AFTER (FOR) Triggers** - Executes after an `INSERT`, `UPDATE`, or `DELETE` operation.
2. **INSTEAD OF Triggers** - Executes instead of the `INSERT`, `UPDATE`, or `DELETE` operation.
3. **DDL Triggers** - Executes when Data Definition Language (DDL) events occur (e.g., `CREATE`, `ALTER`, `DROP`).
4. **Logon Triggers** - Executes when a user session is established.

---

## Creating a Sample Database and Table
```sql
CREATE DATABASE ForumDB;
USE ForumDB;

CREATE TABLE Users (
    UserID INT PRIMARY KEY IDENTITY,
    Username NVARCHAR(50) UNIQUE NOT NULL,
    Email NVARCHAR(100) UNIQUE NOT NULL,
    CreatedAt DATETIME DEFAULT GETDATE()
);

CREATE TABLE AuditLog (
    LogID INT PRIMARY KEY IDENTITY,
    Action NVARCHAR(50),
    PerformedBy NVARCHAR(50),
    PerformedOn DATETIME DEFAULT GETDATE()
);
```

---

## 1. AFTER INSERT Trigger
This trigger logs user insertions into an audit table.

### Use Case:
- Automatically track user registrations for audit purposes.

```sql
CREATE TRIGGER trg_AfterInsertUser
ON Users
AFTER INSERT
AS
BEGIN
    INSERT INTO AuditLog (Action, PerformedBy, PerformedOn)
    SELECT 'INSERT', Username, GETDATE() FROM inserted;
END;
```

### Test the Trigger
```sql
INSERT INTO Users (Username, Email) VALUES ('JohnDoe', 'john@example.com');
SELECT * FROM AuditLog;
```

---

## 2. AFTER UPDATE Trigger
This trigger tracks email changes for users.

### Use Case:
- Maintain a history of email modifications for security purposes.

```sql
CREATE TRIGGER trg_AfterUpdateUser
ON Users
AFTER UPDATE
AS
BEGIN
    IF UPDATE(Email)
    BEGIN
        INSERT INTO AuditLog (Action, PerformedBy, PerformedOn)
        SELECT 'UPDATE', Username, GETDATE() FROM inserted;
    END;
END;
```

### Test the Trigger
```sql
UPDATE Users SET Email = 'newemail@example.com' WHERE Username = 'JohnDoe';
SELECT * FROM AuditLog;
```

---

## 3. AFTER DELETE Trigger
This trigger records deleted users.

### Use Case:
- Log user deletions for security and compliance.

```sql
CREATE TRIGGER trg_AfterDeleteUser
ON Users
AFTER DELETE
AS
BEGIN
    INSERT INTO AuditLog (Action, PerformedBy, PerformedOn)
    SELECT 'DELETE', Username, GETDATE() FROM deleted;
END;
```

### Test the Trigger
```sql
DELETE FROM Users WHERE Username = 'JohnDoe';
SELECT * FROM AuditLog;
```

---

## 4. INSTEAD OF DELETE Trigger
This prevents users from being deleted and marks them as inactive instead.

### Use Case:
- Prevent accidental deletions and retain user data for future reactivation.

```sql
ALTER TABLE Users ADD IsActive BIT DEFAULT 1;

CREATE TRIGGER trg_InsteadOfDeleteUser
ON Users
INSTEAD OF DELETE
AS
BEGIN
    UPDATE Users
    SET IsActive = 0
    WHERE UserID IN (SELECT UserID FROM deleted);
END;
```

### Test the Trigger
```sql
DELETE FROM Users WHERE Username = 'JohnDoe';
SELECT * FROM Users WHERE Username = 'JohnDoe';
```

---

## 5. DDL Trigger Example
This prevents dropping tables in the database.

### Use Case:
- Prevent unauthorized or accidental schema modifications.

```sql
CREATE TRIGGER trg_PreventDropTable
ON DATABASE
FOR DROP_TABLE
AS
BEGIN
    PRINT 'Dropping tables is not allowed!';
    ROLLBACK;
END;
```

### Test the Trigger
```sql
DROP TABLE Users; -- This will fail
```

---

## Best Practices for Using Triggers
- **Use triggers only when necessary** - Overuse can lead to performance issues.
- **Keep triggers simple** - Complex logic can slow down operations.
- **Test thoroughly** - Ensure triggers work as expected in different scenarios.
- **Use triggers for auditing and enforcing rules** - Avoid using them for business logic.
- **Monitor performance** - Regularly check execution times to avoid slow queries.
