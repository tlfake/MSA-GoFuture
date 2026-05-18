# ADR: мультитенантная платформа и IAM GoFuture

## Название задачи

Проектирование мультитенантной платформы GoFuture для быстрого подключения партнёров с изоляцией данных, IAM, SSO, onboarding и мониторингом.

## Автор

Артём, итоговый проект по микросервисной архитектуре.

## Дата

2026-05-17

## Функциональные требования

| № | Действующие лица или системы | Use Case | Описание |
| :-: | :- | :- | :- |
| 1 | Партнёр | Подключение к платформе | Партнёр подаёт заявку, выбирает регион, настройки, интеграции и модель изоляции. |
| 2 | Partner Admin | Управление пользователями | Администратор партнёра подключает SSO, назначает роли и управляет доступами. |
| 3 | IAM/IdP | Аутентификация и авторизация | Платформа поддерживает OIDC/SAML SSO, MFA, RBAC/ABAC и service accounts. |
| 4 | Tenant Management | Provisioning tenant | Создаются tenant record, ключи шифрования, схемы/БД, quotas, feature flags и monitoring labels. |
| 5 | Domain Services | Tenant-aware обработка | Каждый запрос содержит `tenant_id`, `region_id`, `partner_id` и проверяется policy enforcement. |
| 6 | Observability | Мониторинг tenant | SLO, ошибки, потребление ресурсов, cost и security events доступны в разрезе tenant. |
| 7 | Data Platform | Изоляция данных | PII, платежные и операционные данные не смешиваются между партнёрами. |

## Нефункциональные требования

| № | Требование |
| :-: | :- |
| 1 | Данные партнёров должны быть изолированы на уровне доступа, хранения и ключей шифрования. |
| 2 | Подключение стандартного партнёра должно занимать часы/дни, а не недели ручной работы. |
| 3 | IAM должен поддерживать SSO, MFA, audit logs и least privilege. |
| 4 | Авторизация должна быть tenant-scoped и region-scoped. |
| 5 | Платформа должна поддерживать разные уровни изоляции: pooled, bridge и silo. |
| 6 | Метрики, логи и billing/cost должны иметь tenant labels. |
| 7 | Ошибка или перегрузка одного tenant не должна влиять на остальных. |

## Решение

Выбираем модель control plane + tenant-aware data plane.

Control plane:

- Partner Portal;
- Onboarding Workflow;
- Tenant Registry;
- IAM/IdP;
- Policy Engine;
- GitOps/IaC provisioning;
- Tenant Observability.

Data plane:

- доменные сервисы получают tenant context из токена и API Gateway;
- Policy Enforcement проверяет RBAC + ABAC до выполнения действия;
- данные хранятся в tenant-scoped schemas/DBs;
- для крупных или регулируемых партнёров используется dedicated namespace/database;
- tenant keys в KMS разделяют криптографическую область;
- все события Kafka содержат `tenant_id` и `region_id`.

C2 диаграмма: [tenant-platform-c2.puml](./tenant-platform-c2.puml).

Onboarding C3: [onboarding-c3.puml](./onboarding-c3.puml).

Роли и доступы: [roles-and-access.md](./roles-and-access.md).

## Почему такой подход подходит

- Control plane ускоряет onboarding и снижает ручную работу платформенной команды.
- RBAC + ABAC удобнее чистого RBAC: роль задаёт полномочия, а атрибуты ограничивают tenant, region и class данных.
- Tenant Registry становится единым источником правды для feature flags, quotas, compliance и routing.
- Модель pooled/bridge/silo позволяет балансировать стоимость и изоляцию.
- Tenant labels в observability помогают видеть noisy neighbor, ошибки интеграций и стоимость партнёра.

## Альтернативы

| Альтернатива | Плюсы | Минусы |
| :- | :- | :- |
| Отдельная инсталляция на каждого партнёра | Максимальная изоляция. | Дорого, медленный onboarding, сложно поддерживать единые релизы. |
| Только shared DB с `tenant_id` | Дешевле и проще старт. | Недостаточно для полной изоляции, выше риск утечки и noisy neighbor. |
| Только RBAC без ABAC | Проще модель ролей. | Сложно ограничить доступ по tenant, региону и классу данных. |
| Ручной onboarding через DevOps tickets | Не требует новой платформы. | Не выполняет цель быстрого запуска партнёров в новых регионах. |

## Недостатки, ограничения, риски

- Мультитенантность усложняет тестирование: нужен tenant isolation test suite.
- Dedicated tenant tier дороже и требует capacity planning.
- Ошибки в policy engine могут стать критичным security-инцидентом.
- Нужно строго следить, чтобы `tenant_id` не терялся в событиях, логах и асинхронных задачах.
- DataLens/BI и ML-витрины должны фильтроваться по tenant, иначе возможна утечка агрегатов.

## Последствия

GoFuture сможет подключать партнёров быстрее, сохраняя контроль доступа, изоляцию данных и наблюдаемость. Партнёры получают SSO и self-service управление пользователями, а платформа — автоматизированное provision окружения, tenant-aware мониторинг и управляемую модель изоляции.

