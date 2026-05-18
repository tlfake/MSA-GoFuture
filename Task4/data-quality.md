# Механизмы обеспечения качества данных

## Data contracts

Каждый producer публикует события по контракту:

- schema в Schema Registry;
- владелец домена и Slack/On-call канал;
- описание полей и PII-классификация;
- правила compatibility;
- SLA freshness и допустимый lag;
- список downstream consumers.

Несовместимые изменения блокируются contract tests в CI/CD producer-сервиса.

## Quality gates

| Слой | Проверки | Что происходит при ошибке |
| --- | --- | --- |
| Ingestion | schema validation, required fields, event_id uniqueness | Событие уходит в quarantine/DLQ. |
| Bronze | append-only запись, контроль количества, checksum, partition completeness | Остановка promotion в Silver. |
| Silver | дедупликация, referential checks, valid ranges, PII masking | Ошибка качества, алерт владельцу домена. |
| Gold | бизнес-инварианты, freshness, metric reconciliation | Витрина помечается stale, DataLens показывает предупреждение. |
| Feature Store | training/serving skew, null rate, drift, freshness | Модель не получает новый feature set или откатывается на предыдущий. |

## Проверки по доменам

| Домен | Примеры проверок |
| --- | --- |
| Booking | `TripCompleted` не может быть без `BookingCreated`; статус поездки меняется только по допустимому графу. |
| Driver | GPS-точки должны быть в допустимом регионе; скорость между точками не превышает физически возможный лимит. |
| Pricing | Цена не отрицательная; surge multiplier в допустимом диапазоне; quote TTL не истёк. |
| Payments | Суммы ledger сходятся; `PaymentCaptured` возможен только после `PaymentAuthorized`. |
| Fraud | Risk score находится в диапазоне 0..1; версия модели указана в каждом решении. |
| Analytics | Количество событий по источникам сверяется с Kafka offsets и ClickHouse inserts. |

## Lineage и каталог

Используем DataHub/OpenMetadata или аналогичный каталог:

- владельцы datasets и feature sets;
- связи `source topic -> bronze -> silver -> gold -> feature/model/dashboard`;
- PII tags;
- SLA и freshness;
- ссылки на проверки качества;
- история изменений схем.

## Наблюдаемость качества

Метрики:

- `data_freshness_seconds`;
- `data_completeness_ratio`;
- `schema_validation_failures_total`;
- `null_rate_by_field`;
- `duplicate_event_count`;
- `quarantine_events_total`;
- `feature_drift_score`;
- `training_serving_skew`;
- `model_prediction_latency_seconds`;
- `model_quality_metrics` по модели.

Алерты:

- freshness нарушен для gold-витрины;
- DLQ/quarantine > 0 для critical topic;
- резкий рост null/duplicate rate;
- drift выше порога;
- ClickHouse ingestion lag растёт дольше 15 минут;
- модель деградировала по online KPI.

## ML governance

- Каждый training dataset версионируется.
- Модель регистрируется в Model Registry с метриками, владельцем, датой и ссылкой на dataset lineage.
- Перед production-deploy выполняются offline validation, shadow/canary и business guardrails.
- Для dynamic pricing вводятся ограничения: max surge, explainability для бизнес-аудита, rollback.
- Для fraud detection сохраняются model version, feature snapshot и reason codes.

