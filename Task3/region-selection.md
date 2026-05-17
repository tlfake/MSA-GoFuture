# Обоснование выбора регионов развёртывания

## Выбранные регионы

| Регион | Назначение | Почему выбран |
| --- | --- | --- |
| SEA-1 Singapore | Основной регион Юго-Восточной Азии | Хорошая сетевая связность региона, зрелая облачная инфраструктура, удобен как первый SEA hub. |
| SEA-2 Jakarta | Второй активный регион Юго-Восточной Азии | Близость к крупному рынку Индонезии, снижает latency и даёт failover внутри SEA. |
| LATAM-1 Sao Paulo | Основной регион для Brazil/eastern South America | Ближайший крупный облачный регион для Бразилии, Аргентины, Уругвая и части соседних стран. |
| LATAM-2 Santiago | Второй активный регион Южной Америки | Закрывает Chile/Andean corridor и даёт конкретный failover-контур для LATAM вместо неопределённого warm standby. |

Отдельно сохраняется Control/Partner Kazakhstan/Russia для back-office, текущих клиентов, CI/CD, GitOps, глобального управления и корпоративных сценариев. Этот контур не считается пользовательским runtime-регионом для SLA 99,99%.

## Логика выбора

GoFuture расширяется в Юго-Восточную Азию и Южную Америку, поэтому пользовательские операции поездки должны выполняться рядом с пользователем и водителем. Для поездки выбирается регион по `trip_region_id`, а не по случайному текущему IP, чтобы водитель, пассажир, цена, география и платёжный контур оставались в одной региональной зоне обработки.

На первом этапе используем 4 пользовательских runtime-региона. Это выполняет требование «более чем в трёх географических регионах» без искусственного зачёта control-plane. Для каждого целевого макрорегиона есть пара failover: Singapore <-> Jakarta для SEA и Sao Paulo <-> Santiago для LATAM.

## Cloud placement

Текущий стек описывает Yandex Cloud, но для SEA и LATAM нужно использовать cloud-agnostic runtime или multi-cloud. Причина практичная: Yandex Cloud официально указывает регионы Russia и Kazakhstan, а целевые рынки требуют локального размещения ближе к пользователю.

Практичный placement:

- Singapore, Jakarta, Sao Paulo: AWS или эквивалентный провайдер с нужными managed Kubernetes/Kafka/PostgreSQL возможностями.
- Santiago: Google Cloud `southamerica-west1` или эквивалентный провайдер с регионом в Chile.
- Kazakhstan/Russia: control-plane и текущий Yandex Cloud контур без пользовательского failover-трафика новых SEA/LATAM рынков.

Все региональные кластеры проектируются переносимыми: Kubernetes, Kafka, PostgreSQL, ClickHouse, Terraform/GitOps, единые observability и security policies.

## Latency и доступность

| Пользователь | Основной регион | Failover |
| --- | --- | --- |
| Singapore, Malaysia, Thailand, Vietnam, Philippines | SEA-1 Singapore | SEA-2 Jakarta |
| Indonesia | SEA-2 Jakarta | SEA-1 Singapore |
| Brazil, Argentina, Uruguay, Paraguay | LATAM-1 Sao Paulo | LATAM-2 Santiago |
| Chile, Peru, Colombia, Andean corridor | LATAM-2 Santiago | LATAM-1 Sao Paulo |
| Текущие клиенты и back-office | Kazakhstan/Russia control region | ручной DR по отдельному back-office playbook |

## Ограничения

- Multi-cloud повышает сложность сети, IAM federation, IaC и эксплуатации, но убирает зависимость от отсутствия нужных регионов у одного провайдера.
- Платёжные интеграции и data residency могут требовать отдельной локальной обработки по стране.
- Глобальные fraud/analytics модели получают агрегаты и признаки без лишних PII.
