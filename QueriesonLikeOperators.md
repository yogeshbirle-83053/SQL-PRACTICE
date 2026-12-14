# SQL Practice – LIKE Operators

## 1. LIKE Operator Queries

### Q1. Display the details of the users whose first name starts with S.

```sql
SELECT *
FROM user
WHERE firstName LIKE 'R%';
```

### Q2. Display the details of the users whose first name ends with a.

```sql
SELECT *
FROM user
WHERE firstName LIKE '%a';
```

### Q3. Display the details of the users whose last name contains ing.

```sql
SELECT *
FROM user
WHERE lastName LIKE '%ing%';
```

### Q4. Display the details of the users whose last name has e as the second character.

```sql
SELECT *
FROM user
WHERE lastName LIKE '_e%';
```

### Q5. Display the first names of the users whose first name has exactly four characters.

```sql
SELECT firstName
FROM user
WHERE firstName LIKE '____';
```

### Q6. Display the first names of the users whose first name has exactly five characters.

```sql
SELECT firstName
FROM user
WHERE firstName LIKE '_____';
```

### Q7. Display the details of the users whose email ends with yahoo.com.

```sql
SELECT *
FROM user
WHERE email LIKE '%yahoo.com';
```

### Q8. Display the details of the users whose email starts with r.

```sql
SELECT *
FROM user
WHERE email LIKE 'r%';
```

### Q9. Display the details of the users whose first name does not start with R.

```sql
SELECT *
FROM user
WHERE firstName NOT LIKE 'R%';
```

### Q10. Display the details of the users whose last name starts with S and ends with h.

```sql
SELECT *
FROM user
WHERE lastName LIKE 'S%h';
```

### Q11. Display the details of the users whose phone number starts with +91.

```sql
SELECT *
FROM user
WHERE phone_number LIKE '+91%';
```

### Q12. Display the details of the users whose first name has a as the second character.

```sql
SELECT *
FROM user
WHERE firstName LIKE '_a%';
```

### Q13. Display the user ID and email of the users whose email contains gamil.

```sql
SELECT user_id, email
FROM user
WHERE email LIKE '%gamil%';
```

### Q14. Display the details of the products whose name starts with Printed.

```sql
SELECT *
FROM product
WHERE name LIKE 'printed%';
```

### Q15. Display the name and description of the products whose description contains leather.

```sql
SELECT name, description
FROM product
WHERE description LIKE '%leather%';
```

### Q16. Display the names of the products whose name ends with s.

```sql
SELECT name
FROM product
WHERE name LIKE '%s';
```

### Q17. Display the details of the products whose name contains Bag.

```sql
SELECT *
FROM product
WHERE name LIKE '%Bag%';
```

### Q18. Display the name and description of the products whose name starts with S and description contains fit.

```sql
SELECT name, description
FROM product
WHERE name LIKE 'S%'
AND description LIKE '%fit%';
```

### Q19. Display the unique brand names which have exactly four characters.

```sql
SELECT DISTINCT brand
FROM product
WHERE brand LIKE '____';
```

### Q20. Display the name and price of the products whose name contains T-shirt and price is greater than 1000.

```sql
SELECT name, price
FROM product
WHERE name LIKE '%T-shirt%'
AND price > 1000;
```