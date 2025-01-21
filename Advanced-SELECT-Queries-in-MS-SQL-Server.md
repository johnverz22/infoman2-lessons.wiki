Advanced SELECT Queries in MS SQL Server

## Overview
Advanced SELECT queries in MS SQL Server enable you to retrieve data more efficiently and flexibly by leveraging advanced features like joins, grouping, filtering, and sorting. These techniques are essential for analyzing and extracting meaningful insights from relational data.

---

## Using Joins
Joins are used to combine data from two or more tables based on related columns.

### 1. **INNER JOIN**
Retrieves records that have matching values in both tables.
- **Syntax**:
  ```sql
  SELECT columns
  FROM Table1
  INNER JOIN Table2
  ON Table1.ColumnName = Table2.ColumnName;
  ```
- **Example**:
  ```sql
  SELECT Orders.OrderID, Customers.CustomerName
  FROM Orders
  INNER JOIN Customers
  ON Orders.CustomerID = Customers.CustomerID;
  ```

### 2. **LEFT JOIN**
Retrieves all records from the left table and the matching records from the right table. Non-matching rows will have `NULL` for columns from the right table.
- **Example**:
  ```sql
  SELECT Employees.EmployeeName, Orders.OrderID
  FROM Employees
  LEFT JOIN Orders
  ON Employees.EmployeeID = Orders.EmployeeID;
  ```

### 3. **RIGHT JOIN**
Retrieves all records from the right table and the matching records from the left table.
- **Example**:
  ```sql
  SELECT Orders.OrderID, Employees.EmployeeName
  FROM Orders
  RIGHT JOIN Employees
  ON Orders.EmployeeID = Employees.EmployeeID;
  ```

### 4. **FULL OUTER JOIN**
Retrieves all records from both tables, with `NULL` in columns where there is no match.
- **Example**:
  ```sql
  SELECT A.Column1, B.Column2
  FROM TableA A
  FULL OUTER JOIN TableB B
  ON A.KeyColumn = B.KeyColumn;
  ```

### 5. **CROSS JOIN**
Produces a Cartesian product of the two tables (every row of Table1 combined with every row of Table2).
- **Example**:
  ```sql
  SELECT A.Column1, B.Column2
  FROM TableA A
  CROSS JOIN TableB B;
  ```

---

## GROUP BY and HAVING
The `GROUP BY` clause is used to group rows sharing a property, while `HAVING` is used to filter grouped data.

### 1. **GROUP BY**
- **Example**:
  ```sql
  SELECT DepartmentID, COUNT(EmployeeID) AS EmployeeCount
  FROM Employees
  GROUP BY DepartmentID;
  ```

### 2. **GROUP BY with Aggregates**
- **Example**:
  ```sql
  SELECT DepartmentID, AVG(Salary) AS AverageSalary
  FROM Employees
  GROUP BY DepartmentID;
  ```

### 3. **HAVING**
Filters groups based on aggregate calculations.
- **Example**:
  ```sql
  SELECT DepartmentID, SUM(Salary) AS TotalSalary
  FROM Employees
  GROUP BY DepartmentID
  HAVING SUM(Salary) > 100000;
  ```

---

## LIMIT and ORDER BY
These clauses control the number of rows returned and their order.

### 1. **ORDER BY**
Sorts the result set by one or more columns.
- **Syntax**:
  ```sql
  SELECT columns
  FROM table
  ORDER BY column [ASC|DESC];
  ```
- **Example**:
  ```sql
  SELECT EmployeeName, Salary
  FROM Employees
  ORDER BY Salary DESC;
  ```

### 2. **LIMIT**
Limits the number of rows returned by a query. Note that in MS SQL Server, `TOP` or `FETCH` is used instead of `LIMIT`.

#### Using `TOP`:
- **Example**:
  ```sql
  SELECT TOP 5 EmployeeName, Salary
  FROM Employees
  ORDER BY Salary DESC;
  ```

#### Using `FETCH`:
- **Example**:
  ```sql
  SELECT EmployeeName, Salary
  FROM Employees
  ORDER BY Salary DESC
  OFFSET 0 ROWS FETCH NEXT 5 ROWS ONLY;
  ```

---

## Combining Clauses in Advanced Queries
By combining these features, you can write powerful queries to analyze complex data relationships.

### Example Query:
Retrieve the top 3 departments with the highest average salaries, including only departments with more than 10 employees.

```sql
SELECT TOP 3 DepartmentID, AVG(Salary) AS AverageSalary
FROM Employees
GROUP BY DepartmentID
HAVING COUNT(EmployeeID) > 10
ORDER BY AverageSalary DESC;
```

---

## Use Cases

1. **Sales Analysis**
   - Combine orders and customer data to analyze purchase trends.

2. **Employee Reporting**
   - Generate department-level summaries of salaries and headcount.

3. **Inventory Management**
   - Join inventory and supplier data to monitor stock levels and supplier performance.

4. **Performance Metrics**
   - Use grouping and filtering to identify high-performing teams or departments.

5. **Paginated Reports**
   - Use `FETCH` and `OFFSET` for pagination in applications.

---

## Best Practices

1. **Use Appropriate Joins**
   - Choose the correct join type to avoid unnecessary data and ensure accurate results.

2. **Index Key Columns**
   - Improve performance by indexing columns used in joins, filters, and sorting.

3. **Minimize Data**
   - Use `TOP`, `FETCH`, or conditions to reduce the volume of data retrieved.

4. **Filter Early**
   - Use `WHERE` to filter rows before grouping or joining.

5. **Test Complex Queries**
   - Break down complex queries into smaller parts for testing and debugging.