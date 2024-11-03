# FORGIEN KEY

***
-- Create Books Table
CREATE TABLE Books (
    book_id INT PRIMARY KEY,
    title VARCHAR(100) NOT NULL,
    author VARCHAR(50) NOT NULL,
    publication_date DATE,
    genre VARCHAR(30)
);

-- Create LibraryStaff Table
CREATE TABLE LibraryStaff (
    staff_id INT PRIMARY KEY,
    staff_name VARCHAR(50) NOT NULL,
    position VARCHAR(30) DEFAULT 'Librarian',
    book_id INT,
    FOREIGN KEY (book_id) REFERENCES Books(book_id)
);

-- Insert Data into Books Table
INSERT INTO Books (book_id, title, author, publication_date, genre) VALUES
(1, 'The Great Gatsby', 'F. Scott Fitzgerald', '1925-04-10', 'Fiction'),
(2, 'To Kill a Mockingbird', 'Harper Lee', '1960-07-11', 'Fiction'),
(3, 'A Brief History of Time', 'Stephen Hawking', '1988-04-01', 'Non-Fiction'),
(4, 'The Catcher in the Rye', 'J.D. Salinger', '1951-07-16', 'Fiction'),
(5, 'The Art of War', 'Sun Tzu', '5th Century BC', 'Philosophy');

-- Insert Data into LibraryStaff Table
INSERT INTO LibraryStaff (staff_id, staff_name, position, book_id) VALUES
(1, 'Alice Johnson', 'Head Librarian', 2),
(2, 'Bob Smith', 'Children’s Librarian', 1),
(3, 'Charlie Brown', 'Reference Librarian', 3),
(4, 'Diana Prince', 'Assistant Librarian', 4);

-- Select all records from Books Table
SELECT * FROM Books;

-- Select all records from LibraryStaff Table
SELECT * FROM LibraryStaff;

![Online SQL Editor - Google Chrome 03-11-2024 22_35_46](https://github.com/user-attachments/assets/34a823e5-0a12-493f-a5ec-d2b969088452)

# EXPLANATION

***
A foreign key is a field (or collection of fields) in one table that uniquely identifies a row of another table, establishing a link between the two tables to maintain referential integrity in the database.In your code, the foreign key is used in the EMP table to create a relationship with the project table.

