
# SQL Practice

## 1. Database and Table Creation

### 1.1 Myntra Database
### 1.2 Company Database

## 2. Insert Sample Data

### 2.1 Myntra Database
### 2.2 Company Database

## 3. Verify Database and Tables

## 4. SQL Practice Questions



## 1. Database and Table Creation

### 1.1 Myntra Database



CREATE DATABASE IF NOT EXISTS myntra;
USE myntra;

CREATE TABLE `user` (
    user_id INT PRIMARY KEY AUTO_INCREMENT,
    firstName VARCHAR(50),
    lastName VARCHAR(50),
    email VARCHAR(100),
    phone_number VARCHAR(15),
    password VARCHAR(255)
);

CREATE TABLE product (
    product_id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100),
    description TEXT,
    price DECIMAL(10,2),
    category VARCHAR(50),
    brand VARCHAR(50)
);

CREATE TABLE orders (
    order_id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT,
    order_date DATE,
    total_amount DECIMAL(10,2),
    status VARCHAR(30),
    FOREIGN KEY (user_id) REFERENCES `user`(user_id)
);

CREATE TABLE orderitem (
    order_item_id INT PRIMARY KEY AUTO_INCREMENT,
    order_id INT,
    product_id INT,
    quantity INT,
    price DECIMAL(10,2),
    FOREIGN KEY (order_id) REFERENCES orders(order_id),
    FOREIGN KEY (product_id) REFERENCES product(product_id)
);



## 1. SELECT, WHERE & Arithmetic Operations

### Q1. Display the product name and price increased by 10%.

```sql
SELECT name,
    price * 1.10 AS increased_price
FROM product;
```

### Q2. Display the product ID and price after a discount of 15%.

```sql
SELECT product_id,
       price * 0.85 AS discounted_price
FROM product;
```

### Q3. Display all the details of the products whose brand is Nike.

```sql
SELECT *
FROM product
WHERE brand = 'Nike';
```

### Q4. Display the name and brand of the products whose price is less than 1000.

```sql
SELECT name, brand
FROM product
WHERE price < 1000;
```

### Q5. Display the details of the products whose price is greater than or equal to 2000.

```sql
SELECT *
FROM product
WHERE price >= 2000;
```

### Q6. Display the details of the products whose brand is not Puma.

```sql
SELECT *
FROM product
WHERE brand != 'Puma';
```

### Q7. Display the name and price of the products whose category is Footwear and price is greater than 500.

```sql
SELECT name, price
FROM product
WHERE category = 'Footwear'
AND price > 500;
```

### Q8. Display the details of the products whose brand is Levis or Zara.

```sql
SELECT *
FROM product
WHERE brand = 'Levis' OR brand = 'Zara';
```

**Using IN operator:**

```sql
SELECT *
FROM product
WHERE brand IN ('Levis', 'Zara');
```

### Q9. Display the names of the products whose price is between 500 and 1500.

```sql
SELECT name
FROM product
WHERE price BETWEEN 500 AND 1500;
```

### Q10. Display the details of the products whose price is not between 1000 and 3000.

```sql
SELECT *
FROM product
WHERE price NOT BETWEEN 1000 AND 3000;
```

### Q11. Display the details of the products whose brand is Adidas, Nike or Puma using the IN operator.

```sql
SELECT *
FROM product
WHERE brand IN ('Adidas', 'Nike', 'Puma');
```

### Q12. Display the name and category of the products whose category is neither Clothing nor Footwear using the NOT IN operator.

```sql
SELECT name, category
FROM product
WHERE category NOT IN ('Clothing', 'Footwear');
```

### Q13. Display the unique categories from the product table.

```sql
SELECT DISTINCT category
FROM product;
```

### Q14. Display the unique brand names of the products in the Clothing category.

```sql
SELECT DISTINCT brand
FROM product
WHERE category = 'Clothing';
```

### Q15. Display the name, brand and price (increased by 20%) of the Puma products whose price is greater than 500.

```sql
SELECT name,
       brand,
       price * 1.20 AS increased_price
FROM product
WHERE brand = 'Puma'
AND price > 500;
```

### Q16. Display the details of the products whose product ID is between 3 and 8.

