## 1. Простые выборки

### 10 самых дорогих фильмов
```
SELECT film_id, title, length, rating, rental_rate
FROM film
ORDER BY rental_rate DESC, title ASC
LIMIT 10;
```
![](1.png)

### Фильмы с рейтингом R длинее 120 минут
```
SELECT film_id, title, length, rating
FROM film
WHERE rating = 'R' AND length > 120
ORDER BY length DESC;
```
![](2.png)
![](3.png)


### Две сортировки
```
SELECT film_id, title, rating, length
FROM film
ORDER BY rating, length DESC;
```
![](4.png)

## 2. Фильтры

### BETWEEN
```
SELECT film_id, title, length
FROM film
WHERE length BETWEEN 115 AND 120
ORDER BY length DESC, title;
```
![](5.png)

### IN
```
SELECT film_id, title, rating
FROM film
WHERE rating IN ('R', 'G');
```
![](6.png)

### LIKE/ILIKE
```
SELECT film_id, title FROM film WHERE title LIKE '%god%';
```
```
SELECT film_id, title FROM film WHERE title LIKE '%GOD%';
```
```
SELECT film_id, title FROM film WHERE title ILIKE '%god%';
```
![](7.png)

### NULL

```
SELECT staff_id, first_name, last_name FROM staff WHERE picture = NULL;
```
```
SELECT staff_id, first_name, last_name FROM staff WHERE picture IS NULL;
```
![](8.png)
Под условие x = NULL никакие строки не подойдут, т.к оно всегда возвращает NULL, а WHERE включает только те строки для которых условие вернуло TRUE

## Сортировка

```
SELECT * FROM rental WHERE customer_id = 267 ORDER BY return_date;
```
![](9.png)
```
SELECT * FROM rental WHERE customer_id = 267 ORDER BY return_date DESC;
```
![](10.png)
```
SELECT * FROM rental WHERE customer_id = 267 ORDER BY return_date NULLS LAST;
```
![](11.png)
```
SELECT * FROM rental WHERE customer_id = 267 ORDER BY return_date DESC NULLS LAST
```
![](12.png)
По умолчанию для ASC применяется NULLS LAST, для DESC - NULLS FIRST (т.е по умолчанию NULL больше любого значения)

## OFFSET/LIMIT

### OFFSET = 0
```
SELECT * FROM payment OFFSET 0 LIMIT 10;
```
![](13.png)

### OFFSET = 15000
```
SELECT * FROM payment OFFSET 15000 LIMIT 10;
```
![](14.png)
Для вывода записей после смещения OFFSET бд все равно необходимо загрузить эти записи и отбросить их в памяти, поэтому с увеличением OFFSET будет расти время выполнения запроса

## COUNT DISTINCT
```
SELECT COUNT(DISTINCT rating) FROM film;
```
![](15.png)
```
SELECT COUNT(DISTINCT language_id) FROM film;
```
![](16.png)
```
SELECT COUNT(DISTINCT city_id) FROM address;
```
![](17.png)
