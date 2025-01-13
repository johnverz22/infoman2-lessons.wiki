## Introduction to Microsoft SQL Server

Microsoft SQL Server is a relational database management system (RDBMS) developed by Microsoft, designed to store and retrieve data as requested by other software applications. It supports a wide range of transaction processing, business intelligence, and analytics applications. SQL Server employs Structured Query Language (SQL) for managing and manipulating data.

### Key Features of SQL Server
- **Scalability**: Supports large volumes of data and high transaction rates.
- **Security**: Offers robust security features including encryption and authentication.
- **Integration**: Seamlessly integrates with other Microsoft products and services.
- **Advanced Analytics**: Provides built-in analytics capabilities for data analysis.

## Comparison with MySQL

| Feature                | Microsoft SQL Server                       | MySQL                                   |
|------------------------|-------------------------------------------|----------------------------------------|
| **Licensing**          | Commercial (various editions)             | Open-source (with commercial options)  |
| **Performance**        | Optimized for complex queries              | Generally faster for read-heavy workloads |
| **Data Types**         | Rich set of data types including XML, JSON | Basic set of data types                |
| **Stored Procedures**  | Advanced support with T-SQL               | Supports stored procedures but less advanced |
| **Replication**        | Multiple replication types available       | Supports various replication methods    |

## Setting Up the Environment

### Options for Setting Up MS SQL Server

1. **Azure Cloud**
   - Use Azure SQL Database for a fully managed database service.
   - Offers scalability, high availability, and built-in security features.
   - Ideal for cloud-native applications.

2. **Developer Setup**
   - Download the free SQL Server Developer Edition from the Microsoft website.
   - This edition includes all the features of the Enterprise edition but is meant for development and testing.

3. **On-Premise Single Server Setup**
   - Install SQL Server on a local machine or server.
   - Choose an appropriate edition based on your needs (Express, Standard, or Enterprise).
   - Follow the installation guide provided by Microsoft to configure your server.

## Running SQL Queries on MS SQL Server

### Using `sqlcmd`

`sqlcmd` is a command-line utility that allows you to interact with SQL Server. Here’s how to use it:

1. Open Command Prompt.
2. Connect to your SQL Server instance using:
   ```bash
   sqlcmd -S <ServerName> -U <Username> -P <Password>
   ```
3. Run a simple query:
   ```sql
   SELECT * FROM YourDatabase.YourTable;
   ```
4. Exit `sqlcmd` by typing:
   ```bash
   EXIT
   ```

## Connecting to SQL Server via Azure Data Studio

Azure Data Studio provides a user-friendly interface for connecting to both self-hosted SQL Server instances and Azure SQL Databases. Below are detailed steps for connecting to each type of server.

### Connecting to a Self-Hosted SQL Server

1. **Launch Azure Data Studio**: Open the application on your machine.

2. **Create a New Connection**:
   - Click on the "New Connection" button on the welcome page or use the shortcut `Ctrl + N`.
   - In the connection dialog, enter the following details:
     - **Server Name**: This can be your local machine name or `localhost` if the SQL Server is installed locally.
     - **Authentication Type**: Choose either SQL Login or Windows Authentication, depending on how your SQL Server is configured.
     - **User Name and Password**: If using SQL Login, enter your credentials.

3. **Advanced Settings (if necessary)**:
   - Click on "Advanced" to specify additional options such as port number (default is 1433) or connection timeout settings.

4. **Connect**:
   - Click on the "Connect" button. If you are connecting from a new IP address, you may need to configure firewall settings in SQL Server to allow access.

5. **Explore Your Database**:
   - Once connected, you can explore your databases, run queries, and manage your server objects through the interface.

### Connecting to Azure SQL Database

1. **Launch Azure Data Studio**: Open the application.

2. **Create a New Connection**:
   - Click on "New Connection" or use `Ctrl + N`.
   - Fill in the connection details:
     - **Server Name**: Enter the fully qualified server name provided in the Azure portal (e.g., `yourserver.database.windows.net`).
     - **Authentication Type**: Select "SQL Login."
     - **User Name**: Enter your Azure SQL Database username.
     - **Password**: Enter your password.

3. **Firewall Configuration**:
   - Upon attempting to connect, if your client IP is not whitelisted, you will see a prompt to create a new firewall rule. Click "OK" to add your current IP address to the allowed list.
   - You may also need to navigate to the Azure portal and configure firewall settings manually if issues persist.

4. **Connect**:
   - After entering all necessary credentials and settings, click "Connect."

5. **Explore Your Database**:
   - Once connected, you can run queries, view tables, and manage your database through Azure Data Studio.


Citations:
[1] https://www.youtube.com/watch?v=Td_pYlRraQE
[2] https://stackoverflow.com/questions/72988611/how-to-connect-mysql-local-database-to-azure-data-studio
[3] https://learn.microsoft.com/en-us/shows/data-exposed/how-to-connect-to-azure-sql-database-from-azure-data-studio
[4] https://www.youtube.com/watch?v=SJ8o7MEQ_Xk
