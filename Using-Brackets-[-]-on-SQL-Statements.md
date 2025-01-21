In Microsoft SQL Server, square brackets (`[]`) are used to delimit identifiers like table names, column names, or database objects to handle specific cases such as:

### 1. **Reserved Keywords**
   - If your table or column name matches a reserved SQL keyword (e.g., `User`, `Order`, `Select`), the square brackets tell SQL Server that the name refers to an object and not a command or function.
   - Example:
     ```sql
     SELECT * FROM [User];
     ```

### 2. **Spaces or Special Characters**
   - If your table or column names contain spaces, special characters, or start with a number, they must be enclosed in square brackets.
   - Example:
     ```sql
     SELECT [First Name], [Last Name] FROM [Employee Details];
     ```

### 3. **Case Sensitivity**
   - In case-sensitive collations, brackets ensure the correct case of identifiers is preserved.
   - Example:
     ```sql
     SELECT * FROM [CaseSensitiveTable];
     ```

### 4. **Avoiding Ambiguity**
   - Brackets help avoid confusion when a name could be interpreted in multiple ways.
   - Example:
     ```sql
     SELECT [Column] FROM [Table];
     ```

### When Brackets Are Optional
   - If your identifiers follow the standard naming rules (e.g., no spaces, special characters, or reserved words), brackets are not required.
   - Example:
     ```sql
     SELECT id, name FROM customers;
     ```

### Best Practices
   - Avoid using reserved keywords or spaces in identifiers to reduce dependency on brackets.
   - Use a consistent naming convention (e.g., snake_case or camelCase) to make object names easier to read and maintain.