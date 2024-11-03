# CONSTRAINTS

***
CREATE TABLE library_staff (
    staff_id INT PRIMARY KEY,
    name VARCHAR(30) NOT NULL,
    role VARCHAR(20) DEFAULT 'unassigned',
    salary INT,
    employee_id VARCHAR(10) UNIQUE
);

INSERT INTO library_staff (staff_id, name, role, salary, employee_id) VALUES
(1, 'Alice', 'Librarian', 60000, 'LIB001'),
(2, 'Bob', 'Assistant Librarian', 45000, 'LIB002'),
(3, 'Charlie', 'Library Technician', 50000, 'LIB003');

SELECT * FROM library_staff;

**Output**

***
![Online SQL Editor - Google Chrome 03-11-2024 20_02_38](https://github.com/user-attachments/assets/810f2c2f-7208-4323-91bd-89ad32b3c7c6)


 # ERRORS

***
CREATE TABLE lib_staff (
    staff_id INT PRIMARY KEY,
    name VARCHAR(30) NOT NULL,
    role VARCHAR(20) DEFAULT 'unassigned',
    salary INT,
    employee_id VARCHAR(10) UNIQUE
);
INSERT INTO lib_staff (staff_id, name, role, salary, employee_id) VALUES
(1, 'Sri', 'Librarian', 60000, 'EMP001'),
(2, 'Vishnu', 'Assistant Librarian', 45000, 'EMP002'),
(3, 'Jai', 'Library Technician', 50000, 'EMP003');
SELECT * FROM lib_staff;

![Online SQL Editor - Google Chrome 03-11-2024 21_38_28](https://github.com/user-attachments/assets/598c76a4-84c5-440e-a65e-0476c3a76606)

### EXPLANATION

***
* PRIMARY KEY: Uniquely identifies each record in a table and cannot contain null values.
* NOT NULL: Ensures that a column cannot have a null value, requiring data entry for that column.
* DEFAULT: Specifies a default value for a column when no value is provided during record insertion.
* UNIQUE: Ensures all values in a column are distinct, preventing duplicate entries.
