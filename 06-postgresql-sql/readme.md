# Практическая работа № 6. PostgreSQL, SQL и связанные таблицы

Курс «Бэкенд-разработка на языке Go».

## Окружение

- Операционная система: Windows 10
- Версия Go: go1.27.2 windows/amd64
- Редактор: visual studio code
- Docker Desktop: Docker version 29.9.3

## Выполнено

- Была реализована база данных в контейнере
- Были выполнены все готовые SQL запросы
- Были реализованы 4 собственных SQL запроса

## Запуск программы

Готовые SQL запросы запускаются коммандами
```text
docker compose exec -T db psql -X -v ON_ERROR_STOP=1 -U student -d tasks_lab -f /work/sql/01_schema.sql
docker compose exec -T db psql -X -v ON_ERROR_STOP=1 -U student -d tasks_lab -f /work/sql/02_seed.sql
docker compose exec -T db psql -X -v ON_ERROR_STOP=1 -U student -d tasks_lab -f /work/sql/03_select.sql
docker compose exec -T db psql -X -v ON_ERROR_STOP=1 -U student -d tasks_lab -f /work/sql/04_mutations.sql
docker compose exec -T db psql -X -v ON_ERROR_STOP=1 -U student -d tasks_lab -f /work/sql/05_verify.sql
docker compose exec -T db psql -X -v ON_ERROR_STOP=1 -U student -d tasks_lab -f /work/sql/06_assert_constraints.sql
```

Написанные SQL запросы запускаются соответственно
```text
docker compose exec -T db psql -X -v ON_ERROR_STOP=1 -U student -d tasks_lab -f my_sql/1_task.sql
docker compose exec -T db psql -X -v ON_ERROR_STOP=1 -U student -d tasks_lab -f my_sql/2_task.sql
docker compose exec -T db psql -X -v ON_ERROR_STOP=1 -U student -d tasks_lab -f my_sql/3_task.sql
docker compose exec -T db psql -X -v ON_ERROR_STOP=1 -U student -d tasks_lab -f my_sql/4_task.sql
```

## Проверочный сценарий

| № | Действие | Ожидаемый результат |
|---:|---|---|
| 1 | Посмотреть таблицы через `\dt` | `projects`, `tasks` |
| 2 | `SELECT COUNT(*) FROM projects` после seed | 2 |
| 3 | `SELECT COUNT(*) FROM tasks` после seed | 4 |
| 4 | Выбрать новые задачи с приоритетом ≥ 2 | «Написать API» (3), «Изучить Go» (2) |
| 5 | Объединить `tasks` и `projects` | У каждой задачи корректное название проекта |
| 6 | Выполнить `04_mutations.sql` | 2 проекта и 4 задачи, нет «Временной задачи» |
| 7 | `05_verify.sql` | Сообщение `NOTICE: OK` |
| 8 | Вставить задачу с `project_id=999999` | Ошибка внешнего ключа, строка не создана |
| 9 | Вставить приоритет 9 | Ошибка `CHECK`, строка не создана |
| 10 | Удалить проект с задачами | Ошибка `RESTRICT`, данные на месте |

## Сценарии

1
```text
tasks_lab-# \dt
          List of relations
 Schema |   Name   | Type  |  Owner  
--------+----------+-------+---------
 public | projects | table | student
 public | tasks    | table | student
(2 rows)
```

2
```text
tasks_lab=# SELECT COUNT(*) FROM projects;
 count 
-------
     2
(1 row)
```

3
```text
tasks_lab=# SELECT COUNT(*) FROM tasks;
 count 
-------
     4
(1 row)
```

4
```text
tasks_lab=# SELECT title FROM tasks WHERE priority >= 2 and status ='new';
    title     
--------------
 Написать API
 Изучить Go
(2 rows)
```

5
```text
tasks_lab=# select t.title, p.name from tasks as t
join projects as p on p.id = t.project_id; 
       title       |       name       
-------------------+------------------
 Временная задача  | Учебный бэкенд
 Написать API      | Учебный бэкенд
 Изучить Go        | Учебный бэкенд
 Настроить Flutter | Мобильный клиент
(4 rows)
```

6
```text
PS C:\Users\Skep\Documents\GoProjects\06-postgresql-sql> docker compose exec -T db psql -X -v ON_ERROR_STOP=1 -U student -d tasks_lab -f /work/sql/04_mutations.sql
BEGIN
 id | project_id |       title        | status | priority 
----+------------+--------------------+--------+----------
  5 |          2 | Протестировать API | new    |        1
(1 row)

INSERT 0 1
 id |   title    | status 
----+------------+--------
  3 | Изучить Go | done
(1 row)

UPDATE 1
 id |    title     | priority 
----+--------------+----------
  2 | Написать API |        2
(1 row)

UPDATE 1
 id |      title       
----+------------------
  1 | Временная задача
(1 row)

DELETE 1
COMMIT
 id |       title        |   project_name   | status | priority 
----+--------------------+------------------+--------+----------
  2 | Написать API       | Учебный бэкенд   | new    |        2
  3 | Изучить Go         | Учебный бэкенд   | done   |        2
  4 | Настроить Flutter  | Мобильный клиент | done   |        2
  5 | Протестировать API | Мобильный клиент | new    |        1
(4 rows)
```

7
```text
PS C:\Users\Skep\Documents\GoProjects\06-postgresql-sql> docker compose exec -T db psql -X -v ON_ERROR_STOP=1 -U student -d tasks_lab -f /work/sql/05_verify.sql
psql:/work/sql/05_verify.sql:33: NOTICE:  OK: 2 проекта, 4 задачи, JOIN, INSERT, UPDATE, DELETE
DO
```

8
```text
tasks_lab=# insert into tasks (title, priority, project_id) values ('Неправильная задача',3, 999999);
ERROR:  insert or update on table "tasks" violates foreign key constraint "tasks_project_id_fkey"
DETAIL:  Key (project_id)=(999999) is not present in table "projects".
```

9
```text
tasks_lab=# insert into tasks (title, priority, project_id) values ('Неправильный приоритет', 9, 2);
ERROR:  new row for relation "tasks" violates check constraint "tasks_priority_check"
```

10
```text
tasks_lab=# DELETE FROM projects WHERE name = 'Учебный бэкенд';
ERROR:  update or delete on table "projects" violates foreign key constraint "tasks_project_id_fkey" on table "tasks"
```

