# Fuel Financial Card Analytics Platform (fuel-fin-card)

Аналитическая платформа для обработки транзакций топливных карт на стеке: **dbt Core, Snowflake, Apache Airflow, Astronomer-Cosmos**.
Цель — развернуть репликацию данных, ETL-конвейер, слой моделирования и витрины для аналитики расходов, аномалий и поведенческих паттернов клиентов.


## Архитектура 
- **Вход:** операционные БД, API, файлы.
- **Хранилище:** Snowflake (raw → staging → marts).
- **Трансформации:** dbt Core.
- **Оркестрация:** Airflow DAGs, собранные в Astronomer-Cosmos.
- **Выход:** витрины для BI/ML.