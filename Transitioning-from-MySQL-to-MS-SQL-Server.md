### Transitioning from MySQL to MS SQL Server

This lesson is designed to help those with MySQL knowledge transition seamlessly to MS SQL Server by exploring syntax differences, supported data types, and advanced features. It includes a comprehensive data type comparison and practical examples.

---

### **1. Overview of MySQL and MS SQL Server**
| Feature                     | MySQL                                    | MS SQL Server                               |
|-----------------------------|------------------------------------------|---------------------------------------------|
| **Developer**               | Oracle (originally MySQL AB)            | Microsoft                                  |
| **Platform**                | Cross-platform                          | Windows, Linux                             |
| **Storage Engine**          | Pluggable engines (e.g., InnoDB, MyISAM) | Integrated, default engine                 |
| **Focus**                   | Open-source, web-based applications     | Enterprise, business intelligence, and integration with Microsoft products |

---

### **2. Data Type Comparison Between MySQL and MS SQL Server**

| **Category**    | **MySQL Data Types**                                  | **MS SQL Server Data Types**                              | **Notes**                                                                 |
|------------------|------------------------------------------------------|----------------------------------------------------------|---------------------------------------------------------------------------|
| **Numeric**      | `TINYINT`, `SMALLINT`, `MEDIUMINT`, `INT`, `BIGINT`  | `TINYINT`, `SMALLINT`, `INT`, `BIGINT`                   | Data type size is similar, but MS SQL Server lacks `MEDIUMINT`.          |
|                  | `DECIMAL`, `NUMERIC`, `FLOAT`, `DOUBLE`             | `DECIMAL`, `NUMERIC`, `FLOAT`, `REAL`                    | `DECIMAL` and `NUMERIC` are equivalent in both systems.                  |
| **String**       | `CHAR`, `VARCHAR`, `TEXT`, `TINYTEXT`, `MEDIUMTEXT` | `CHAR`, `VARCHAR`, `TEXT`, `NVARCHAR`, `NTEXT`           | Use `NVARCHAR` for Unicode support in MS SQL Server.                     |
|                  | `ENUM`, `SET`                                       | Not supported                                            | Use constraints or lookup tables instead in MS SQL Server.               |
| **Date/Time**    | `DATE`, `DATETIME`, `TIMESTAMP`, `TIME`, `YEAR`     | `DATE`, `DATETIME`, `DATETIME2`, `SMALLDATETIME`, `TIME` | MS SQL Server has more precise options like `DATETIME2`.                 |
| **Binary**       | `BLOB`, `TINYBLOB`, `MEDIUMBLOB`, `LONGBLOB`        | `BINARY`, `VARBINARY`, `IMAGE`                           | `IMAGE` is used for large binary objects in MS SQL Server.               |
| **UUID/Unique**  | Not natively supported                              | `UNIQUEIDENTIFIER`                                       | Use `UNIQUEIDENTIFIER` for GUIDs in MS SQL Server.                       |
| **Boolean**      | `BOOLEAN` (stored as `TINYINT(1)`)                  | `BIT`                                                    | MS SQL Server's `BIT` is a true boolean type.                            |

---

### **3. SQL Syntax Differences**

#### **3.1. SELECT Statements**
- **MySQL** and **MS SQL Server** SELECT statements are nearly identical. 

**Example:**
```sql
-- MySQL
SELECT name, email FROM users WHERE age > 30;

-- MS SQL Server
SELECT name, email FROM users WHERE age > 30;
```

---

#### **3.2. CREATE TABLE Syntax**
Key differences:
- MySQL uses `AUTO_INCREMENT` for primary key auto-generation.
- MS SQL Server uses `IDENTITY(seed, increment)`.

**Example:**
```sql
-- MySQL
CREATE TABLE employees (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255),
    hire_date DATE
);

-- MS SQL Server
CREATE TABLE employees (
    id INT IDENTITY(1,1) PRIMARY KEY,
    name NVARCHAR(255),
    hire_date DATE
);
```

---

#### **3.3. INSERT Statements**
Syntax is identical in most cases.

**Example:**
```sql
-- Insert a record
INSERT INTO employees (name, hire_date) VALUES ('Alice', '2025-01-14');
```

---

#### **3.4. UPDATE Statements**
Syntax is identical.

**Example:**
```sql
-- Update a record
UPDATE employees SET name = 'Alice Smith' WHERE id = 1;
```

---

#### **3.5. DELETE Statements**
Syntax is identical.

**Example:**
```sql
-- Delete a record
DELETE FROM employees WHERE id = 1;
```

---

#### **3.6. Pagination**
Key Difference:
- MySQL uses `LIMIT` and `OFFSET`.
- MS SQL Server uses `OFFSET...FETCH`.

**Example:**
```sql
-- MySQL
SELECT * FROM products LIMIT 10 OFFSET 20;

-- MS SQL Server
SELECT * FROM products
ORDER BY product_id
OFFSET 20 ROWS FETCH NEXT 10 ROWS ONLY;
```

---

### **4. Practical Activities**

#### **4.1. Create a Database**
```sql
-- MySQL
CREATE DATABASE company;

-- MS SQL Server
CREATE DATABASE company;
```

---

#### **4.2. Switch to a Database**
```sql
-- MySQL
USE company;

-- MS SQL Server
USE company;
```

---

#### **4.3. Create and Populate Tables**
**MySQL:**
```sql
CREATE TABLE customers (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255),
    email VARCHAR(255) UNIQUE
);

INSERT INTO customers (name, email) VALUES ('John Doe', 'john@example.com');
```

**MS SQL Server:**
```sql
CREATE TABLE customers (
    id INT IDENTITY(1,1) PRIMARY KEY,
    name NVARCHAR(255),
    email NVARCHAR(255) UNIQUE
);

INSERT INTO customers (name, email) VALUES ('John Doe', 'john@example.com');
```

---

#### **4.4. Query Data**
```sql
SELECT * FROM customers;
```

---

#### **4.5. Create a Complex Query**
Join two tables to extract related data.

**MySQL:**
```sql
SELECT e.name, d.department_name
FROM employees e
JOIN departments d ON e.department_id = d.id;
```

**MS SQL Server:**
```sql
SELECT e.name, d.department_name
FROM employees e
JOIN departments d ON e.department_id = d.id;
```