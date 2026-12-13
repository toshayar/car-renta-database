**Курсовая работа: база данных сети проката автомобилей**  
База PostgreSQL `d.kostenko` хранит данные о филиалах, клиентах, автомобилях, арендах и дополнительных опциях  
**Загрузка базы**  
Нужны работающий сервер PostgreSQL 17 или 18 с расширением `btree_gist` и клиент `psql`. Используйте роль с правами на создание базы и расширения. Из папки проекта выполните в PowerShell:  
```  
psql -X -v ON_ERROR_STOP=1 -h localhost -U postgres -f d.kostenko.sql postgres  
   
```  
**Внимание:** дамп удаляет и пересоздаёт базу `d.kostenko`, если она уже существует. Подставьте имя своей роли вместо `postgres` после `-U`. Если сервер слушает другой порт, добавьте `-p` с его номером  
**Экспорт дампа**  
```  
pg_dump -h localhost -U postgres --no-owner --no-privileges --clean --if-exists --create --encoding=UTF8 -d 'd.kostenko' -f d.kostenko.sql  
   
```  
**Файлы и каталоги**  
- `db/schema.sql` — таблицы, ключи, проверки, связи и индексы  
- `db/seed.sql` — демонстрационные данные  
- `queries/` — десять запросов по уровням сложности  
- `docs/er.mmd` — ER-диаграмма в Mermaid  
- `docs/d.kostenko.pdf` — пояснительная записка  
- `d.kostenko.sql` — полный SQL-дамп с данными  
