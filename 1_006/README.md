## Создание и наполнение таблицы big (5млн значений)
```
CREATE TEMP TABLE words (word TEXT);
```
```
COPY words (word) FROM '/usr/share/dict/words' (FORMAT TEXT)
WHERE length(word) > 5 AND word ~ '^[a-zA-Z]+$';
```
```
CREATE TABLE big (
    id BIGINT,
    user_id INTEGER,
    status TEXT,
    name TEXT,
    amount NUMERIC(12,2),
    created_at TIMESTAMPTZ
);
```
```
WITH w AS (
    SELECT array_agg(initcap(word)) AS words, count(*) AS n FROM words
)
INSERT INTO big (id, user_id, status, name, amount, created_at)
SELECT
    t.id AS id,
    floor(1 + random() * 100000) AS user_id,
    CASE
        WHEN sr < 0.3 THEN 'pending'
        WHEN sr < 0.5 THEN 'processing'
        WHEN sr < 0.9 THEN 'completed'
        ELSE 'cancelled'
    END AS status,
    (
        w.words[1 + floor(random() * w.n)::int]
        || ' ' ||
        w.words[1 + floor(random() * w.n)::int]
    ) AS name,
    round(greatest(5, random_normal(100, 30))::numeric, 2) AS amount,
    TIMESTAMPTZ '2026-01-01 00:00:00+03' + random() * INTERVAL '365 days' AS created_at
FROM (
    SELECT id, random() as sr
    FROM generate_series(1, 5000000) AS id
) t CROSS JOIN w;
```
![](big-insert.png)  
```
ALTER TABLE big ADD PRIMARY KEY (id);
```
```
ANALYZE big;
```

## Пагинация через OFFSET

### Замеры OFFSET = 0, 10000, 100000

```
EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM big
OFFSET 0 LIMIT 20;
```
![](plan-offset-0.png)  

```
EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM big
OFFSET 10000 LIMIT 20;
```
![](plan-offset-10000.png)  

```
EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM big
OFFSET 100000 LIMIT 20;
```
![](plan-offset-100000.png)  

По мере увеличения OFFSET растет время выполнения запроса, поскольку увеличивается количество данных, которые необходимо считать из таблицы (видно по росту количества читаемых буферов)

## Аномалии OFFSET пагинации

### Дублирование записей

```
SELECT * FROM big ORDER BY created_at ASC OFFSET 0 LIMIT 10;
```
![](offset-duplicate-1.png)  

```
INSERT INTO big (id, user_id, status, name, amount, created_at)
VALUES (10000000, 1000000, 'pending', 'X Y', '12.34', '2025-12-10 13:00:00+03');
```
![](offset-duplicate-insert.png)  

```
SELECT * FROM big ORDER BY created_at ASC OFFSET 10 LIMIT 10;
```
![](offset-duplicate-2.png)  
Вставка новой записи сдвигает записи на последующих страницах на одну вперед. Пользователь на первой странице видит запись с id=1904240, и если в этот момент будет добавлена запись на первую страницу, то пользователь, перейдя на вторую страницу, снова увидит запись с id=1904240, т.к она сместилась на вторую страницу (дублирование)

### Пропуск записей

```
SELECT * FROM big ORDER BY created_at ASC OFFSET 0 LIMIT 10;
```
![](offset-skip-1.png)  

```
DELETE FROM big WHERE id = 10000000;
```
![](offset-skip-delete.png)  

```
SELECT * FROM big ORDER BY created_at ASC OFFSET 10 LIMIT 10;
```
![](offset-skip-2.png)  
Удаление записи сдвигает записи на последующих страницах на одну в начало. Пользователь на первой странице не видит запись с id=1904240, т.к она должна быть на второй странице, и если в этот момент будет удалена запись на первой странице, то пользователь, перейдя на вторую страницу, также не увидит запись с id=1904240, т.к она сместилась на первую страницу (пропуск)

## Keyset пагинация

### Индекс
```
CREATE INDEX idx_big_created_at_id ON big (created_at, id);
```
![](keyset-index.png)  

### Замеры OFFSET = 0, 10000, 100000
```
EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM big
WHERE (created_at, id) > ('2025-12-31 00:00:00+03', 0)
ORDER BY created_at, id LIMIT 20;
```
![](keyset-offset-0.png)

```
EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM big
WHERE (created_at, id) > ('2026-01-01 17:32:42+03', 953925)
ORDER BY created_at, id LIMIT 20;
```
![](keyset-offset-10000.png)

```
EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM big
WHERE (created_at, id) > ('2026-03-15 00:49:25+03', 4776829)
ORDER BY created_at, id LIMIT 20;
```
![](keyset-offset-1000000.png)  
При keyset пагинации время запроса не зависит от отступа от начала таблицы, т.к по индексу сразу возможно перейти к нужным записям без необходимости читать таблицу с самого начала

### Устойчивость к вставке

```
SELECT * FROM big
WHERE (created_at, id) > ('2025-12-31 00:00:00+03', 0)
ORDER BY created_at, id LIMIT 20;
```
![](keyset-insert-1.png)  

```
INSERT INTO big (id, user_id, status, name, amount, created_at)
VALUES (10000000, 1000000, 'pending', 'X Y', '12.34', '2025-12-10 13:00:00+03');
```
![](keyset-insert-2.png)  

```
SELECT * FROM big
WHERE (created_at, id) > ('2026-01-01 00:02:06.209021+03', 3525030)
ORDER BY created_at, id LIMIT 20;
```
![](keyset-insert-3.png)  
После вставки записи перед первой страницой, дублирование не происходит, т.к чтение второй страницы начинается строго после последней записи первой страницы

### Устойчивость к удалению

```
SELECT * FROM big
WHERE (created_at, id) > ('2025-12-31 00:00:00+03', 0)
ORDER BY created_at, id LIMIT 20;
```
![](keyset-delete-1.png)  

```
DELETE FROM big WHERE id = 10000000;
```
![](keyset-delete-2.png)  

```
SELECT * FROM big
WHERE (created_at, id) > ('2026-01-01 00:02:04.770866+03', 4305836)
ORDER BY created_at, id LIMIT 20;
```
![](keyset-delete-3.png)  
После удаления записи на первой странице, пропуск записи на следующей странице не происходит, т.к чтение второй страницы начинается строго после последней записи первой страницы

## Ограничения keyset

- нет возможности перейти на произвольную страницу N, поскольку неизвестно какая запись была последней на предыдущей странице
- в условии и сортировке нужна уникальная колонка чтобы не потерять записи, у которых совпадает неуникальная колонка (например, имеют один created_at)
- работает эффективно только для прямого и обратного порядка индекса, при сортировке и поиску в отличном порядке нужен свой индекс

### Основные применения

Offset:
- таблицы небольшим количеством данных
- страницы с произвольным переходом

Keyset:
- "бесконечные" ленты записей
- API с пакетной обработкой
- объемные таблицы
