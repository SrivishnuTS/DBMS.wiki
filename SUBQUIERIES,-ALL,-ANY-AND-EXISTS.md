# SUBQUIERIES, ALL, ANY AND EXISTS

***

-- Create the books table
CREATE TABLE book2 ( 
    book_id INT, 
    title VARCHAR(100), 
    author VARCHAR(50), 
    genre VARCHAR(30) 
);

-- Create the members table
CREATE TABLE member1 ( 
    member_id INT, 
    name VARCHAR(50), 
    membership_date DATE 
);

-- Create the loans table
CREATE TABLE loans ( 
    loan_id INT, 
    member_id INT, 
    book_id INT, 
    loan_date DATE, 
    return_date DATE 
);

-- Insert values into the books table
INSERT INTO book2 (book_id, title, author, genre) VALUES 
(1, 'The Great Gatsby', 'F. Scott Fitzgerald', 'Fiction'), 
(2, '1984', 'George Orwell', 'Dystopian'), 
(3, 'To Kill a Mockingbird', 'Harper Lee', 'Fiction'), 
(4, 'Moby Dick', 'Herman Melville', 'Adventure');

-- Insert values into the members table
INSERT INTO member1 (member_id, name, membership_date) VALUES 
(1, 'Alice Johnson', '2023-01-15'), 
(2, 'Bob Smith', '2023-02-20'), 
(3, 'Charlie Brown', '2023-03-10');

-- Insert values into the loans table
INSERT INTO loans (loan_id, member_id, book_id, loan_date, return_date) VALUES 
(1, 1, 1, '2023-04-01', NULL), 
(2, 1, 2, '2023-04-02', '2023-04-10'), 
(3, 2, 3, '2023-04-05', NULL), 
(4, 3, 4, '2023-04-03', '2023-04-15');

# ALL

***
SELECT name 
FROM member1
WHERE member_id IN (SELECT member_id FROM loans WHERE return_date IS NULL);

![image](https://github.com/user-attachments/assets/a807e88f-3ef6-47ca-88a5-80dd06fd5eb5)

# ANY

***

SELECT name 
FROM member1 
WHERE member_id = ANY (SELECT member_id FROM loans WHERE loan_date IS NOT NULL);

![image](https://github.com/user-attachments/assets/9237c813-3498-4f14-b258-55d7a8f9c63c)

# EXISTS

***

SELECT name 
FROM member1 
WHERE EXISTS (SELECT 1 FROM loans WHERE member1.member_id = loans.member_id);

![image](https://github.com/user-attachments/assets/af33895e-cdd5-42e0-a45b-b67044be5b6a)

# EXPLANATION


***
ALL: Requires a match with all values returned by the subquery. ANY: Requires a match with at least one value returned by the subquery. EXISTS: Checks for the existence of any records in the subquery that satisfy the condition.