# WHERE CLAUSE and CONDITIONS
-- Create the library_staff1 table
CREATE TABLE library_staff1 (
    staff_id INT PRIMARY KEY, 
    full_name VARCHAR(50), 
    position VARCHAR(100), 
    salary DECIMAL(10, 2), 
    employment_date DATE
);

-- Insert example values into the library_staff table
INSERT INTO library_staff1 (staff_id, full_name, position, salary, employment_date) VALUES 
(1, 'Jai', 'Librarian', 50000.00, '2020-01-15'), 
(2, 'Sri', 'Assistant Librarian', 40000.00, '2019-03-20'), 
(3, 'Vishnu', 'Library Technician', 45000.00, '2021-06-10'), 
(4, 'Jana', 'Cataloging Specialist', 55000.00, '2018-09-25'), 
(5, 'Thamem', 'Head of Circulation', 60000.00, '2017-11-30');

-- Query the library_staff table to see the staff details
SELECT * FROM library_staff1;

![image](https://github.com/user-attachments/assets/29dc642b-bc8e-4336-9bbe-a641af853e4d)

# WHERE

SELECT * FROM Employee WHERE annual_salary > 60000;

![image](https://github.com/user-attachments/assets/5c2c6574-08d6-4b31-a574-c4da46f5231b)

# AND

SELECT * FROM library_staff WHERE position = 'Librarian' AND salary > 45000;

![image](https://github.com/user-attachments/assets/c6916e0c-5ea5-4c24-bf9c-fd257709841e)

# OR

![image](https://github.com/user-attachments/assets/57398aac-312e-4a47-8694-940d7a7741a3)

# IN
SELECT * FROM library_staff1 WHERE position IN ('Librarian', 'Cataloging Specialist');

![image](https://github.com/user-attachments/assets/50ea69e6-b346-449c-b270-7ecea8b6fe0a)

# NOT IN

SELECT * FROM library_staff1 WHERE position NOT IN ('Librarian', 'Cataloging Specialist');

![image](https://github.com/user-attachments/assets/3c4d9d6c-e6ff-4a4b-b0f5-1283e5af13cc)

# LIKE

SELECT * FROM library_staff1 WHERE position LIKE 'Librar%';

![image](https://github.com/user-attachments/assets/e552ec16-8c1b-4773-bb44-cc24557d8c30)


# UPDATE
UPDATE library_staff1 
SET salary = salary * 1.10 
WHERE jobdesp = 'Librarian';

![image](https://github.com/user-attachments/assets/d68f505a-33b3-4a1c-ab88-ef71e2fa5201)


