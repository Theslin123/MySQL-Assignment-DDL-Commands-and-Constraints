# MySQL-Assignment-DDL-Commands-and-Constraints
MySQL Assignment – DDL Commands & Constraints

Project Overview

This assignment focuses on practicing MySQL DDL (Data Definition Language) commands and implementing database constraints to create and manage an Employee Database.

Database Name

employee

Tables Created

1. Departments – Stores department information.
2. Location – Stores location details.
3. Employees – Stores employee information.

Part 1: DDL Commands

Practiced the following SQL commands:

* CREATE – Created the database and tables.
* ALTER – Added, modified, and dropped columns.
* RENAME – Renamed a column and a table.
* TRUNCATE – Removed all records from a table while keeping its structure.
* DROP – Deleted a table and database.

Part 2: Constraints

Implemented the following constraints:

Departments Table

* PRIMARY KEY
* NOT NULL

Location Table

* AUTO_INCREMENT
* PRIMARY KEY
* NOT NULL
* UNIQUE

Employees Table

* PRIMARY KEY
* NOT NULL
* ENUM (‘M’, ‘F’)
* CHECK (Age >= 18)
* DEFAULT (CURRENT_DATE)
* FOREIGN KEY (department_id)
* FOREIGN KEY (location_id)

Concepts Learned

* Creating and modifying database tables.
* Managing columns and table structures.
* Applying SQL constraints.
* Establishing relationships between tables using foreign keys.
* Understanding data integrity and validation.

Tools Used

* MySQL

Conclusion

Successfully completed the MySQL assignment by practicing DDL commands and implementing constraints to create and manage a relational Employee Database.
