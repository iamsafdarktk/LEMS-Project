# LEMS-Project
Laboratory Equipment Management System - Java DSA Project
# Laboratory Equipment Management System (LEMS)

## Project Overview
LEMS is a Java-based Laboratory Equipment Management System. The supplied source code includes student functions, equipment management, borrowing requests, lab assistant operations, admin operations, and MySQL database access.

## Technology
- Java
- MySQL
- JDBC
- Data Structures and Algorithms

## Source Code
The complete supplied Java source is located at:

`src/MainLEMS.java`

The source code has been kept unchanged. It is stored as one Java file containing multiple classes.

## Database Configuration
The source code uses a MySQL database named `lems_db` and a MySQL JDBC driver. Configure the database and JDBC driver in your local development environment before running the program.

The database schema/SQL script was not included in the supplied source file.

## How to Run
1. Install a compatible JDK.
2. Install MySQL and configure the `lems_db` database.
3. Add the MySQL Connector/J JDBC driver to the project classpath.
4. Open `src/MainLEMS.java` in your Java IDE.
5. Compile and run the `MainLEMS` class.

## Important Security Note
The supplied source contains database login details and an admin login credential directly in the code. Do not publish this repository publicly until those credentials have been changed or secured. This README does not modify the source code.
