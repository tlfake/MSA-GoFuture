# Мониторинг событийной платформы

## Подход

Мониторинг строится вокруг трёх уровней:

1. Бизнес-SLO: поездка создана, водитель назначен, цена рассчитана, платёж авторизован, уведомление доставлено.
2. Event platform health: Kafka, Schema Registry, Connect/Debezium, retry/DLQ, consumer lag.
3. Processing health: producers, consumers, Flink/Kafka Streams jobs, Saga и внешние интеграции.

Для всех событий и команд используется единый `correlation_id`, чтобы связать метрики, логи и трейсы в одном пользовательском сценарии.

## Инструменты

| Инструмент | Зачем нужен | Где отражён на C2 |
| --- | --- | --- |
| Prometheus | Сбор метрик приложений, Kafka, Kafka Connect, Flink и exporters | `Monitoring Stack` |
| Grafana | Дашборды SLO, Kafka health, consumer lag, Saga, stream jobs | `Monitoring Stack` |
| Alertmanager | Алерты и эскалации SRE | `Monitoring Stack` |
| Kafka JMX Exporter | Метрики брокеров Kafka и JVM | `Kafka Observability Exporters` |
| Kafka Exporter / Burrow | Lag consumer groups и состояние потребителей | `Kafka Observability Exporters` |
| Debezium/Kafka Connect metrics | Lag CDC, ошибки connector tasks, throughput outbox | `Outbox Relay / CDC` и `Monitoring Stack` |
| OpenTelemetry Collector | Сбор traces и унификация контекста | `Monitoring Stack` |
| Loki | Централизованные структурированные логи | `Monitoring Stack` |
| Tempo или Jaeger | Distributed tracing по Saga и event processing | `Monitoring Stack` |

## Метрики

### Бизнес-метрики

| Метрика | Цель |
| --- | --- |
| `booking_created_total`, `booking_confirmed_total`, `booking_cancelled_total` | Видеть воронку поездки. |
| `booking_confirmation_latency_seconds` p95/p99 | Контролировать скорость подтверждения заказа. |
| `driver_assignment_success_rate` | Следить за качеством назначения водителя. |
| `price_calculation_latency_seconds` p95/p99 | Контролировать realtime pricing. |
| `payment_authorization_success_rate` | Видеть сбои платежей и провайдеров. |
| `notification_delivery_success_rate` | Контролировать доставку push-уведомлений. |

### Kafka и broker health

| Метрика | Алерт |
| --- | --- |
| Under replicated partitions | > 0 дольше 5 минут. |
| Offline partitions | > 0 немедленно. |
| Active controller count | Не равно 1. |
| Broker disk usage | > 80%, warning; > 90%, critical. |
| Produce/fetch request latency p95 | Рост выше baseline по региону. |
| Bytes in/out by topic | Резкие провалы или аномальные пики. |
| ISR shrink/expand rate | Частые изменения ISR. |
| Replication lag | Рост лагов между replicas или регионами. |

### Producers и outbox

| Метрика | Алерт |
| --- | --- |
| Outbox unpublished rows | Рост дольше 5 минут. |
| Outbox publish latency p95 | Превышает SLO публикации. |
| Producer error rate | > 1% за 5 минут. |
| Schema validation failures | > 0 для production-топиков. |
| Event size p95 | Приближение к лимитам Kafka message size. |

### Consumers и stream processing

| Метрика | Алерт |
| --- | --- |
| Consumer group lag by topic/partition/region | Превышает порог для критичного потока. |
| Event processing latency p95/p99 | Нарушает SLO обработки. |
| Consumer error rate | > 1% за 5 минут. |
| Retry topic rate | Рост относительно baseline. |
| DLQ messages total | > 0 для критичных потоков. |
| Duplicate event detected total | Резкий рост дублей. |
| Flink checkpoint duration/failures | Ошибки checkpoint или рост duration. |
| Flink backpressure/watermark lag | Рост задержки realtime-агрегаций. |

### Saga

| Метрика | Алерт |
| --- | --- |
| Saga completion rate | Падает ниже baseline. |
| Saga duration p95/p99 | Превышает SLO подтверждения поездки. |
| Saga compensation rate | Резкий рост компенсаций. |
| Saga timeout total | > порога по региону. |
| Stuck saga count | > 0 дольше заданного окна. |

## Пример SLO

| SLO | Цель |
| --- | --- |
| Публикация критичного события после commit бизнес-транзакции | p95 до 2 секунд. |
| Обработка `BookingCreated` до старта Saga | p95 до 1 секунды. |
| Consumer lag для `booking.events` | До 30 секунд в нормальном режиме. |
| DLQ для критичных топиков | 0 необработанных сообщений старше 15 минут. |
| Доступность Kafka в регионе | 99,95% для критичных потоков. |

## Реакция на инциденты

- При росте consumer lag: проверить broker health, consumer errors, recent deploys, размер партиций, backpressure stream jobs.
- При DLQ: остановить авто-retry для poison message, сохранить payload, проверить schema/version, завести remediation task.
- При ошибках Schema Registry: заблокировать rollout producer, откатить несовместимую схему, запустить contract tests.
- При сбое Saga: включить компенсации, проверить stuck states, сверить Booking/Payments/Driver.
- При межрегиональной деградации: остановить репликацию некритичных аналитических потоков и сохранить локальную обработку поездок.

