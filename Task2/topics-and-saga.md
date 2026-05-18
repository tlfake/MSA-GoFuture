# Модель событий, Kafka-топики и Saga

## Модель доменных событий

Событие описывает уже произошедший факт в домене. Названия формулируются в прошедшем времени: `BookingCreated`, `DriverLocationUpdated`, `PaymentAuthorized`.

Базовый envelope:

| Поле | Назначение |
| --- | --- |
| `event_id` | Уникальный UUID события для дедупликации. |
| `event_type` | Тип события, например `BookingCreated`. |
| `event_version` | Версия контракта события. |
| `occurred_at` | Время факта в домене. |
| `producer` | Сервис-владелец события. |
| `region_id` | Регион выполнения поездки или владения данными. |
| `tenant_id` | Партнёр/арендатор платформы для мультиарендности. |
| `aggregate_type` | Тип агрегата: `booking`, `driver`, `payment`. |
| `aggregate_id` | Идентификатор агрегата, по которому нужен порядок. |
| `correlation_id` | Сквозной идентификатор пользовательского сценария. |
| `causation_id` | Идентификатор команды или события-причины. |
| `idempotency_key` | Ключ для безопасного повторного выполнения. |
| `schema_ref` | Ссылка на схему в Schema Registry. |
| `payload` | Данные события без лишних PII. |

## Основные события

| Домен | События |
| --- | --- |
| Booking | `BookingCreated`, `BookingConfirmed`, `BookingCancelled`, `TripStarted`, `TripCompleted`, `DriverAssignmentRequested`, `DriverAssignmentReleased` |
| Driver | `DriverLocationUpdated`, `DriverAvailabilityChanged`, `DriverAssigned`, `DriverReleased`, `DriverShiftStarted`, `DriverShiftEnded` |
| Geography | `DriverCandidatesFound`, `RouteCalculated`, `EtaUpdated`, `HotZoneDetected` |
| Pricing | `PriceQuoteRequested`, `PriceCalculated`, `SurgeMultiplierChanged`, `PriceQuoteExpired` |
| Fraud | `FraudCheckRequested`, `FraudApproved`, `FraudRejected`, `RiskScoreChanged` |
| Payments | `PaymentAuthorizationRequested`, `PaymentAuthorized`, `PaymentFailed`, `PaymentCaptured`, `PaymentRefunded`, `PayoutCreated`, `PayoutFailed` |
| Notification | `NotificationRequested`, `NotificationSent`, `NotificationFailed` |
| Analytics | `RealtimeAggregateUpdated`, `DemandForecastUpdated`, `DriverUtilizationCalculated` |

## Kafka-топики и партиционирование

Формат имени: `gofuture.<domain>.<stream>.v<version>`.

События содержат `region_id`, а ключ партиционирования начинается с региона. Для большинства доменов ключ: `region_id + aggregate_id`. Для геопозиции водителя ключ: `region_id + geo_cell_id + driver_id`, чтобы распределять high-volume события по геоячейкам.

| Топик | Примеры событий | Partition key | Потребители |
| --- | --- | --- | --- |
| `gofuture.booking.events.v1` | `BookingCreated`, `BookingConfirmed`, `TripCompleted` | `region_id + booking_id` | Pricing, Driver, Payments, Fraud, Notification, Analytics |
| `gofuture.driver.availability.v1` | `DriverAvailabilityChanged`, `DriverShiftStarted` | `region_id + driver_id` | Booking, Geography, Analytics |
| `gofuture.driver.location.v1` | `DriverLocationUpdated` | `region_id + geo_cell_id + driver_id` | Geography, Pricing signals, Analytics |
| `gofuture.geography.events.v1` | `DriverCandidatesFound`, `RouteCalculated`, `HotZoneDetected` | `region_id + geo_cell_id` | Booking, Pricing, Analytics |
| `gofuture.pricing.events.v1` | `PriceQuoteRequested`, `PriceCalculated`, `SurgeMultiplierChanged` | `region_id + quote_id` | Booking, Analytics, Fraud |
| `gofuture.fraud.decisions.v1` | `FraudApproved`, `FraudRejected`, `RiskScoreChanged` | `region_id + booking_id/payment_id` | Booking, Payments, Analytics |
| `gofuture.payments.events.v1` | `PaymentAuthorized`, `PaymentFailed`, `PayoutCreated` | `region_id + payment_id` | Booking, Notification, Analytics, Fraud |
| `gofuture.notification.commands.v1` | `NotificationRequested` | `region_id + user_id` | Notification Service |
| `gofuture.analytics.raw.v1` | Нормализованные доменные события | `region_id + event_id` | Analytics Service, ML pipelines |
| `gofuture.<domain>.retry.v1` | Повторная обработка | исходный key | Исходный consumer group |
| `gofuture.<domain>.dlq.v1` | Poison messages | исходный key | Support tooling, SRE |

## Stream processing

| Processor | Технология | Вход | Выход |
| --- | --- | --- | --- |
| Demand/Supply Aggregator | Flink | `booking.events`, `driver.location`, `driver.availability` | `pricing.events`, `analytics.raw` |
| Hot Zone Detector | Flink / Kafka Streams | `driver.location`, `booking.events` | `geography.events` |
| Fraud Feature Builder | Flink | `booking.events`, `payments.events`, `driver.availability` | feature store / `fraud.decisions` |
| Analytics Projection Builder | Flink / Kafka Connect | все доменные события | ClickHouse, DataLens marts |

## Saga поездки

Выбран тип Saga: оркестрируемая Saga. Оркестратор находится в Booking Service, потому что Booking владеет пользовательским процессом поездки и должен явно управлять статусами, таймаутами и компенсациями.

Основной happy path:

1. `BookingCreated`.
2. Booking отправляет `PriceQuoteRequested`.
3. Pricing публикует `PriceCalculated`.
4. Booking отправляет `FraudCheckRequested`.
5. Fraud публикует `FraudApproved`.
6. Booking отправляет `DriverAssignmentRequested`.
7. Driver/Geography публикуют `DriverAssigned`.
8. Booking отправляет `PaymentAuthorizationRequested`.
9. Payments публикует `PaymentAuthorized`.
10. Booking публикует `BookingConfirmed`.
11. Notification получает `NotificationRequested`.

Компенсации:

| Ошибка | Компенсация |
| --- | --- |
| Цена не рассчитана или истёк TTL котировки | `BookingCancelled`, уведомление пользователя. |
| Fraud отклонил поездку | `BookingCancelled`, водитель не назначается, событие уходит в Analytics. |
| Водитель не найден | `BookingCancelled` или перевод в ожидание, если продуктово допустимо. |
| Платёж не авторизован | `DriverAssignmentReleased`, `BookingCancelled`, уведомление пользователя. |
| Timeout участника Saga | Повтор команды, затем компенсация и DLQ для ручного разбора. |

Состояние Saga хранится в Booking DB. Все команды имеют `idempotency_key`, а участники сохраняют обработанные `event_id`/`command_id` в inbox-таблицах.

## Надёжная доставка

- Transactional outbox для публикации событий из доменных сервисов.
- Debezium/Kafka Connect для чтения outbox и публикации в Kafka.
- `acks=all`, `min.insync.replicas >= 2`, replication factor не меньше 3 для production-топиков.
- Идемпотентные producers и consumers.
- Commit offsets только после успешной обработки side effect.
- Retry topics с backoff и DLQ для poison messages.
- Schema Registry с backward-compatible изменениями.
- Reconciliation jobs для платежей, заказов и аналитических агрегатов.
- Корреляция через `correlation_id` во всех логах, метриках и трейcах.

