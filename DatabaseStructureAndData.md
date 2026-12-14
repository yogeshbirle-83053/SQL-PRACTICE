# SQL Practice – Database Structure and Sample Data

## 1. Database Creation

### 1.1 Myntra Database

```sql
CREATE DATABASE IF NOT EXISTS myntra;
USE myntra;
```

### 1.2 Company Database

```sql
CREATE DATABASE IF NOT EXISTS company;
USE company;
```

---

## 2. Table Creation

### 2.1 Myntra Database Tables

#### 2.1.1 User Table

```sql
CREATE TABLE user (
    user_id INT PRIMARY KEY AUTO_INCREMENT,
    firstName VARCHAR(50),
    lastName VARCHAR(50),
    email VARCHAR(100),
    phone_number VARCHAR(15),
    password VARCHAR(255)
);
```

#### 2.1.2 Product Table

```sql
CREATE TABLE product (
    product_id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100),
    description TEXT,
    price DECIMAL(10,2),
    category VARCHAR(50),
    brand VARCHAR(50)
);
```

#### 2.1.3 Orders Table

```sql
CREATE TABLE orders (
    order_id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT,
    order_date DATE,
    total_amount DECIMAL(10,2),
    status VARCHAR(30),
    FOREIGN KEY (user_id) REFERENCES user(user_id)
);
```

#### 2.1.4 OrderItem Table

```sql
CREATE TABLE orderitem (
    order_item_id INT PRIMARY KEY AUTO_INCREMENT,
    order_id INT,
    product_id INT,
    quantity INT,
    price DECIMAL(10,2),
    FOREIGN KEY (order_id) REFERENCES orders(order_id),
    FOREIGN KEY (product_id) REFERENCES product(product_id)
);
```

### 2.2 Company Database Tables

#### 2.2.1 Department Table

```sql
CREATE TABLE department (
    d_id INT PRIMARY KEY AUTO_INCREMENT,
    d_name VARCHAR(100)
);
```

#### 2.2.2 Employee Table

```sql
CREATE TABLE employee (
    e_id INT PRIMARY KEY AUTO_INCREMENT,
    e_fname VARCHAR(50),
    e_lname VARCHAR(50),
    e_email VARCHAR(100),
    e_phone_no VARCHAR(15),
    hire_date DATE,
    salary DECIMAL(10,2),
    commission_pct DECIMAL(5,2),
    d_id INT,
    FOREIGN KEY (d_id) REFERENCES department(d_id)
);
```

---

## 3. Insert Sample Data

### 3.1 Myntra Database

#### 3.1.1 Insert Product Data

```sql
USE myntra;

INSERT INTO product (name, description, price, category, brand)
VALUES
('T-Shirt', 'Cotton T-Shirt', 500, 'Clothing', 'Nike'),
('Jeans', 'Blue Denim Jeans', 1200, 'Clothing', 'Levis'),
('Shoes', 'Running Shoes', 2000, 'Footwear', 'Puma'),
('Watch', 'Smart Watch', 3000, 'Accessories', 'Fastrack'),
('Bag', 'Laptop Bag', 1500, 'Accessories', 'Skybags'),
('Jacket', 'Winter Jacket', 2500, 'Clothing', 'Adidas');
```

**Product Table Data**

| product_id | name | description | price | category | brand |
|---:|---|---|---:|---|---|
| 1 | T-Shirt | Cotton T-Shirt | 500 | Clothing | Nike |
| 2 | Jeans | Blue Denim Jeans | 1200 | Clothing | Levis |
| 3 | Shoes | Running Shoes | 2000 | Footwear | Puma |
| 4 | Watch | Smart Watch | 3000 | Accessories | Fastrack |
| 5 | Bag | Laptop Bag | 1500 | Accessories | Skybags |
| 6 | Jacket | Winter Jacket | 2500 | Clothing | Adidas |

#### 3.1.2 Insert User Data

```sql
INSERT INTO user
(user_id, firstName, lastName, email, phone_number, password)
VALUES
(1, 'Rahul', 'Sharma', 'rahul@gmail.com', '9876543210', 'pass123'),
(2, 'Amit', 'Verma', 'amit@gmail.com', '9876543211', 'pass456'),
(3, 'Priya', 'Singh', 'priya@gmail.com', '9876543212', 'pass789'),
(4, 'Neha', 'Patel', 'neha@gmail.com', '9876543213', 'pass101'),
(5, 'Rohit', 'Kumar', 'rohit@gmail.com', '9876543214', 'pass202');
```

**User Table Data**

| user_id | firstName | lastName | email | phone_number |
|---:|---|---|---|---|
| 1 | Rahul | Sharma | rahul@gmail.com | 9876543210 |
| 2 | Amit | Verma | amit@gmail.com | 9876543211 |
| 3 | Priya | Singh | priya@gmail.com | 9876543212 |
| 4 | Neha | Patel | neha@gmail.com | 9876543213 |
| 5 | Rohit | Kumar | rohit@gmail.com | 9876543214 |

#### 3.1.3 Insert Orders Data

```sql
INSERT INTO orders
(order_id, user_id, order_date, total_amount, status)
VALUES
(1, 1, '2026-01-10', 1700, 'Delivered'),
(2, 2, '2026-01-12', 2000, 'Pending'),
(3, 1, '2026-01-15', 3000, 'Shipped'),
(4, 3, '2026-01-18', 1500, 'Delivered'),
(5, 4, '2026-01-20', 2500, 'Cancelled'),
(6, 5, '2026-01-22', 3500, 'Delivered');
```

