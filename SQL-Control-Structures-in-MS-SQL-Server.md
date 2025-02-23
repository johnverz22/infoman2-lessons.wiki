## 1. IF Statements
The `IF` statement allows conditional execution of SQL code.

### Syntax:
```sql
IF condition
    BEGIN
        -- SQL Statements
    END
ELSE
    BEGIN
        -- SQL Statements
    END
```

### Example Use Case: Checking User Existence Before Insert
```sql
IF NOT EXISTS (SELECT 1 FROM Users WHERE Username = 'JohnDoe')
    BEGIN
        INSERT INTO Users (Username, Email) VALUES ('JohnDoe', 'john@example.com');
    END
ELSE
    BEGIN
        PRINT 'User already exists';
    END
```

---

## 2. WHILE Loops
The `WHILE` loop executes code repeatedly as long as a condition is true.

### Syntax:
```sql
WHILE condition
    BEGIN
        -- SQL Statements
    END
```

### Example Use Case: Populating a Temporary Table
```sql
DECLARE @Counter INT = 1;

WHILE @Counter <= 5
    BEGIN
        INSERT INTO TempTable (Value) VALUES (@Counter);
        SET @Counter = @Counter + 1;
    END
```

---

## 3. TRY...CATCH Blocks
Use `TRY...CATCH` for handling errors in SQL Server.

### Syntax:
```sql
BEGIN TRY
    -- SQL Statements
END TRY
BEGIN CATCH
    -- Error Handling
END CATCH
```

### Example Use Case: Handling Division by Zero Error
```sql
BEGIN TRY
    SELECT 10 / 0 AS Result;
END TRY
BEGIN CATCH
    PRINT 'Error: Division by zero encountered';
END CATCH
```

---

## 4. CASE Statement
The `CASE` statement allows conditional expressions within queries.

### Syntax:
```sql
SELECT CASE
    WHEN condition1 THEN result1
    WHEN condition2 THEN result2
    ELSE result_default
END
```

### Example Use Case: Categorizing User Age Groups
```sql
SELECT Username, Age,
    CASE
        WHEN Age < 18 THEN 'Minor'
        WHEN Age BETWEEN 18 AND 65 THEN 'Adult'
        ELSE 'Senior'
    END AS AgeGroup
FROM Users;
```

---

## 5. Common Table Expressions (CTE)
CTEs simplify complex queries and improve readability.

### Syntax:
```sql
WITH CTE_Name AS (
    -- Query
)
SELECT * FROM CTE_Name;
```

### Example Use Case: Recursive Hierarchy Query
```sql
WITH EmployeeHierarchy AS (
    SELECT EmployeeID, ManagerID, EmployeeName
    FROM Employees
    WHERE ManagerID IS NULL
    UNION ALL
    SELECT e.EmployeeID, e.ManagerID, e.EmployeeName
    FROM Employees e
    INNER JOIN EmployeeHierarchy eh ON e.ManagerID = eh.EmployeeID
)
SELECT * FROM EmployeeHierarchy;
```

---

## 6. CURSOR Usage
Cursors allow row-by-row processing of query results.

### Syntax:
```sql
DECLARE cursor_name CURSOR FOR
    -- Query
OPEN cursor_name;
FETCH NEXT FROM cursor_name INTO variable;

WHILE @@FETCH_STATUS = 0
    BEGIN
        -- Process data
        FETCH NEXT FROM cursor_name INTO variable;
    END
CLOSE cursor_name;
DEALLOCATE cursor_name;
```

### Example Use Case: Iterating Over Users to Send Notifications
```sql
DECLARE @UserID INT, @Email NVARCHAR(100);
DECLARE UserCursor CURSOR FOR SELECT UserID, Email FROM Users;

OPEN UserCursor;
FETCH NEXT FROM UserCursor INTO @UserID, @Email;

WHILE @@FETCH_STATUS = 0
    BEGIN
        PRINT 'Sending email to: ' + @Email;
        FETCH NEXT FROM UserCursor INTO @UserID, @Email;
    END

CLOSE UserCursor;
DEALLOCATE UserCursor;
```

---

## Summary of Use Cases:
- **IF Statements**: Prevent duplicate entries, enforce conditions.
- **WHILE Loops**: Populate tables, run batch updates.
- **TRY...CATCH**: Handle errors like division by zero, constraint violations.
- **CASE Statements**: Categorize data, simplify conditional logic.
- **CTEs**: Organize recursive queries, improve readability.
- **Cursors**: Process query results row by row for complex operations.