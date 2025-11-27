# Домашнее задание к занятию "`SQL. Часть 1`" - `Сафронов Алексей`

---


### Задание 1

```sql

SELECT DISTINCT district
FROM sakila.address 
WHERE district LIKE 'K%a' AND district NOT LIKE '% %'
ORDER BY district;

```

district |
---------+
Kaduna   |
Kalmykia |
Kanagawa |
Karnataka|
Kerala   |
Kitaa    |
Kütahya  |


---

### Задание 2

```sql

SELECT DATE(payment_date) as date_only, amount 
FROM payment
WHERE DATE(payment_date) BETWEEN '2005-06-15' AND '2005-06-18'
AND amount > 10;

```

date_only |amount|
----------+------+
2005-06-15| 10.99|
2005-06-17| 10.99|
2005-06-17| 11.99|
2005-06-18| 10.99|
2005-06-16| 10.99|
2005-06-15| 10.99|
2005-06-17| 10.99|


---


### Задание 3

```sql

SELECT * 
FROM rental 
ORDER BY rental_date DESC 
LIMIT 5;

```

rental_id|rental_date        |inventory_id|customer_id|return_date|staff_id|last_update        |
---------+-------------------+------------+-----------+-----------+--------+-------------------+
    11739|2006-02-14 15:16:03|        4568|        373|           |       2|2006-02-15 21:30:53|
    14616|2006-02-14 15:16:03|        4537|        532|           |       1|2006-02-15 21:30:53|
    11676|2006-02-14 15:16:03|        4496|        216|           |       2|2006-02-15 21:30:53|
    15966|2006-02-14 15:16:03|        4472|        374|           |       1|2006-02-15 21:30:53|
    13486|2006-02-14 15:16:03|        4460|        274|           |       1|2006-02-15 21:30:53|


---


### Задание 4

```sql

SELECT 
    REPLACE(LOWER(first_name), 'll', 'pp') AS first_name,
    LOWER(last_name) AS last_name
FROM customer 
WHERE active = 1 
    AND (first_name = 'Kelly' OR first_name = 'Willie');

```

first_name|last_name|
----------+---------+
keppy     |torres   |
wippie    |howell   |
wippie    |markham  |
keppy     |knott    |


---


### Задание 5

```sql

SELECT 
    SUBSTRING(email, 1, LOCATE('@', email) - 1) AS email_name,
    SUBSTRING(email, LOCATE('@', email) + 1) AS email_domain
FROM customer;

```

email_name        |email_domain      |
------------------+------------------+
MARY.SMITH        |sakilacustomer.org|
PATRICIA.JOHNSON  |sakilacustomer.org|
LINDA.WILLIAMS    |sakilacustomer.org|
BARBARA.JONES     |sakilacustomer.org|
ELIZABETH.BROWN   |sakilacustomer.org|
JENNIFER.DAVIS    |sakilacustomer.org|
MARIA.MILLER      |sakilacustomer.org|
SUSAN.WILSON      |sakilacustomer.org|
MARGARET.MOORE    |sakilacustomer.org|
DOROTHY.TAYLOR    |sakilacustomer.org|
LISA.ANDERSON     |sakilacustomer.org|
NANCY.THOMAS      |sakilacustomer.org|
KAREN.JACKSON     |sakilacustomer.org|
BETTY.WHITE       |sakilacustomer.org|


---

### Задание 5

```sql

SELECT 
    CONCAT(
        UPPER(SUBSTRING(SUBSTRING(email, 1, LOCATE('@', email) - 1), 1, 1)),
        LOWER(SUBSTRING(SUBSTRING(email, 1, LOCATE('@', email) - 1), 2))
    ) AS email_name,
    CONCAT(
        UPPER(SUBSTRING(SUBSTRING(email, LOCATE('@', email) + 1), 1, 1)),
        LOWER(SUBSTRING(SUBSTRING(email, LOCATE('@', email) + 1), 2))
    ) AS email_domain
FROM customer;

```

email_name        |email_domain      |
------------------+------------------+
Mary.smith        |Sakilacustomer.org|
Patricia.johnson  |Sakilacustomer.org|
Linda.williams    |Sakilacustomer.org|
Barbara.jones     |Sakilacustomer.org|
Elizabeth.brown   |Sakilacustomer.org|
Jennifer.davis    |Sakilacustomer.org|
Maria.miller      |Sakilacustomer.org|
Susan.wilson      |Sakilacustomer.org|
Margaret.moore    |Sakilacustomer.org|
Dorothy.taylor    |Sakilacustomer.org|
Lisa.anderson     |Sakilacustomer.org|
Nancy.thomas      |Sakilacustomer.org|
Karen.jackson     |Sakilacustomer.org|
Betty.white       |Sakilacustomer.org|