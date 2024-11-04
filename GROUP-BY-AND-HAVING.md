# GROUP BY AND HAVING

***
-- Create a new table named BookSales
CREATE TABLE BookSales (
    sale_id INT PRIMARY KEY,
    book_title VARCHAR(100),
    sale_amount DECIMAL(10, 2),
    sale_date DATE
);

-- Insert new values into the BookSales table
INSERT INTO BookSales (sale_id, book_title, sale_amount, sale_date) VALUES 
(1, 'The Great Gatsby', 15.99, '2024-10-01'), 
(2, '1984', 12.50, '2024-10-03'), 
(3, 'To Kill a Mockingbird', 10.99, '2024-10-05'), 
(4, 'The Catcher in the Rye', 14.50, '2024-10-07'), 
(5, 'Moby Dick', 18.00, '2024-10-09');

-- Select all records from the BookSales table
SELECT * FROM BookSales;-- Create a new table named BookSales
CREATE TABLE BookSales (
    sale_id INT PRIMARY KEY,
    book_title VARCHAR(100),
    sale_amount DECIMAL(10, 2),
    sale_date DATE
);

-- Insert new values into the BookSales table
INSERT INTO BookSales (sale_id, book_title, sale_amount, sale_date) VALUES 
(1, 'The Great Gatsby', 15.99, '2024-10-01'), 
(2, '1984', 12.50, '2024-10-03'), 
(3, 'To Kill a Mockingbird', 10.99, '2024-10-05'), 
(4, 'The Catcher in the Rye', 14.50, '2024-10-07'), 
(5, 'Moby Dick', 18.00, '2024-10-09');

-- Select all records from the BookSales table
SELECT * FROM BookSales;

![image](https://github.com/user-attachments/assets/427fa3cc-5a06-493b-abe7-2a499ebbcb07)


# GROUP BY

***
SELECT book_title, COUNT(*) AS sale_amount FROM BookSales GROUP BY book_title;

![image](https://github.com/user-attachments/assets/32d6c3b5-c2d3-4d41-b9b6-bd77674c2c20)

# HAVING

***


SELECT book_title, SUM(sale_amount) AS total_amount FROM BookSales GROUP BY book_title HAVING SUM(sale_amount) > 10;

![image](https://github.com/user-attachments/assets/d0225d25-c66e-4999-a572-99dd4c91ef30)

# EXPLANATION

***
GROUP BY organizes rows into groups based on a column, while HAVING filters those groups based on an aggregate condition.

Pages 12
Find a page…
[Home](https://github.com/sundara-raghav/2303737724421031-SQL/wiki)
[CONSTRAINTS](https://github.com/sundara-raghav/2303737724421031-SQL/wiki/CONSTRAINTS)
[CREATING TABLE](https://github.com/sundara-raghav/2303737724421031-SQL/wiki/CREATING-TABLE)
[DATE AND DATE FUNCTION](https://github.com/sundara-raghav/2303737724421031-SQL/wiki/DATE-AND-DATE-FUNCTION)
[DISTINCT AND ORDER BY](https://github.com/sundara-raghav/2303737724421031-SQL/wiki/DISTINCT-AND-ORDER-BY)
[FORGIEN KEY](https://github.com/sundara-raghav/2303737724421031-SQL/wiki/FORGIEN-KEY)
[FUNCTIONS IN SQL](https://github.com/sundara-raghav/2303737724421031-SQL/wiki/FUNCTIONS-IN-SQL)
[GROUP BY AND HAVING](https://github.com/sundara-raghav/2303737724421031-SQL/wiki/GROUP-BY-AND-HAVING)
[GROUP BY](https://github.com/sundara-raghav/2303737724421031-SQL/wiki/GROUP-BY-AND-HAVING#group-by)
[HAVING](https://github.com/sundara-raghav/2303737724421031-SQL/wiki/GROUP-BY-AND-HAVING#having)
[EXPLANATION](https://github.com/sundara-raghav/2303737724421031-SQL/wiki/GROUP-BY-AND-HAVING#explanation)
[JOINS](https://github.com/sundara-raghav/2303737724421031-SQL/wiki/JOINS)
[SUBQUIERIES, ALL, ANY AND EXISTS](https://github.com/sundara-raghav/2303737724421031-SQL/wiki/SUBQUIERIES,-ALL,-ANY-AND-EXISTS)
[VIEW](https://github.com/sundara-raghav/2303737724421031-SQL/wiki/VIEW)
[WHERE CLAUSE and CONDITIONS](https://github.com/sundara-raghav/2303737724421031-SQL/wiki/WHERE-CLAUSE-and-CONDITIONS)
Clone this wiki locally
https://github.com/sundara-raghav/2303737724421031-SQL.wiki.git
Footer