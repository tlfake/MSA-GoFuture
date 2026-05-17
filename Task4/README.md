# Task4. Проектируем платформу данных для ML и BI

## Контекст

GoFuture нужна единая платформа данных для динамического ценообразования, прогнозирования спроса, fraud detection, операционной аналитики и BI. Источники данных — доменные микросервисы, Kafka-события, CDC из сервисных БД и внешние справочники.

## Артефакты

- [ADR: data/ML/BI платформа GoFuture](./adr-004-data-platform.md)
- [C4 диаграмма пайплайна данных](./data-platform-c4.puml)
- [Механизмы качества данных](./data-quality.md)

## Ключевые решения

- Основной поток событий: Kafka topics из Task2.
- Stream processing: Flink для realtime-признаков, спроса/предложения и fraud features.
- Batch processing: Spark для backfill, обучения моделей и тяжёлых агрегаций.
- Хранилища: object storage/data lake для bronze/silver/gold, ClickHouse для BI, Feature Store для online/offline признаков.
- ML: training pipelines, model registry, model serving для Pricing и Fraud.
- Data quality: schema contracts, validation gates, freshness/completeness checks, lineage, data catalog, мониторинг качества.

