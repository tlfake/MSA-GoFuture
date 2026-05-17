# Сценарии отказа и failover

| Сценарий | Детекция | Автоматическое действие | Ручное действие SRE | RTO/RPO |
| --- | --- | --- | --- | --- |
| Падение одного pod/instance сервиса | Kubernetes health checks, Prometheus alert | Перезапуск pod, пересоздание instance, исключение из service discovery | Проверить error budget и recent deploy | RTO до 2 минут, RPO 0 для committed данных |
| Деградация одной AZ | Load balancer health checks, рост 5xx/latency | Трафик уходит в здоровые AZ региона | Заморозить deploy, проверить capacity | RTO до 5 минут, RPO 0-минуты |
| Недоступен регион SEA-1 Singapore | Global health checks, synthetic probes, Kafka lag | GeoDNS/Anycast переводит трафик SEA в SEA-2 Jakarta | Controlled failover 10/50/100%, включить degraded mode для активных поездок | RTO до 15 минут, RPO до 1 минуты по событиям |
| Недоступен регион SEA-2 Jakarta | Global health checks | Трафик Indonesia временно переводится в Singapore | Контроль latency и capacity SEA-1 | RTO до 15 минут, RPO до 1 минуты |
| Недоступен LATAM-1 Sao Paulo | Global health checks, synthetic probes, Kafka lag | Новые LATAM-запросы переводятся в LATAM-2 Santiago | Controlled failover 10/50/100%, приоритизировать активные поездки и платежи | RTO до 15 минут, RPO до 1 минуты по разрешённым событиям |
| Недоступен LATAM-2 Santiago | Global health checks, synthetic probes, Kafka lag | Трафик Chile/Andean corridor переводится в LATAM-1 Sao Paulo | Контроль latency, capacity и локальных compliance-ограничений | RTO до 15 минут, RPO до 1 минуты |
| Сбой Kafka в регионе | Broker metrics, under replicated/offline partitions | Producers переходят в локальный outbox buffer, consumers останавливают offsets | Восстановить broker/partition, затем replay outbox | RTO до 30 минут, RPO 0 при сохранной БД |
| Рост replication lag | MirrorMaker/Cluster Linking lag | Замедлить некритичные аналитические потоки | Проверить сеть, quotas, hot partitions | RTO не применимо, RPO зависит от lag |
| Отказ платёжного провайдера | Payment error rate, synthetic checks | Circuit breaker, fallback provider при наличии, retry | Переключить routing платежей, уведомить бизнес | RTO 5-15 минут, RPO 0 для ledger |
| Ошибка WAF/rule rollout | Рост false positives, падение successful requests | Rollback rule set | Разобрать sample blocked requests | RTO до 10 минут |
| Компрометация региона или data breach | Security alerts, SIEM, anomalous access | Изоляция региона firewall/security groups | Incident response, rotation secrets, legal/compliance process | По playbook |

## Правила failover

- Автоматически переключаются только health-check очевидные сценарии: недоступность endpoint, массовые 5xx, offline region.
- Переключение региона выполняется controlled traffic shift: 10% -> 50% -> 100%.
- Активные поездки по возможности завершаются в исходном регионе; новые поездки отправляются в failover-регион.
- При нехватке capacity отключаются некритичные сценарии: промо, часть аналитики, тяжелые отчёты, неважные уведомления.
- После восстановления выполняется failback только вручную и только после сверки данных.
