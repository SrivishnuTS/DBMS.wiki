# DATE AND DATE FUNCTION

***
CREATE TABLE BookLoans (
    loan_id INT PRIMARY KEY,
    member_id INT,
    member_name VARCHAR(100),
    book_title VARCHAR(100),
    loan_date DATE DEFAULT CURRENT_DATE,
    return_date DATE
);

INSERT INTO BookLoans (loan_id, member_id, member_name, book_title, return_date) VALUES
(1, 1, 'Jai', 'Introduction to Algorithms', '2023-10-15'),
(2, 2, 'Vishnu', 'The Great Gatsby', '2023-10-20'),
(3, 3, 'Sundar', '1984', '2023-10-18'),
(4, 4, 'Jana', 'To Kill a Mockingbird', '2023-10-22'),
(5, 5, 'Vishak', 'Pride and Prejudice', NULL);

SELECT * FROM BookLoans;

**OUTPUT**
![Online SQL Editor - Google Chrome 03-11-2024 22_07_08](https://github.com/user-attachments/assets/c45b7560-9619-41e7-a110-3476dd1213f1)

# EXPLANATION
* DATE is used for date values (year, month, day). 
* The function used is CURRENT_DATE.

