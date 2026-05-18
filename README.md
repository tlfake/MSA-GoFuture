# MSA-GoFuture

Итоговый проект по миграции платформы такси GoFuture от Django-монолита к микросервисной архитектуре.

## Готовые артефакты

### Task1. Проектируем домены

- [Описание решения](./Task1/README.md)
- [ADR: поэтапная декомпозиция GoFuture на доменные сервисы](./Task1/adr-001-domain-decomposition.md)
- [Нефункциональные требования](./Task1/non-functional-requirements.md)
- [C2 To-Be диаграмма сервисов](./Task1/to-be-c2.puml)
- [Очередность выделения сервисов](./Task1/service-extraction-order.md)
- [План миграции данных](./Task1/data-migration-plan.md)

### Task2. Проектируем Event-Driven архитектуру

- [Описание решения](./Task2/README.md)
- [ADR: событийная платформа GoFuture](./Task2/adr-002-event-driven-platform.md)
- [C2 диаграмма событийной платформы](./Task2/event-platform-c2.puml)
- [Модель событий, Kafka-топики и Saga](./Task2/topics-and-saga.md)
- [Подход к мониторингу и список метрик](./Task2/monitoring.md)

### Task3. Обеспечиваем высокую нагрузку

- [Описание решения](./Task3/README.md)
- [ADR: глобальное развёртывание и отказоустойчивость](./Task3/adr-003-global-deployment.md)
- [Обоснование выбора регионов](./Task3/region-selection.md)
- [C2 диаграмма глобального развёртывания](./Task3/global-deployment-c2.puml)
- [Схема репликации данных](./Task3/replication-c4.puml)
- [Схема геомаршрутизации](./Task3/geo-routing-c4.puml)
- [Диаграмма аварийного переключения](./Task3/failover-c4.puml)
- [Таблица сценариев отказа](./Task3/failover-scenarios.md)
- [Стратегия комплаенса](./Task3/compliance.md)

### Task4. Проектируем платформу данных для ML и BI

- [Описание решения](./Task4/README.md)
- [ADR: data/ML/BI платформа GoFuture](./Task4/adr-004-data-platform.md)
- [C4 диаграмма пайплайна данных](./Task4/data-platform-c4.puml)
- [Механизмы качества данных](./Task4/data-quality.md)

### Task5. Проектируем мультитенантную платформу

- [Описание решения](./Task5/README.md)
- [ADR: мультитенантная платформа и IAM](./Task5/adr-005-multitenancy-iam.md)
- [C2 диаграмма мультитенантной платформы](./Task5/tenant-platform-c2.puml)
- [C3 диаграмма onboarding-процесса](./Task5/onboarding-c3.puml)
- [Таблица ролей и уровней доступа](./Task5/roles-and-access.md)

## Общие ресурсы

- [Локальные C4-стили PlantUML](./shared/)

Диаграммы используют локальные include из `shared`, чтобы сборка не зависела от внешних raw-ссылок GitHub.
