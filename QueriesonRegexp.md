# SQL Practice – REGEXP Operator

## 1. Myntra Database

```sql
USE myntra;
```


### 1.1 First Name Starts With S

```sql
SELECT *
FROM `user`
WHERE firstName REGEXP '^S';
```

### 1.2 First Name Starts With A

```sql
SELECT *
FROM `user`
WHERE firstName REGEXP '^[aA][a-zA-Z]{1,}';
```

### 1.3 First Name Starts With a Vowel

```sql
SELECT *
FROM `user`
WHERE firstName REGEXP '^[AEIOUaeiou]';
```

### 1.4 First Name Ends With a Vowel

```sql
SELECT *
FROM `user`
WHERE firstName REGEXP '[AEIOUaeiou]$';
```

### 1.5 First Name Has Exactly Five Letters

```sql
SELECT firstName
FROM `user`
WHERE firstName REGEXP '^[a-zA-Z]{5}$';
```

### 1.6 First Name Has 3 to 5 Letters

```sql
SELECT firstName
FROM `user`
WHERE firstName REGEXP '^[a-zA-Z]{3,5}$';
```

### 1.7 First Name Has At Least 6 Letters

```sql
SELECT firstName
FROM `user`
WHERE firstName REGEXP '^[a-zA-Z]{6,}$';
```

### 1.8 Last Name Starts With R or S

```sql
SELECT *
FROM `user`
WHERE lastName REGEXP '^[RS]';
```

### 1.9 Valid 10-Digit Phone Numbers Starting With 7

```sql
SELECT *
FROM `user`
WHERE phone_number REGEXP '^7[0-9]{9}$';
```

### 1.10 Phone Numbers Starting With +91

```sql
SELECT phone_number
FROM `user`
WHERE phone_number REGEXP '^\\+91';
```

### 1.11 Phone Numbers Containing Only Digits

```sql
SELECT phone_number
FROM `user`
WHERE phone_number REGEXP '^[0-9]+$';
```

### 1.12 Valid Email IDs

```sql
SELECT email
FROM `user`
WHERE email REGEXP '^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\\.[A-Za-z]{2,}$';
```

### 1.13 Email Ends With gmail.com

```sql
SELECT *
FROM `user`
WHERE email REGEXP 'gmail\\.com$';
```

### 1.14 Email Ends With .com

```sql
SELECT *
FROM `user`
WHERE email REGEXP '\\.com$';
```

### 1.15 Email Starts With a Vowel

```sql
SELECT *
FROM `user`
WHERE email REGEXP '^[AEIOUaeiou]';
```

### 1.16 First Name Does Not Start With a Vowel

```sql
SELECT *
FROM `user`
WHERE firstName REGEXP '^[^AEIOUaeiou]';
```

### 1.17 Product Name Has a Vowel as Its Third Letter

```sql
SELECT name
FROM product
WHERE name REGEXP '^..[AEIOUaeiou]';
```

### 1.18 Product Name Does Not Have a Vowel as Its Third Letter

```sql
SELECT name
FROM product
WHERE name REGEXP '^..[^AEIOUaeiou]';
```

### 1.19 Product Names Ending With S

```sql
SELECT name
FROM product
WHERE name REGEXP 's$';
```

### 1.20 Product Names Starting With S or W

```sql
SELECT name
FROM product
WHERE name REGEXP '^[SW]';
```

### 1.21 Unique Brand Names Starting and Ending With a Vowel

```sql
SELECT DISTINCT brand
FROM product
WHERE brand REGEXP '^[AEIOUaeiou].*[AEIOUaeiou]$';
```

---

## 2. Company Database

```sql
USE company;
```

### 2.1 Employee First Name Starts With a Vowel

```sql
SELECT *
FROM employee
WHERE e_fname REGEXP '^[AEIOUaeiou]';
```

### 2.2 Employee Last Name Has At Most 3 Letters

```sql
SELECT *
FROM employee
WHERE e_lname REGEXP '^[a-zA-Z]{1,3}$';
```

### 2.3 Employee First Name Has 4 to 6 Letters

```sql
SELECT *
FROM employee
WHERE e_fname REGEXP '^[a-zA-Z]{4,6}$';
```

### 2.4 Department Names Ending With ing

```sql
SELECT d_name
FROM department
WHERE d_name REGEXP 'ing$';
```

---

## 3. REGEXP Quick Revision

| Pattern | Meaning |
|---|---|
| `^` | Starting of string |
| `$` | Ending of string |
| `.` | Any single character |
| `.*` | Zero or more characters |
| `[ABC]` | A, B, or C |
| `[^ABC]` | Any character except A, B, C |
| `[A-Z]` | Uppercase letters |
| `[a-z]` | Lowercase letters |
| `[0-9]` | Digits from 0 to 9 |
| `{3}` | Exactly 3 characters |
| `{3,5}` | Minimum 3, maximum 5 |
| `{3,}` | At least 3 characters |
| `+` | One or more occurrences |
| `\\.` | Literal dot in a MySQL string |

**Note:** REGEXP is used for pattern matching in MySQL.