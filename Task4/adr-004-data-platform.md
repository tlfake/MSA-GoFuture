# ADR: data/ML/BI платформа GoFuture

## Название задачи

Проектирование пайплайна данных из микросервисов GoFuture с интеграцией в ML-платформу и BI-инструменты.

## Автор

Артём, итоговый проект по микросервисной архитектуре.

## Дата

2026-05-17

## Функциональные требования

| № | Действующие лица или системы | Use Case | Описание |
| :-: | :- | :- | :- |
| 1 | Доменные микросервисы | Публикация событий | Booking, Driver, Pricing, Payments, Geography и Fraud публикуют доменные события в Kafka. |
| 2 | Data Platform | Сбор данных | Платформа принимает события Kafka, CDC из сервисных БД и внешние справочники. |
| 3 | Flink / Kafka Streams | Realtime processing | Потоковые job строят признаки спроса, предложения, горячих зон и fraud features. |
| 4 | Spark | Batch processing | Batch job выполняют backfill, обучение моделей и тяжёлые исторические агрегации. |
| 5 | ML Platform | Обучение и деплой моделей | ML-пайплайны обучают модели dynamic pricing, demand forecast и fraud detection. |
| 6 | Pricing и Fraud Services | Online inference | Сервисы получают онлайн-признаки и вызывают model serving. |
| 7 | DataLens и аналитики | BI | Бизнес-команды смотрят витрины в ClickHouse через DataLens. |
| 8 | Data Governance | Контроль качества | Качество, lineage, ownership и схемы проверяются до попадания данных в production-витрины. |

## Нефункциональные требования

| № | Требование |
| :-: | :- |
| 1 | Realtime-признаки для pricing/fraud должны обновляться с задержкой до минут. |
| 2 | BI-витрины должны иметь понятные SLA freshness и completeness. |
| 3 | Пайплайн должен поддерживать replay событий и backfill исторических данных. |
| 4 | PII должна маскироваться или токенизироваться до глобальных аналитических слоёв. |
| 5 | Каждая витрина и feature set должны иметь владельца, описание, lineage и data quality checks. |
| 6 | ML-модели должны версионироваться, проходить offline/online validation и иметь rollback. |

## Решение

Выбираем layered data platform:

- Bronze: сырые события Kafka и CDC, записанные в object storage без потери исходного контракта.
- Silver: очищенные, нормализованные и дедуплицированные таблицы с data quality checks.
- Gold: бизнес-витрины, агрегаты и feature sets для BI и ML.

Flink обрабатывает realtime-потоки для pricing signals, driver utilization, hot zones и fraud features. Spark используется для batch backfill, обучения моделей и тяжёлых исторических агрегаций. ClickHouse остаётся основным хранилищем BI-витрин, DataLens — BI-инструментом. Для ML добавляем Feature Store, Model Registry и Model Serving.

C4-диаграмма пайплайна: [data-platform-c4.puml](./data-platform-c4.puml).

Механизмы качества данных: [data-quality.md](./data-quality.md).

## Почему такой подход подходит

- Kafka и outbox из Task2 дают единый поток доменных событий.
- Flink закрывает near-real-time сценарии dynamic pricing и fraud.
- Spark удобен для исторических перерасчётов и обучения ML-моделей.
- ClickHouse уже есть в ландшафте компании и подходит для аналитических витрин.
- Feature Store снижает расхождение между training и serving.
- Data quality gates защищают BI и ML от тихих поломок данных.

## Альтернативы

| Альтернатива | Плюсы | Минусы |
| :- | :- | :- |
| Только ClickHouse без data lake | Быстрее старт для BI. | Сложнее replay/backfill, хранение сырых событий и ML training datasets. |
| Только batch-пайплайны | Проще эксплуатация. | Не подходит для realtime pricing, hot zones и fraud detection. |
| Отдельные витрины в каждом сервисе | Автономия команд. | Дублирование логики, разные определения метрик, сложно строить ML. |
| Полностью managed black-box ML-платформа | Меньше поддержки инфраструктуры. | Риск vendor lock-in и сложнее контролировать data residency. |

## Недостатки, ограничения, риски

- Data platform добавляет новые компоненты и эксплуатационную сложность.
- Без строгого ownership витрины быстро превратятся в набор конфликтующих метрик.
- Realtime features требуют контроля lag, backpressure и watermark.
- ML-модели могут деградировать из-за data drift и concept drift.
- PII в сырых событиях нужно блокировать контрактами и DLP, иначе растёт compliance-риск.

## Последствия

GoFuture получает общий data backbone для BI, ML и realtime-решений. Pricing, Fraud и Analytics перестают строить разрозненные пайплайны, а качество данных становится частью production-процесса: schema checks, validation, lineage, ownership и мониторинг.

