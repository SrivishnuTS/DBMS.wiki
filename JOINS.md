# JOINS

***
-- Create the Books table
CREATE TABLE Book1 (
    BookID INT PRIMARY KEY,
    Title VARCHAR(100),
    Author VARCHAR(100),
    ISBN VARCHAR(20),
    PublishedYear INT
);

-- Create the Members table
CREATE TABLE Member (
    MemberID INT PRIMARY KEY,
    Name VARCHAR(50),
    MembershipDate DATE,
    Email VARCHAR(100)
);

-- Insert sample data into the Books table
INSERT INTO Book1 (BookID, Title, Author, ISBN, PublishedYear) VALUES 
(1, 'The Great Gatsby', 'F. Scott Fitzgerald', '9780743273565', 1925), 
(2, '1984', 'George Orwell', '9780451524935', 1949);

-- Insert sample data into the Members table
INSERT INTO Member (MemberID, Name, MembershipDate, Email) VALUES 
(1, 'Alice', '2023-01-15', 'alice@example.com'), 
(2, 'Bob', '2023-02-20', 'bob@example.com');

-- Select all records from the Books table
SELECT * FROM Book1;

-- Select all records from the Members table
SELECT * FROM Member;

![image](https://github.com/user-attachments/assets/e670555b-4626-443a-9895-d688ad8de15f)

# INNER JOIN

***
SELECT Member.Name AS Member, Book1.Title AS Book
FROM Member
INNER JOIN BorrowedBook ON Member.MemberID = BorrowedBook.MemberID
INNER JOIN Book1 ON BorrowedBook.BookID = Book1.BookID;

![image](https://github.com/user-attachments/assets/9e0cb6ca-ece5-449f-b7fe-4f9a4acbb86b)

# LEFT JOIN

***

SELECT Book1.BookID AS ID, Member.MemberID AS Member_id
FROM Book1
LEFT JOIN BorrowedBook ON Book1.BookID = BorrowedBook.BookID
LEFT JOIN Member ON BorrowedBook.MemberID = Member.MemberID;

![image](https://github.com/user-attachments/assets/7774711a-3875-43c4-9e56-e07148c27ceb)

# RIGHT JOIN

***
SELECT Member.Name AS Member, Book1.Title AS Book
FROM BorrowedBook
RIGHT JOIN Member ON Member.MemberID = BorrowedBook.MemberID
RIGHT JOIN Book1 ON BorrowedBook.BookID = Book1.BookID;

![image](https://github.com/user-attachments/assets/8844c70b-514a-4df2-9779-5ed406f3636a)
