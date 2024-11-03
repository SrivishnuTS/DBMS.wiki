# FUNCTIONS IN SQL

***
-- Create Members Table
CREATE TABLE Members (
    member_id INT PRIMARY KEY,
    member_name VARCHAR(50),
    membership_type VARCHAR(50),
    age INT,
    books_borrowed INT
);

-- Insert Data into Members Table
INSERT INTO Members (member_id, member_name, membership_type, age, books_borrowed) VALUES
(1, 'Sri', 'Student', 20, 3),
(2, 'Vishnu', 'Student', 21, 5),
(3, 'Jai', 'Faculty', 35, 2),
(4, 'Jana', 'Student', 22, 4),
(5, 'Thamem', 'Alumni', 23, 1);

-- Select all records from Members Table
SELECT * FROM Members;

![image](https://github.com/user-attachments/assets/1eabc1ae-c639-40fa-bf1e-b7468936fc4b)

# AGGREGATE FUNCTION
## COUNT

***

SELECT COUNT(*) AS total_members FROM Members;

![image](https://github.com/user-attachments/assets/928a992c-d664-4f87-b57f-1eba57436093)

## SUM

***
SELECT SUM(books_borrowed) AS total_books_borrowed FROM Members;

![image](https://github.com/user-attachments/assets/80eb09d8-8702-40ab-ab61-c4c538009a91)

## AVG

***
SELECT AVG(age) AS average_age FROM Members;

![image](https://github.com/user-attachments/assets/54f95ec8-a4d0-412c-9e5f-dd3f761c506e)

## MAX AND MIN

***
SELECT MAX(books_borrowed) AS highest_books_borrowed, 
       MIN(books_borrowed) AS lowest_books_borrowed 
FROM Members;

![image](https://github.com/user-attachments/assets/66a34063-af66-4bc5-ae3b-435323a742a5)

# STRING FUNCTIONS

## UPPER

***

SELECT UPPER(member_name) AS name_upper FROM Members;

![image](https://github.com/user-attachments/assets/4b932991-55b8-4544-918c-a2409a83a814)

## CONCAT

***
SELECT member_name || ' - ' || membership_type AS name_department FROM Members;

![image](https://github.com/user-attachments/assets/cefdf6f4-42f8-4f0b-ae94-905ae93d13f2)

# EXPLANATION

***

* COUNT(): Returns the total number of rows that match a condition.
* SUM(): Calculates the total sum of a numeric column.
* AVG(): Computes the average value of a numeric column.
* MAX(): Finds the highest value in a column.
* MIN(): Finds the lowest value in a column.
* UPPER(): Converts a string to uppercase.
* CONCAT(): Joins two or more strings into a single string (use || for SQLite).


