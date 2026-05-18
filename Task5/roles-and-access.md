# Роли и уровни доступа к данным

## Модель доступа

Используется RBAC + ABAC:

- RBAC определяет допустимые действия роли.
- ABAC ограничивает область по `tenant_id`, `region_id`, `partner_id`, `data_class`, `purpose`.
- Все пользовательские токены и service tokens содержат tenant claims.
- Доступ к PII, платежам и документам требует MFA и audit trail.

## Таблица ролей

| Роль | Кто использует | Доступ к данным | Уровень доступа | Ограничения |
| --- | --- | --- | --- | --- |
| Platform Owner | GoFuture platform team | Все tenant metadata, platform config, агрегированные метрики | Admin | Нет прямого доступа к PII без break-glass процедуры. |
| SRE | GoFuture SRE | Метрики, логи, traces, health, quotas | Operate | PII в логах маскируется, доступ tenant-scoped при инциденте. |
| Security Officer | GoFuture security | Audit logs, IAM events, policy decisions | Security admin | Не управляет бизнес-данными и платежами. |
| Partner Admin | Администратор партнёра | Пользователи, роли, настройки партнёра | Tenant admin | Только свой `tenant_id`, без доступа к GoFuture platform settings. |
| Partner Developer | Техническая команда партнёра | API keys, webhooks, sandbox, технические логи | Developer | Только sandbox/prod своего tenant, без PII payload по умолчанию. |
| Partner Finance | Финансы партнёра | Счета, выплаты, финансовые отчёты | Finance read/write | Только свой tenant и разрешённые регионы, MFA обязательно. |
| Partner Operations Manager | Операции партнёра | Заказы, водители, зоны, SLA | Operational read/write | Нет доступа к полным платежным реквизитам. |
| Support Agent | Поддержка | Заказы и обращения пользователей | Limited support | PII маскируется, действия записываются в audit log. |
| Data Analyst | Аналитик партнёра | BI-витрины и агрегаты | Analytics read | Только обезличенные данные своего tenant. |
| Fraud Analyst | Антифрод | Risk decisions, fraud cases | Fraud read/write | Доступ к PII только по case и с audit trail. |
| Driver Manager | Операции водителей | Профили водителей, документы, смены | Driver ops | Только свой регион/tenant, документы по least privilege. |
| Read-only Auditor | Аудитор | Audit logs, настройки, финансовые отчёты | Read-only | Экспорт ограничен, PII маскируется. |
| ML Engineer | Data/ML команда | Feature sets, model metrics, обезличенные training datasets | ML read/write | Нет доступа к raw PII; production deploy через approval. |
| Service Account | Интеграции и сервисы | API по назначению | Machine-to-machine | Short-lived tokens, scoped permissions, rotation. |

## Уровни изоляции tenant

| Уровень | Для кого | Изоляция |
| --- | --- | --- |
| Pooled | Малые партнёры, sandbox | Shared compute, shared DB с RLS и tenant_id, tenant KMS key. |
| Bridge | Стандартный production | Shared compute, отдельная schema/database per tenant, tenant KMS key. |
| Silo | Крупные/регулируемые партнёры | Dedicated namespace, dedicated DB, отдельные quotas, выделенный observability slice. |

## Break-glass доступ

Break-glass разрешён только для инцидентов:

- approval от Security Officer или Incident Commander;
- ограничение по времени;
- обязательный MFA;
- запись всех действий в audit log;
- post-incident review.

