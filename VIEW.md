# VIEW

***
CREATE TABLE book3(
    book_id INT PRIMARY KEY, 
    title VARCHAR(100), 
    author VARCHAR(50), 
    genre VARCHAR(30), 
    status VARCHAR(20), 
    location VARCHAR(50)
);
INSERT INTO book3 (book_id, title, author, genre, status, location) VALUES
(1, 'To Kill a Mockingbird', 'Harper Lee', 'Fiction', 'Available', 'Shelf A'),
(2, '1984', 'George Orwell', 'Dystopian', 'Checked Out', 'Shelf B'),
(3, 'The Great Gatsby', 'F. Scott Fitzgerald', 'Classic', 'Available', 'Shelf C'),
(4, 'The Catcher in the Rye', 'J.D. Salinger', 'Fiction', 'Reserved', 'Shelf D'),
(5, 'Sapiens: A Brief History of Humankind', 'Yuval Noah Harari', 'Non-Fiction', 'Available', 'Shelf E');

![image](https://github.com/user-attachments/assets/f7f6d763-6396-4225-9080-29427d608cb1)

## VIEW
CREATE VIEW available_books_view1 AS 
SELECT book_id, title, author 
FROM book3
WHERE status = 'Available';

-- Query the view to see available books
SELECT * FROM available_books_view1;

![image](https://github.com/user-attachments/assets/1f1813da-1ed6-4df6-9248-7d837f0257ec)

## EXPLANATION
A view is a saved SQL query that presents data from one or more tables as a virtual table, allowing simplified access to specific data without storing it physically.use DROP to delete the view of the table.
