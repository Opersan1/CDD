# Тёплый ряд — БД магазина верхней одежды

Проект по ПМ.11 · Вельмакин Даниил Алексеевич

Реляционная база данных на SQLite для магазина верхней одежды. Реализован уровень данных: схема (3НФ), представления для витрины и триггеры складского учёта. UI и ролевая авторизация — на стороне клиента.

## Состав проекта

- `tepliy.db` — рабочая БД с данными.
- `database.sql` — дамп схемы и данных для развёртывания с нуля.
- `ВельмакинДА.bak` — резервная копия (SQLite Online Backup API).
- `images/` — фото товаров + заглушка `picture.png`.
- ER-диаграмма и протокол проверки восстановления.

## Запуск и проверка

1. Распакуй архив в одну директорию (не отрывай `images/` от файла БД).
2. Открой `tepliy.db` в **DB Browser for SQLite** (требуется SQLite 3.37+ из-за `STRICT`-таблиц).
3. Выполни проверочные запросы:

```sql
PRAGMA foreign_keys = ON;

-- Актуальный каталог
SELECT * FROM catalog WHERE available > 0 AND price_rub IS NOT NULL ORDER BY name, size;

-- Заказы и их состав
SELECT * FROM order_list ORDER BY order_date DESC;
SELECT * FROM order_details WHERE order_id = 1001;
