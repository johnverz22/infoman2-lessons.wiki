## Overview
A stored procedure in MS SQL Server is a precompiled collection of SQL statements that are stored in the database and can be executed as a single unit. Stored procedures enhance the performance, security, and modularity of database applications.

---

## Syntax

### Basic Syntax
```sql
CREATE PROCEDURE procedure_name
    @parameter_name datatype [ = default_value ] [OUTPUT],
    ...
AS
BEGIN
    -- SQL statements
END;
```

### Example
```sql
CREATE PROCEDURE GetEmployeeDetails
    @EmployeeID INT
AS
BEGIN
    SELECT *
    FROM Employees
    WHERE EmployeeID = @EmployeeID;
END;
```

### Executing a Stored Procedure
```sql
EXEC procedure_name @parameter_name = value;
```
Example:
```sql
EXEC GetEmployeeDetails @EmployeeID = 101;
```

---

## Features of Stored Procedures
1. **Parameters**
   - **Input Parameters**: Pass values into the procedure.
   - **Output Parameters**: Return values from the procedure.
   - **Default Values**: Specify default values for parameters.

   Example with output parameters:
   ```sql
   CREATE PROCEDURE GetEmployeeName
       @EmployeeID INT,
       @EmployeeName NVARCHAR(100) OUTPUT
   AS
   BEGIN
       SELECT @EmployeeName = Name
       FROM Employees
       WHERE EmployeeID = @EmployeeID;
   END;
   
   DECLARE @Name NVARCHAR(100);
   EXEC GetEmployeeName @EmployeeID = 101, @EmployeeName = @Name OUTPUT;
   PRINT @Name;
   ```

2. **Control Flow**
   - Use `IF`, `WHILE`, `CASE`, and `TRY...CATCH` to add logic.

   Example with error handling:
   ```sql
   CREATE PROCEDURE InsertEmployee
       @Name NVARCHAR(100),
       @Age INT
   AS
   BEGIN
       BEGIN TRY
           INSERT INTO Employees (Name, Age)
           VALUES (@Name, @Age);
       END TRY
       BEGIN CATCH
           SELECT ERROR_MESSAGE() AS ErrorMessage;
       END CATCH
   END;
   ```

3. **Temporary Stored Procedures**
   - Created temporarily for session-specific use with a `#` prefix.
   - Example:
     ```sql
     CREATE PROCEDURE #TempProcedure
     AS
     BEGIN
         SELECT 'Temporary Stored Procedure';
     END;
     ```

---

## Use Cases

1. **Encapsulation of Business Logic**
   - Store complex SQL logic in procedures for reuse.
   
2. **Performance Optimization**
   - Execution plans are cached for faster execution.

3. **Security**
   - Restrict direct access to tables and enforce access control via permissions.

4. **Transaction Management**
   - Ensure atomic operations by wrapping SQL statements in transactions.

   Example:
   ```sql
   CREATE PROCEDURE TransferFunds
       @SourceAccount INT,
       @TargetAccount INT,
       @Amount DECIMAL(10,2)
   AS
   BEGIN
       BEGIN TRANSACTION;
       BEGIN TRY
           UPDATE Accounts
           SET Balance = Balance - @Amount
           WHERE AccountID = @SourceAccount;
           
           UPDATE Accounts
           SET Balance = Balance + @Amount
           WHERE AccountID = @TargetAccount;

           COMMIT TRANSACTION;
       END TRY
       BEGIN CATCH
           ROLLBACK TRANSACTION;
           THROW;
       END CATCH;
   END;
   ```

5. **Auditing and Logging**
   - Use stored procedures to log user activities or errors.

---

## Best Practices

1. **Naming Conventions**
   - Use descriptive names with prefixes like `usp_` for user-defined stored procedures.
   - Example: `usp_GetOrderDetails`.

2. **Avoid Dynamic SQL**
   - Minimize the use of dynamic SQL to reduce SQL injection risks.
   - If needed, use parameterized queries.

   Example of dynamic SQL:
   ```sql
   EXEC sp_executesql N'SELECT * FROM Employees WHERE Name = @Name',
       N'@Name NVARCHAR(100)',
       @Name = 'John';
   ```

3. **Use Transactions Appropriately**
   - Wrap statements in `BEGIN TRANSACTION` and `COMMIT TRANSACTION` for atomicity.

4. **Error Handling**
   - Always include `TRY...CATCH` blocks to handle errors gracefully.

5. **Avoid SELECT ***
   - Specify column names to reduce overhead and improve readability.

   Example:
   ```sql
   SELECT EmployeeID, Name
   FROM Employees;
   ```

6. **Document Stored Procedures**
   - Add comments to explain the purpose and logic.

7. **Test Thoroughly**
   - Test with various input scenarios to ensure reliability.

---

## Advanced Topics

1. **Nested Procedures**
   - A procedure can call another procedure.
   - Example:
     ```sql
     CREATE PROCEDURE ParentProcedure
     AS
     BEGIN
         EXEC ChildProcedure;
     END;
     ```

2. **Recompilation**
   - Force recompilation using `WITH RECOMPILE` to ensure up-to-date execution plans.
   - Example:
     ```sql
     EXEC procedure_name WITH RECOMPILE;
     ```

3. **Schema Binding**
   - Bind the procedure to the schema to prevent changes to underlying objects.
   - Example:
     ```sql
     CREATE PROCEDURE dbo.GetEmployeeDetails
     WITH SCHEMABINDING
     AS
     BEGIN
         SELECT * FROM dbo.Employees;
     END;
     ```

---

## Common Issues and Troubleshooting

1. **Permission Denied**
   - Grant execution permission:
     ```sql
     GRANT EXECUTE ON procedure_name TO username;
     ```

2. **Incorrect Parameter Count**
   - Ensure all required parameters are provided during execution.

3. **Deadlocks**
   - Analyze and resolve potential deadlocks in complex transactions.
