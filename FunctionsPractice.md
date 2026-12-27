
```sql
-- ==========================================
-- MYSQL FUNCTIONS PRACTICE
-- ==========================================


-- ==========================================
-- DATABASE: MYNTRA
-- ==========================================

USE myntra;


-- 1. Display the first name in lower case and the last name in upper case of all the users.

SELECT
    LOWER(firstName) AS first_name,
    UPPER(lastName) AS last_name
FROM user;


-- 2. Display the product name and the length of the product name.

SELECT
    name,
    LENGTH(name) AS name_length
FROM product;


-- 3. Display the first name and last name of the users together as "user name", separated by a hyphen.

SELECT
    CONCAT(firstName, '-', lastName) AS `user name`
FROM user;


-- 4. Display the first three characters of every product name.

SELECT
    LEFT(name, 3) AS three_character
FROM product;


-- 5. Display the product name and the position of the letter e in it.

SELECT
    name,
    LOCATE('e', name) AS position
FROM product;


-- 6. Display the product names after replacing the word T-shirt with Tee.

SELECT
    name,
    REPLACE(name, 'T-shirt', 'Tee') AS name_replace
FROM product;


-- 7. Display the brand names after removing the leading letter A from the brands that start with A.

SELECT
    brand,
    SUBSTRING(brand, 2) AS brand_name
FROM product
WHERE brand LIKE 'A%';


-- 8. Display the email IDs of all the users in upper case.

SELECT
    UPPER(email) AS email
FROM user;


-- ==========================================
-- NUMERIC FUNCTIONS
-- ==========================================


-- 9. Display the product name and the price rounded to the nearest hundred.

SELECT
    name,
    ROUND(price, -2) AS round_price
FROM product;


-- 10. Display the product ID and the price truncated at position -3.

SELECT
    product_id,
    TRUNCATE(price, -3) AS truncated_price
FROM product;


-- 11. Display the product name and the price after a 12.5% discount, rounded to one decimal place.

SELECT
    name,
    ROUND(price - (price * 12.5 / 100), 1) AS discounted_price
FROM product;


-- 12. Display the product name, the ceil value and the floor value of the price divided by 7.

SELECT
    name,
    CEIL(price / 7) AS ceil_value,
    FLOOR(price / 7) AS floor_value
FROM product;


-- 13. Display the product name and the remainder when the price is divided by 7.

SELECT
    name,
    MOD(price, 7) AS remainder
FROM product;


-- 14. Display the details of the products whose product ID is an even number (use mod).

SELECT *
FROM product
WHERE MOD(product_id, 2) = 0;


-- ==========================================
-- DATE AND TIME FUNCTIONS
-- ==========================================


-- 15. Display the order ID and only the date of the order (without the time).

SELECT
    order_id,
    DATE(order_date) AS order_date
FROM orders;


-- 16. Display the order ID, year, month and day of the order separately.

SELECT
    order_id,
    YEAR(order_date) AS year,
    MONTH(order_date) AS month,
    DAY(order_date) AS day
FROM orders;


-- 17. Display the order ID and order date in YYYY-MM-DD format.

SELECT
    order_id,
    DATE_FORMAT(order_date, '%Y-%m-%d') AS formatted_date
FROM orders;


-- 18. Display the order ID and the order date in the format Monday 5th June 2024.

SELECT
    order_id,
    DATE_FORMAT(order_date, '%W %D %M %Y') AS newOrderDate
FROM orders;


-- 19. Display the details of the orders placed in the year 2024.

SELECT *
FROM orders
WHERE YEAR(order_date) = 2024;


-- 20. Display the order date and the date after adding 7 days to it.

SELECT
    order_date,
    DATE_ADD(order_date, INTERVAL 7 DAY) AS new_order
FROM orders;


-- ==========================================
-- CONDITIONAL FUNCTIONS
-- ==========================================


-- 21. Display the user ID, first name and phone number.
-- If the phone number is not there, display Not available.

SELECT
    user_id,
    firstName,
    IFNULL(phone_number, 'NOT AVAILABLE') AS phone_number
FROM user;


-- 22. Display the order ID and status.
-- If the status is not updated, display Pending update.

SELECT
    order_id,
    IF(status = 'Pending', 'Pending update', status) AS status
FROM orders;


-- 23. Display the order ID and 1 or 0 to show whether the status is null.

SELECT
    order_id,
    IF(status IS NULL, 1, 0) AS status
FROM orders;


-- 24. Display the product name, price and "Costly" if the price is greater than 2000, else "Affordable".

SELECT
    name,
    price,
    IF(price > 2000, 'Costly', 'Affordable') AS price_status
FROM product;


-- 25. Display the product name, brand and discounted price:
-- 30% for Adidas, 20% for Zara and 5% for the other brands.

SELECT
    name,
    brand,
    CASE
        WHEN brand = 'Adidas' THEN price - (price * 30 / 100)
        WHEN brand = 'Zara' THEN price - (price * 20 / 100)
        ELSE price - (price * 5 / 100)
    END AS discounted_price
FROM product;


-- 26. Display the order ID and status, showing null in place of Delivered.

SELECT
    order_id,
    IF(status = 'Delivered', NULL, status) AS new_status
FROM orders;


-- ==========================================
-- DATABASE: COMPANY
-- ==========================================

USE company;


-- ==========================================
-- STRING AND NUMERIC FUNCTIONS
-- ==========================================


-- 27. Display the employee full name (first name and last name together) with the length of the full name.

SELECT
    CONCAT(e_fname, ' ', e_lname) AS full_name,
    LENGTH(CONCAT(e_fname, ' ', e_lname)) AS name_length
FROM employee;


-- 28. Display the employee first name and the salary rounded to the nearest thousand.

SELECT
    e_fname,
    ROUND(salary, -3) AS rounded_salary
FROM employee;


-- 29. Display the employee first name and the year in which the employee was hired.

SELECT
    e_fname,
    YEAR(hire_date) AS year
FROM employee;


-- 30. Display the employee first name and the number of days between the hire date and the current date.

SELECT
    e_fname,
    DATEDIFF(CURDATE(), hire_date) AS number_of_days
FROM employee;


-- 31. Display the employee first name and the number of years since the hire date.

SELECT
    e_fname,
    TIMESTAMPDIFF(YEAR, hire_date, CURDATE()) AS since_year
FROM employee;


-- 32. Display the last day of the month of the hire date of each employee.

SELECT
    e_fname,
    LAST_DAY(hire_date) AS last_day
FROM employee;


-- ==========================================
-- CONDITIONAL FUNCTIONS
-- ==========================================


-- 33. Display the employee first name, salary and grade:
-- High if salary is above 50000,
-- Medium if it is from 25000 to 50000,
-- else Low.

SELECT
    e_fname,
    salary,
    CASE
        WHEN salary > 50000 THEN 'High'
        WHEN salary BETWEEN 25000 AND 50000 THEN 'Medium'
        ELSE 'Low'
    END AS salary_grade
FROM employee;


-- 34. Display the employee first name, commission_pct and "Bonus" if commission_pct is greater than 1, else "No bonus".

SELECT
    e_fname,
    commission_pct,
    CASE
        WHEN commission_pct > 1 THEN 'Bonus'
        ELSE 'No bonus'
    END AS new_commission
FROM employee;


-- ==========================================
-- WINDOW FUNCTIONS
-- ==========================================


-- 35. Display the first name, salary and rank of each employee in descending order of salary using RANK.

SELECT
    e_fname,
    salary,
    RANK() OVER (ORDER BY salary DESC) AS employee_rank
FROM employee;


-- 36. Display the same ranking using DENSE_RANK and compare it with RANK.

SELECT
    e_fname,
    salary,
    RANK() OVER (ORDER BY salary DESC) AS employee_rank,
    DENSE_RANK() OVER (ORDER BY salary DESC) AS employee_dense
FROM employee;


-- 37. Give a row number to every product in ascending order of price.

USE myntra;

SELECT
    name,
    price,
    ROW_NUMBER() OVER (ORDER BY price ASC) AS product_num
FROM product;


-- 38. Display the rank of every product based on the price within its category.

SELECT
    name,
    category,
    price,
    RANK() OVER (
        PARTITION BY category
        ORDER BY price DESC
    ) AS product_rank
FROM product;


-- 39. Display the dense rank of every employee based on salary within the department.

USE company;

SELECT
    e_fname,
    d_id,
    salary,
    DENSE_RANK() OVER (
        PARTITION BY d_id
        ORDER BY salary DESC
    ) AS employee_rank
FROM employee;


-- 40. Display the row number of every product based on price within the brand.

USE myntra;

SELECT
    name,
    brand,
    price,
    ROW_NUMBER() OVER (
        PARTITION BY brand
        ORDER BY price DESC
    ) AS product_row
FROM product;

```