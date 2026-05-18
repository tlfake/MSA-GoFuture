# Task2. Проектируем Event-Driven архитектуру

## Контекст

Для 500 тысяч конкурентных поездок, динамического ценообразования и realtime-аналитики GoFuture нужна событийная платформа. Синхронные REST-вызовы остаются для пользовательских команд и коротких запросов, но доменные изменения публикуются как события и обрабатываются независимыми потребителями.

## Артефакты

- [ADR: событийная платформа GoFuture](./adr-002-event-driven-platform.md)
- [C2 диаграмма событийной платформы](./event-platform-c2.puml)
- [Модель событий, Kafka-топики и Saga](./topics-and-saga.md)
- [Подход к мониторингу и список метрик](./monitoring.md)

## Ключевые решения

- Основной event backbone: Apache Kafka / Yandex Managed Service for Kafka в каждом регионе развёртывания.
- Партиционирование: `region_id + aggregate_id`, чтобы локализовать нагрузку и сохранять порядок событий внутри бизнес-агрегата.
- Контракты: Protobuf/Avro + Schema Registry, совместимость минимум backward-compatible.
- Надёжная публикация: transactional outbox в доменных БД + Debezium/Kafka Connect.
- Обработка realtime-потоков: Flink или Kafka Streams для pricing signals, driver allocation signals, fraud features и аналитических агрегатов.
- Saga: оркестрируемая Saga в Booking Service для создания и подтверждения поездки.
- Мониторинг: Prometheus, Grafana, Alertmanager, Kafka/JMX Exporter, Burrow или Consumer Lag Exporter, Loki, Tempo/Jaeger, OpenTelemetry Collector.

