# SQL-INTERVIEW-QUESTION-ANSWER

use myntra;

1) Display the product name and price increased by 10%.

    select name,
       price * 1.10 As increased_price
    from product;


2) Display the product ID and price after a discount of 15%.
select product_id,
   price * 1.15 AS increased_price
from product;


-- display all the details of the products whose brand is Nike.

select * from product where brand = 'Nike';
   
   
--    Display the name and brand of the products whose price is less than 1000.
select name,brand
   From product 
Where price < 1000;

-- Display the details of the products whose price is greater than or equal to 2000.
select * from product where price >= 2000;

-- SELECT
-- FROM
-- WHERE
-- GROUP BY
-- HAVING
-- ORDER BY
-- LIMIT;


-- Display the details of the products whose brand is not Puma.
select * from product where brand != 'puma';

-- Display the name and price of the products whose category is Footwear and price is greater than 500.
select name, price 
  from product where 
category = 'Footwear' and price > 500;

-- Display the details of the products whose brand is Levis or Zara.
select * from product where brand = 'Levis' or brand = 'Zara';
select * from product where brand in('Levis','puma');


-- Display the names of the products whose price is between 500 and 1500.
select name
  from product where
price between 500 and 1500;

-- Display the details of the products whose price is not between 1000 and 3000.
select * from product where price NoT BETWEEN 1000 and 3000;


-- Display the details of the products whose brand is Adidas, Nike or Puma using the in operator.
select * from product where brand in ('Adidas', 'Nike', 'Puma'); 



-- Display the name and category of the products whose category is not Clothing and not Footwear using the not in operator.
select name, category from product
   where category not in ('Clothing', 'Footwear');
   
   
	--  Display the unique categories from the product table.
	select distinct category from product;


-- Display the unique brand names of the products in the Clothing category.
select distinct brand from product where category = 'Clothing';

-- Display the name, brand and price (increased by 20%) of the Puma products whose price is greater than 500.
select name,brand,price * 1.20 AS incread_price from product where brand = 'Puma' and price > 500;



-- Display the details of the products whose product ID is between 3 and 8.
select * from product where product_id between 3 and 8;

-- Display the name and brand of the products whose product ID is not between 3 and 8.
select name, brand from product where product_id not between 3 and 8;


-- Display the name and the price reduced by 150 rupees, with the column name “new price”.
select name, price-150 AS 'new price' from product;


-- Display the brand and price of the products whose price is below 600 or category is Electronics.
select brand, price 
from product 
where price < 600 or category = 'Electronics';


-- Display the details of the orders whose status is not null.
select * from orders where status is not null;



-- Display the details of the orders whose status is null.
select * from orders where status is null;


-- Display the details of the orders whose total amount is greater than 2000 and status is not null.
select * from orders where total_amount > 2000 and status is not null;


-- Display the details of the orders whose status is Pending or Shipped.
select * from orders where status = 'pending' or status = 'Shipped';


-- Display the order ID and total amount of the orders whose status is not Delivered.
select order_id , total_amount from orders where status != 'Delivered';


-- Display the details of the orders whose total amount is between 1000 and 3000.
select * from orders where total_amount between 1000 and 3000;



-- Display the first name and email of the users whose last name is Reddy.
select firstName, email from user where lastName = 'Reddy';



-- Display the user ID and first name of the users whose phone number is null.
select user_id, firstName from user where phone_number is null;


-- Display the user ID, first name and last name of the users whose last name is Singh or Gowda.
select user_id, firstName, lastName from user where lastName in ('Singh', 'Gowda');


-- Display the order item ID, order ID and price after a 10% discount of the order items whose quantity is greater than 1.
select order_item_id, order_id, price * 0.9 from orderitem where  quantity > 1

