```
CREATE ROLE app_user LOGIN PASSWORD 'app123';
```
LOGIN - под ролью возможно подключиться к бд

```
CREATE DATABASE app_db OWNER app_user;
```
![](app_user.png)

```
CREATE DATABASE app_db2 OWNER postgres; 
```
![](app_db2.png)

Пользователь app_user может подключиться к app_db2, но прав создание/чтение объектов в ней не имеет. Подключение возможно, поскольку все роли неявно входят в роль PUBLIC, которая имеет привилегию CONNECT
![](err-1.png)

Также на схему public новый пользователь автоматически получает привилегию USAGE, т.к она назначена PUBLIC
![](public.png)
