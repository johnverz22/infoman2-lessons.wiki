# Complete Guide to MS SQL Server for Beginners
## Using Azure Data Studio

### Table of Contents
1. SQL Server Data Types
2. Creating a Database
3. Understanding GO
4. Creating Schema
5. Creating Tables
6. Inserting Data
7. Basic Queries

## 1. SQL Server Data Types

### Numeric Data Types
- `int`: Whole numbers (-2,147,483,648 to 2,147,483,647)
- `bigint`: Large whole numbers (-9,223,372,036,854,775,808 to 9,223,372,036,854,775,807)
- `smallint`: Small whole numbers (-32,768 to 32,767)
- `tinyint`: Very small whole numbers (0 to 255)
- `decimal(p,s)` or `numeric(p,s)`: Exact decimal numbers where p=precision and s=scale
- `money`: Currency values
- `float`: Floating point numbers

### String Data Types
- `char(n)`: Fixed-length string (max 8,000 characters)
- `varchar(n)`: Variable-length string (max 8,000 characters); Stores non-unicode or ASCII characters
- `varchar(max)`: Variable-length string (max 2GB of data)
- `nvarchar(n)`: Unicode variable-length string; Stores UTF-16 characters; Supports all languages
- `text`: Variable-length string (max 2GB of data) - deprecated, use varchar(max) instead

### Date and Time Data Types
- `date`: Date only (YYYY-MM-DD)
- `time`: Time only (HH:MM:SS.nnnnnnn)
- `datetime`: Date and time
- `datetime2`: More precise date and time
- `datetimeoffset`: Date and time with time zone

### Other Data Types
- `bit`: Boolean value (0 or 1)
- `binary`: Binary data
- `uniqueidentifier`: GUID

## 2. Creating a Database

```sql
-- Create a new database
CREATE DATABASE SchoolDB;

-- Switch to the new database
USE SchoolDB;
```

## 3. Understanding Go
**GO**
- Is not a SQL statement - it's a command only recognized by SQL Server tools (SSMS, Azure Data Studio)
- Acts as a batch separator
- Tells SQL Server "execute everything I've written up to this point as one unit"

Here's why GO is necessary in certain situations:

1. **Changing Database Context**
```sql
CREATE DATABASE TestDB;
GO           -- Required here
USE TestDB;  -- Won't work without the GO above
```
Without GO, SQL Server would try to execute USE TestDB in the same batch as CREATE DATABASE, before the database exists.

2. **Creating Stored Procedures**
```sql
-- Won't work without GO
CREATE PROCEDURE GetEmployees
AS
BEGIN
    SELECT * FROM Employees;
END;
GO  -- Required here
```
The CREATE PROCEDURE statement must be the first statement in a batch.

3. **Variable Scope**
```sql
DECLARE @x int = 1;
SELECT @x;    -- Shows 1
GO            -- Ends the batch
SELECT @x;    -- Error! @x no longer exists
```

4. **When GO isn't needed:**
```sql
-- These work fine without GO
SELECT * FROM Employees;
INSERT INTO Employees VALUES ('John', 'Doe');
UPDATE Employees SET LastName = 'Smith';
```

The main difference from MySQL is that MySQL:
- Executes statements one by one
- Doesn't have the concept of batches
- Only needs semicolons to separate statements

## 4. Understanding Schemas

### What is a Schema?
A schema is a logical container or namespace for database objects (tables, views, procedures, functions, etc.). It helps in:
- Organizing database objects into logical groups
- Managing security permissions at a group level
- Preventing name conflicts between objects
- Separating different applications or modules within the same database

### Creating Schemas in SQL Server

```sql
-- Create a new schema
CREATE SCHEMA HR;
GO

-- Creating objects within a schema
CREATE TABLE HR.Employees (
    EmployeeID int IDENTITY(1,1) PRIMARY KEY,
    FirstName nvarchar(50),
    LastName nvarchar(50)
);

-- Moving objects between schemas
ALTER SCHEMA Finance TRANSFER HR.Employees;
```

### Schema Best Practices
1. Use meaningful schema names
2. Group related objects together
3. Use schemas for security boundaries
4. Consider using different schemas for different applications
5. Default schema is 'dbo' if not specified

### SQL Server vs MySQL Schema Differences
1. **Conceptual Differences**
   - SQL Server: Schemas are namespaces within a database
   - MySQL: Schemas are synonymous with databases

2. **Security Model**
   - SQL Server: Can set permissions at schema level
   - MySQL: Permissions are set at database level

3. **Object Naming**
   - SQL Server: `SchemaName.ObjectName`
   - MySQL: `DatabaseName.ObjectName`

