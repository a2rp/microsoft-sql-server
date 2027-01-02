# Microsoft SQL Server Notes

![microsoft sql server notes overview](screenshot.png)

A beginner-friendly, hands-on learning path for Microsoft SQL Server and Transact-SQL (T-SQL). It starts with databases and simple queries, then builds toward relational design, stored procedures, security, performance, backup and recovery, and a capstone project.

> **Course status:** All 32 lesson files are complete with beginner-friendly explanations, examples, exercises, challenges, and answers. Each lesson focuses on a topic; run examples in a disposable learning database.

## Who these notes are for

These notes are for learners who are new to SQL Server or relational databases. Basic computer skills are enough to begin. You do not need prior database experience. A little familiarity with spreadsheets can help, and later lessons introduce the concepts needed to work with application code.

## What you will learn

- Understand database servers, instances, databases, schemas, tables, rows, and relationships.
- Write T-SQL queries to select, filter, sort, group, and combine data.
- Create tables with appropriate data types, keys, defaults, and constraints.
- Safely add, update, and delete data.
- Use joins, subqueries, common table expressions, views, and stored procedures.
- Understand transactions, error handling, concurrency, and permissions.
- Read execution plans and use indexes thoughtfully.
- Back up and restore databases, import/export data, and automate maintenance.
- Connect applications safely and build a small inventory/orders database.

## How to study

1. Work through lessons 01–30 in order. Lessons 01–12 establish database and query foundations.
2. Run every script against a practice database, not a production system.
3. Predict the output before executing each query; then compare and explain any difference.
4. Complete each lesson's exercises before reading the answers in that same lesson.
5. Use the official documentation for syntax and features specific to your SQL Server version.
6. Complete the capstone in Lesson 30 and review the T-SQL recipes and final practice set.

## Lesson map

| Lesson | Topic |
| --- | --- |
| [01](lessons/01-introduction-installation-and-tools.md) | SQL Server, editions, installation, and tools |
| [02](lessons/02-relational-database-and-sql-foundations.md) | Relational databases and SQL foundations |
| [03](lessons/03-databases-schemas-and-tables.md) | Databases, schemas, and tables |
| [04](lessons/04-selecting-data-with-select.md) | Selecting data with `SELECT` |
| [05](lessons/05-filtering-sorting-and-paging.md) | Filtering, sorting, and paging |
| [06](lessons/06-expressions-operators-and-built-in-functions.md) | Expressions, operators, and built-in functions |
| [07](lessons/07-aggregate-functions-group-by-and-having.md) | Aggregates, `GROUP BY`, and `HAVING` |
| [08](lessons/08-joins-and-relational-queries.md) | Joins and relational queries |
| [09](lessons/09-subqueries-ctes-and-set-operations.md) | Subqueries, CTEs, and set operations |
| [10](lessons/10-insert-update-and-delete.md) | `INSERT`, `UPDATE`, and `DELETE` |
| [11](lessons/11-primary-keys-foreign-keys-and-constraints.md) | Keys, identity, and constraints |
| [12](lessons/12-views-and-indexed-views.md) | Views and indexed views |
| [13](lessons/13-stored-procedures-and-parameters.md) | Stored procedures and parameters |
| [14](lessons/14-user-defined-functions.md) | User-defined functions |
| [15](lessons/15-transactions-locking-and-isolation.md) | Transactions, locking, and isolation |
| [16](lessons/16-error-handling-and-dynamic-sql.md) | Error handling and dynamic SQL |
| [17](lessons/17-indexes-and-data-access-paths.md) | Indexes and data access paths |
| [18](lessons/18-query-plans-and-performance-tuning.md) | Query plans and performance tuning |
| [19](lessons/19-data-modeling-and-normalization.md) | Data modeling and normalization |
| [20](lessons/20-json-and-xml-data.md) | JSON and XML data |
| [21](lessons/21-logins-users-roles-and-permissions.md) | Logins, users, roles, and permissions |
| [22](lessons/22-backup-restore-and-recovery.md) | Backup, restore, and recovery |
| [23](lessons/23-import-export-and-bulk-data.md) | Import, export, and bulk data |
| [24](lessons/24-sql-server-agent-and-automation.md) | SQL Server Agent and automation |
| [25](lessons/25-monitoring-troubleshooting-and-maintenance.md) | Monitoring and maintenance |
| [26](lessons/26-high-availability-and-disaster-recovery.md) | High availability and disaster recovery |
| [27](lessons/27-advanced-data-features.md) | Sequences, temporal data, change tracking, and analytical features |
| [28](lessons/28-application-integration-and-safe-queries.md) | Application integration and safe queries |
| [29](lessons/29-database-deployment-and-version-control.md) | Deployment and database version control |
| [30](lessons/30-capstone-inventory-and-orders-database.md) | Capstone: inventory and orders database |
| [98](lessons/98-t-sql-reference-and-recipes.md) | T-SQL reference and practical recipes |
| [99](lessons/99-exercises-challenges-and-answers.md) | Final exercises, challenges, and answers |

## Getting started

SQL Server is a database engine; SSMS is a separate Windows application for connecting to and managing SQL Server. Installing SSMS alone does not install the Database Engine. Choose a SQL Server edition or a local/container-based learning setup appropriate for your computer, and install a compatible client tool.

For a Windows learning environment, follow Microsoft's current SQL Server installation guidance and install SQL Server Management Studio (SSMS). In SSMS, connect to the instance name shown by your installation. For a command-line workflow, Microsoft also provides `sqlcmd`; its available versions and syntax depend on which sqlcmd tool is installed.

A basic query looks like this:

```sql
SELECT name
FROM sys.databases
ORDER BY name;
```

Run practice examples only against a database you own or a dedicated sample database. Do not experiment with `UPDATE`, `DELETE`, schema changes, or restore operations on important data.

## Version and platform notes

SQL Server features vary by version, edition, deployment platform, and compatibility level. Examples should mention any minimum version or edition where it matters. SSMS is a management client; use the current Microsoft Learn download and compatibility guidance rather than assuming the client and server share the same version number. Azure SQL Database, SQL Server on Linux, containers, and on-premises SQL Server share many T-SQL concepts but differ in administration features.

## Official references

- [SQL Server documentation](https://learn.microsoft.com/en-us/sql/sql-server/)
- [SQL Server tutorials](https://learn.microsoft.com/en-us/sql/sql-server/tutorials-for-sql-server)
- [Write Transact-SQL statements](https://learn.microsoft.com/en-us/sql/t-sql/tutorial-writing-transact-sql-statements)
- [Install SQL Server Management Studio](https://learn.microsoft.com/en-us/ssms/download-sql-server-management-studio-ssms)
- [T-SQL reference](https://learn.microsoft.com/en-us/sql/t-sql/language-reference)
- [Backup and restore](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/)

## License

This learning material is provided under the MIT License. See [LICENSE](LICENSE).