**Orders Table Data**

| order_id | user_id | order_date | total_amount | status |
|---:|---:|---|---:|---|
| 1 | 1 | 2026-01-10 | 1700 | Delivered |
| 2 | 2 | 2026-01-12 | 2000 | Pending |
| 3 | 1 | 2026-01-15 | 3000 | Shipped |
| 4 | 3 | 2026-01-18 | 1500 | Delivered |
| 5 | 4 | 2026-01-20 | 2500 | Cancelled |
| 6 | 5 | 2026-01-22 | 3500 | Delivered |

#### 3.1.4 Insert OrderItem Data

```sql
INSERT INTO orderitem
(order_item_id, order_id, product_id, quantity, price)
VALUES
(1, 1, 1, 1, 500),
(2, 1, 2, 1, 1200),
(3, 2, 3, 1, 2000),
(4, 3, 4, 1, 3000),
(5, 4, 5, 1, 1500),
(6, 5, 6, 1, 2500),
(7, 6, 1, 1, 500),
(8, 6, 3, 1, 2000),
(9, 6, 5, 1, 1000),
(10, 2, 1, 1, 500);
```

**OrderItem Table Data**

| order_item_id | order_id | product_id | quantity | price |
|---:|---:|---:|---:|---:|
| 1 | 1 | 1 | 1 | 500 |
| 2 | 1 | 2 | 1 | 1200 |
| 3 | 2 | 3 | 1 | 2000 |
| 4 | 3 | 4 | 1 | 3000 |
| 5 | 4 | 5 | 1 | 1500 |
| 6 | 5 | 6 | 1 | 2500 |
| 7 | 6 | 1 | 1 | 500 |
| 8 | 6 | 3 | 1 | 2000 |
| 9 | 6 | 5 | 1 | 1000 |
| 10 | 2 | 1 | 1 | 500 |

---

### 3.2 Company Database

#### 3.2.1 Insert Department Data

```sql
USE company;

INSERT INTO department (d_id, d_name)
VALUES
(1, 'HR'),
(2, 'IT'),
(3, 'Finance'),
(4, 'Sales'),
(5, 'Marketing');
```

**Department Table Data**

| d_id | d_name |
|---:|---|
| 1 | HR |
| 2 | IT |
| 3 | Finance |
| 4 | Sales |
| 5 | Marketing |

#### 3.2.2 Insert Employee Data

```sql
INSERT INTO employee
(e_id, e_fname, e_lname, e_email, e_phone_no,
 hire_date, salary, commission_pct, d_id)
VALUES
(101, 'Rahul', 'Sharma', 'rahul@company.com', '9876500001', '2023-01-10', 30000, NULL, 1),
(102, 'Amit', 'Verma', 'amit@company.com', '9876500002', '2022-05-15', 45000, 5.00, 2),
(103, 'Priya', 'Singh', 'priya@company.com', '9876500003', '2021-08-20', 50000, NULL, 2),
(104, 'Neha', 'Patel', 'neha@company.com', '9876500004', '2024-02-01', 35000, 3.00, 3),
(105, 'Rohit', 'Kumar', 'rohit@company.com', '9876500005', '2020-11-12', 60000, 8.00, 4),
(106, 'Anjali', 'Mehta', 'anjali@company.com', '9876500006', '2023-06-18', 40000, NULL, 1),
(107, 'Vikas', 'Yadav', 'vikas@company.com', '9876500007', '2022-09-25', 55000, 6.00, 4),
(108, 'Karan', 'Gupta', 'karan@company.com', '9876500008', '2024-04-10', 28000, NULL, 5);
```

**Employee Table Data**

| e_id | e_fname | e_lname | e_email | e_phone_no | hire_date | salary | commission_pct | d_id |
|---:|---|---|---|---|---|---:|---:|---:|
| 101 | Rahul | Sharma | rahul@company.com | 9876500001 | 2023-01-10 | 30000 | NULL | 1 |
| 102 | Amit | Verma | amit@company.com | 9876500002 | 2022-05-15 | 45000 | 5.00 | 2 |
| 103 | Priya | Singh | priya@company.com | 9876500003 | 2021-08-20 | 50000 | NULL | 2 |
| 104 | Neha | Patel | neha@company.com | 9876500004 | 2024-02-01 | 35000 | 3.00 | 3 |
| 105 | Rohit | Kumar | rohit@company.com | 9876500005 | 2020-11-12 | 60000 | 8.00 | 4 |
| 106 | Anjali | Mehta | anjali@company.com | 9876500006 | 2023-06-18 | 40000 | NULL | 1 |
| 107 | Vikas | Yadav | vikas@company.com | 9876500007 | 2022-09-25 | 55000 | 6.00 | 4 |
| 108 | Karan | Gupta | karan@company.com | 9876500008 | 2024-04-10 | 28000 | NULL | 5 |

---

## 4. Check Tables

### 4.1 Check Myntra Database Tables

```sql
USE myntra;
SHOW TABLES;
```

### 4.2 Check Company Database Tables

```sql
USE company;
SHOW TABLES;
```

---

## 5. Display All Table Records

### 5.1 Myntra Database

```sql
USE myntra;

SELECT * FROM user;
SELECT * FROM product;
SELECT * FROM orders;
SELECT * FROM orderitem;
```

### 5.2 Company Database

```sql
USE company;

SELECT * FROM department;
SELECT * FROM employee;
```