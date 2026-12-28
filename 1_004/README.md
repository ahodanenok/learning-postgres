## Импортировать датасет pagila
`git clone https://github.com/devrimgunduz/pagila`  
`git checkout pagila-0.11.0`  
`sudo -u postgres psql`  
`create database pagila;`  
`sudo -u postgres psql -d pagila -f pagila-schema.sql`  
`sudo -u postgres psql -d pagila -f pagila-data.sql`  

### Таблицы
![](tables.png)

### Занимаемое место на диске
```
select tablename, pg_size_pretty(pg_total_relation_size(tablename::regclass))
from pg_tables
where schemaname = 'public'
order by pg_total_relation_size(tablename::regclass) desc;
```
![](space.png)

### Количество данных в таблицах film, rental, payment
```
select 'film' as table_name, (select count(*) from film) as row_count
union
select 'rental', (select count(*) from rental)
union
select 'payment', (select count(*) from payment);
```
![](count.png)

### Схема основных таблиц бд
```mermaid
erDiagram
  rental ||--o{ payment : incurs
  rental }o..|| inventory : on
  staff ||..o{ payment : receives
  staff ||..o{ rental : arranges
  staff }o--|| store : works_at
  customer ||--o{ rental : has
  customer }o..|| store : registers_at
  customer ||--o{ payment : pays
  inventory }o--|| film : of
  inventory }o--|| store : at
```
