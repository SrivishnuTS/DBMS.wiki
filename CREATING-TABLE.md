# CREATING TABLE

***
CREATE TABLE library_members (
    member_id INT PRIMARY KEY,
    member_name VARCHAR(50),
    membership_type VARCHAR(20) DEFAULT 'Regular'
);
INSERT INTO library_members (member_id, member_name, membership_type) VALUES
(1, 'Arjun', 'Student'),
(2, 'Sri', 'Faculty'),
(3, 'Rahul', 'Student'),
(4, 'Vishnu', 'Visitor'),
(5, 'Sundar', 'Student'),
(6, 'Thamem', 'Faculty'),
(7, 'Jai', 'Visitor'),
(8, 'Jana', 'Student');
SELECT * FROM library_members;

**OUTPUT**
![image](https://github.com/user-attachments/assets/6197fd8f-3e0b-46dd-8011-03ab06e2d8ab)

# EXPLANATION

***
* CREATE TABLE: Creates a table named students with columns id, name, and membership type.
* INSERT INTO: Adds 8 rows of student data with their ID, name, and membership type.
* SELECT * FROM students: Retrieves and displays all records from the students table.