4. **Default Schema**
   - SQL Server: 'dbo' is the default schema
   - MySQL: No schema concept, uses databases instead

### Example: Complete Schema Organization

```sql
-- Create schemas for different departments
CREATE SCHEMA HR;
CREATE SCHEMA Finance;
CREATE SCHEMA Sales;
GO

-- Create tables in specific schemas
CREATE TABLE HR.Employees (
    EmployeeID int IDENTITY(1,1) PRIMARY KEY,
    FirstName nvarchar(50),
    LastName nvarchar(50)
);

CREATE TABLE Finance.Expenses (
    ExpenseID int IDENTITY(1,1) PRIMARY KEY,
    Amount money,
    Description nvarchar(200)
);

-- Create a stored procedure in a schema
CREATE PROCEDURE HR.GetEmployeeCount
AS
BEGIN
    SELECT COUNT(*) FROM HR.Employees;
END;
GO

-- Set schema permissions
GRANT SELECT ON SCHEMA::HR TO HRUser;
DENY SELECT ON SCHEMA::Finance TO HRUser;
```

## 5. Creating Tables

### Table Structure Best Practices
1. Always include a primary key
2. Use appropriate data types
3. Consider adding constraints
4. Use meaningful column names

### Example: Creating Tables

```sql
-- Create Students table
CREATE TABLE Schema.Students (
    StudentID int IDENTITY(1,1) PRIMARY KEY,
    FirstName nvarchar(50) NOT NULL,
    LastName nvarchar(50) NOT NULL,
    DateOfBirth date,
    Email varchar(100) UNIQUE,
    EnrollmentDate datetime2 DEFAULT GETDATE()
);

-- Create Courses table
CREATE TABLE Schema.Courses (
    CourseID int IDENTITY(1,1) PRIMARY KEY,
    CourseName nvarchar(100) NOT NULL,
    Credits tinyint NOT NULL,
    Department nvarchar(50)
);

-- Create Enrollments table (relationship table)
CREATE TABLE Schema.Enrollments (
    EnrollmentID int IDENTITY(1,1) PRIMARY KEY,
    StudentID int FOREIGN KEY REFERENCES Schema.Students(StudentID), -- one way to create an FK
    CourseID int,
    CONSTRAINT FK_Enrollements_Courses FOREIGN KEY (CourseID) REFERENCES Schema.Courses(CourseID), -- another way to create FK - a named FK
    EnrollmentDate datetime2 DEFAULT GETDATE(),
    Grade decimal(3,1)
);
```

## 6. Editing Tables


### Adding / Editing Columns

```sql
-- Adding column
ALTER TABLE Schema.YourTableName
ALTER COLUMN ExistingColumnName NVARCHAR(100); -- Change to a new size


-- Create Enrollments table (relationship table)
ALTER TABLE Schema.YourTableName
ADD NewColumnName DATETIME DEFAULT GETDATE(); -- Adding a new column with a default value
```

## 7. Inserting Data

### Single Row Insert

```sql
-- Insert a single student
INSERT INTO Students (FirstName, LastName, DateOfBirth, Email)
VALUES ('John', 'Doe', '2000-01-15', 'john.doe@email.com');

-- Insert a single course
INSERT INTO Courses (CourseName, Credits, Department)
VALUES ('Introduction to Databases', 3, 'Computer Science');
```

### Multiple Row Insert

```sql
-- Insert multiple students
INSERT INTO Students (FirstName, LastName, DateOfBirth, Email)
VALUES 
    ('Jane', 'Smith', '2001-03-20', 'jane.smith@email.com'),
    ('Bob', 'Johnson', '2000-11-08', 'bob.johnson@email.com'),
    ('Alice', 'Williams', '2001-07-30', 'alice.williams@email.com');

-- Insert multiple courses
INSERT INTO Courses (CourseName, Credits, Department)
VALUES 
    ('Web Development', 4, 'Computer Science'),
    ('Data Structures', 3, 'Computer Science'),
    ('Database Design', 3, 'Information Systems');
```

## 8. Basic Queries

### Selecting Data

```sql
-- Select all students
SELECT * FROM Students;

-- Select specific columns
SELECT FirstName, LastName, Email 
FROM Students;

-- Select with conditions
SELECT * FROM Students 
WHERE DateOfBirth >= '2001-01-01';

-- Join tables
SELECT s.FirstName, s.LastName, c.CourseName, e.Grade
FROM Students s
JOIN Enrollments e ON s.StudentID = e.StudentID
JOIN Courses c ON e.CourseID = c.CourseID;
```

### Important Tips
1. Always use semicolons (;) at the end of each statement
2. Use meaningful table and column names
3. Comment your code for better understanding
4. Back up your database regularly
5. Test your queries with small data sets first