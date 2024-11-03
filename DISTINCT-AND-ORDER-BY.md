# DISTINCT AND ORDER BY

***
CREATE TABLE LibrarySections (
    section_id INT PRIMARY KEY,
    section_name VARCHAR(50)
);

INSERT INTO LibrarySections (section_id, section_name) VALUES
(1, 'Fiction'),
(2, 'Non-Fiction'),
(3, 'Children\'s Books'),
(4, 'Reference'),
(5, 'Periodicals'),
(6, 'Digital Media');

SELECT * FROM LibrarySections;

**OUTPUT**
![Online SQL Editor - Google Chrome 03-11-2024 22_16_33](https://github.com/user-attachments/assets/97829e58-ba4a-46ec-99f4-2434f79dff96)

# DISTINCT

***

SELECT DISTINCT section_name FROM LibrarySections;

**OUTPUT**
![Online SQL Editor - Google Chrome 03-11-2024 22_21_32](https://github.com/user-attachments/assets/d9d0e350-d0b7-4af1-a404-d8c4d0db17bf)

# ORDER BY

***
SELECT * FROM LibrarySections ORDER BY section_name ASC;

**OUTPUT**
![Online SQL Editor - Google Chrome 03-11-2024 22_27_30](https://github.com/user-attachments/assets/9d1bbd46-5c08-493b-94c1-8dfd478aa313)

# EXPLANATION

***

DISTINCT removes duplicate rows from the result set, while ORDER BY arranges the rows in ascending or descending order based on specified columns.