```sql
SELECT *
FROM product
WHERE product_id BETWEEN 3 AND 8;
```

### Q17. Display the name and brand of the products whose product ID is not between 3 and 8.

```sql
SELECT name, brand
FROM product
WHERE product_id NOT BETWEEN 3 AND 8;
```

### Q18. Display the name and the price reduced by 150 rupees, with the column name "new price".

```sql
SELECT name,
       price - 150 AS 'new price'
FROM product;
```

### Q19. Display the brand and price of the products whose price is below 600 or category is Electronics.

```sql
SELECT brand, price
FROM product
WHERE price < 600 OR category = 'Electronics';
```

## 2. NULL Values & Orders Table

### Q20. Display the details of the orders whose status is not NULL.

```sql
SELECT *
FROM orders
WHERE status IS NOT NULL;
```

### Q21. Display the details of the orders whose status is NULL.

```sql
SELECT *
FROM orders
WHERE status IS NULL;
```

### Q22. Display the details of the orders whose total amount is greater than 2000 and status is not NULL.

```sql
SELECT *
FROM orders
WHERE total_amount > 2000
AND status IS NOT NULL;
```

### Q23. Display the details of the orders whose status is Pending or Shipped.

```sql
SELECT *
FROM orders
WHERE status IN ('Pending', 'Shipped');
```

### Q24. Display the order ID and total amount of the orders whose status is not Delivered.

```sql
SELECT order_id, total_amount
FROM orders
WHERE status != 'Delivered';
```

### Q25. Display the details of the orders whose total amount is between 1000 and 3000.

```sql
SELECT *
FROM orders
WHERE total_amount BETWEEN 1000 AND 3000;
```

## 3. User Table

### Q26. Display the first name and email of the users whose last name is Reddy.

```sql
SELECT firstName, email
FROM user
WHERE lastName = 'Reddy';
```

### Q27. Display the user ID and first name of the users whose phone number is NULL.

```sql
SELECT user_id, firstName
FROM user
WHERE phone_number IS NULL;
```

### Q28. Display the user ID, first name and last name of the users whose last name is Singh or Gowda.

```sql
SELECT user_id, firstName, lastName
FROM user
WHERE lastName IN ('Singh', 'Gowda');
```

## 4. OrderItem Table

### Q29. Display the order item ID, order ID and price after a 10% discount of the order items whose quantity is greater than 1.

```sql
SELECT order_item_id,
       order_id,
       price * 0.90 AS discounted_price
FROM orderitem
WHERE quantity > 1;
```
## SQL Practice Questions (30–36)

### Question 30
**Display the employee first name and annual salary of the employees whose salary is greater than 30000.**

```sql
USE company;

SELECT e_fname, salary * 12 AS annual_sal
FROM employee
WHERE salary > 30000;
```

### Question 31
**Display the employee ID, first name and the quarterly salary (salary multiplied by 3) of each employee.**

```sql
SELECT e_id, e_fname, salary * 3 AS quarterly_sal
FROM employee;

```

### Question 32
**Display the details of the employees whose department ID is 21 or 22 using the IN operator.**

```sql
SELECT *
FROM employee
WHERE d_id IN (21, 22);
```

### Question 33
**Display the employee first name and the new salary after a hike of 10%, with the column name “new salary”.**

```sql
SELECT e_fname, salary * 1.10 AS `new salary`
FROM employee;
```

### Question 34
**Display the first name and salary of the employees whose salary is not between 20000 and 50000.**

```sql
SELECT e_fname, salary
FROM employee
WHERE salary NOT BETWEEN 20000 AND 50000;
```

### Question 35
**Display the details of the employees whose commission_pct is greater than 1.**

```sql
SELECT *
FROM employee
WHERE commission_pct > 1;
```

### Question 36
**Display the department ID and department name of the departments whose department ID is greater than 22.**

```sql
SELECT d_id, d_name
FROM department
WHERE d_id > 22;
```


---

## SQL Clauses Covered

- SELECT
- FROM
- WHERE
- DISTINCT
- AND
- OR
- IN
- NOT IN
- BETWEEN
- NOT BETWEEN
- IS NULL
- IS NOT NULL
- Arithmetic Operations
- Column Aliases
