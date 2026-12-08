# ЛР6. Якість і безпека КПС — Notifications / Reporting

Студент: Валентин Єгоян (перевірити написання ПІБ) · Група: `<вказати>` · Дата: 2026-12-09  
Модуль: Notifications / Reporting · ШІ-асистент: ChatGPT · Посилання на діалог: `<додати посилання або експорт>`

## 1. Таблиця простежуваності

| Вимога / контракт | Джерело | Перевірка в ЛР6 |
|---|---|---|
| `NFR-PERF-01`: підтвердження замовлення p95 ≤2 с, p99 ≤5 с, помилки ≤0,5% при ≈4 підтвердженнях/хв | ЛР1 | k6 A; в B перевіряється окремо як п’ятикратне стресове навантаження |
| `NFR-REL-01`: підтверджене замовлення не губиться й не дублюється при недоступності одного модуля до 10 хв | ЛР1 | Окремий outage-тест Notifications на 10 хв; перевірка подій, outbox, дедуплікації та відновлення |
| US/AC Notifications для ТТН | ЛР1, бізнес-джерело `К1` | UAT-NTF-01; точні власні ID `US/AC` не наведені в доступних матеріалах і мають бути перенесені з оригіналу ЛР1 |
| US/AC для PDF рахунку | ЛР1, бізнес-джерело `К2` | UAT-NTF-02; точні власні ID `US/AC` не наведені в доступних матеріалах |
| US/AC для щоденного звіту | ЛР1, бізнес-джерело `Д1` | UAT-NTF-03; точні власні ID `US/AC` не наведені в доступних матеріалах |
| `NTF-R1`: одне повідомлення на подію та одержувача | ЛР2 | UT-NTF-DEDUP-01, IT-NTF-EVENT-01/02; ключ доставки — `triggerOccurrenceId + recipientId + notificationType` |
| `NTF-R2`: використаний шаблон незмінний, журнал посилається на версію | ЛР2 | UT-NTF-TEMPLATE-01; outbox фіксує версію шаблону для конкретного delivery cycle |
| `NTF-R3`: комірник не отримує повідомлень із цінами/сумами | ЛР2 | UT-NTF-WH-01, SEC-NTF-AUTHZ-02 |
| `NTF-R4`: повтори з наростальною паузою й кінцевим `final_failed` | ЛР2; уточнення `DEC-LR6-07` | UT-NTF-RETRY-01: 3 спроби приблизно на 0/5/15 хв, jitter ±10% |
| Машина станів і заборонені переходи | ЛР2 | UT-NTF-STATE-01/02 |
| `processed_events (source, event.id)` | ЛР3 / ЛР5 | IT-NTF-EVENT-01/02: транзакційна дедуплікація, ACK після commit |
| Повтор події за бізнес-ключем | ЛР2 / ЛР5 | UT-NTF-DEDUP-01; новий `event.id` з новим occurrence key лишається ризиком продюсера |
| OpenAPI 1.1.0: `POST /notifications/{id}/resend` (`resendNotification`) | ЛР2/ЛР3, `DEC-LR6-05` | CT-NTF-API-01; `unknown_outcome` вимагає `acknowledgeDuplicateRisk: true`, інакше 422 |
| Відкриті API операції: шаблони, preview, підписки, журнал, звіти | ЛР2 / повний `openapi.yaml` 1.1.0 | Контрактні тести за всіма `operationId`, кодами помилок і ролями |
| AsyncAPI 1.1.0: 9 базових підписок ЛР3 + 2 CRM-підписки з ЛР5 = 11 | ЛР3/ЛР5, `DEC-LR6-02` | CT-NTF-EVENT-01 для всіх 11 routing key; назви дев’яти базових ключів звіряються з повним контрактом |
| `crm.account.upserted`, `crm.account.snapshot` | ЛР5; C-01/C-02 | CT/IT: застосування версій, repair snapshot, кореляція та дедуплікація |
| `customerId` у ЛР5 і `accountId` у ЛР3 позначають ту саму сутність | ЛР3/ЛР5, `DEC-LR6-03` | Контракт зберігає `accountId`; мапінг перевіряється на репліці CRM |
| `correlationId` від HTTP/події через обробку до логів і аудиту | ЛР3/README/ЛР5 | IT-NTF-CORR-01: один ID пов’язує подію, запис доставки, SMTP-спроби й аудит |
| Outbox для вихідної доставки; тіло рендериться під час відправлення й не зберігається | ЛР5, уточнення ЛР6 | IT-NTF-OUTBOX-01/02; вміст не потрапляє в БД, API, лог чи аудит |
| Поведінка SMTP `unknown_outcome` | ЛР5 `ADR-5-03`, ЛР3 `ADR-0005`, `DEC-LR6-04` | IT-NTF-SMTP-01/02; `final_failed/errorCode=unknown_outcome`, без автоматичного resend |
| Зовнішні інтеграції: SMTP і Odoo PDF | ЛР3/ЛР5 | RB-NTF-SMTP, RB-NTF-PDF, UAT-NTF-02/06 |
| RPO/RTO, бекап і відновлення | ЛР5; ЛР4 особисто не надана | RB-NTF-RESTORE і restore drill; значення нижче мають зазначені статуси припущень |
| Повний OpenAPI/AsyncAPI 1.1.0 | Статус, наданий студентом | Валідні за специфікацією; не погоджені з Orders — відкрите `Q-INT-01` |
| Роль admin для звіту про неактивних орендарів | ЛР6 `DEC-LR6-06` | SEC-NTF-AUTHZ-02: admin отримує 403; director і manager своєї команди мають визначений доступ |

**Примітка щодо US/AC:** у наданому переліку був заповнювач `[вставте список]`, а не фактичні ID з особистої ЛР1. Тут не вигадуються `US-*` або `AC-*`; перед здачею слід вставити точні посилання з власного документа.

## 2. Суперечності та їх розв’язання

| ID | Суперечність | Прийняте рішення |
|---|---|---|
| `C-01` | ЛР3 бере email під час відправлення, ЛР5 веде репліку через CRM-події | Джерело адреси — CRM-репліка з ЛР5. Відсутній email: `final_failed`, `errorCode=no_recipient_email`, SMTP не викликається. `DEC-LR6-01` замінює `DEC-011`, `ASM-01`, `Q-INT-02` |
| `C-02` | У ЛР3 — 9 підписок, у ЛР5 додано 2 CRM-події | У AsyncAPI 1.1.0 зберігаються 9 базових підписок і додаються `crm.account.upserted`, `crm.account.snapshot`: разом 11. `DEC-LR6-02` |
| `C-03` | ЛР5 використовує `customerId`, ЛР3 — `accountId` | Це одна сутність; канонічне поле контракту — `accountId`. `DEC-LR6-03` |
| `C-04` | `ADR-5-03` задає `unknown_outcome`, ADR-0005 — поведінку SMTP-повтору | Без нового стану: можливе прийняття SMTP без підтвердження → `final_failed/errorCode=unknown_outcome`, автоповтору немає. Ручний resend лише після явного підтвердження ризику дубля, з аудитом. `DEC-LR6-04` замінює `RES-10` і відповідну частину ADR-0005 |
| `C-05` | `NTF-R4` вимагає наростальної паузи, ADR-0005 мала сталу | Застосовується графік 0/5/15 хв: паузи 5 і 10 хв, jitter ±10%, 3 спроби; потім `final_failed`. `DEC-LR6-07` оновлює `RES-01` і `UT-NTF-RETRY-01` |

## 3. STRIDE та матриця ролей

### 3.1. Модель загроз STRIDE

Оцінка ймовірності/впливу — початкова якісна оцінка для проєктування, не результат тесту.

| ID | Загроза | Категорія | Актив | Контроль і тест | Залишковий ризик |
|---|---|---|---|---|---|
| `TH-NTF-01` | Підроблена подія публікується на RabbitMQ від імені CRM/Billing/Inventory | S — Spoofing | 11 підписок, репліка, журнал | TLS, окремі broker credentials і мінімальні ACL; перевірка `source/type/schema`; тест неавторизованого publisher | Компрометація дозволеного publisher |
| `TH-NTF-02` | Подію або параметри доставки змінено, повторено чи доставлено не за порядком | T — Tampering | Репліка, стан сповіщення, outbox | Дедуплікація, контроль `version`, snapshot як repair-шлях; інтеграційні тести повтору/порядку | Продюсер може помилково створити новий occurrence key для тієї самої дії |
| `TH-NTF-03` | Новий `event.id` і новий occurrence key призводять до семантичного дубля | T — Tampering | Журнал і лист | Стабільний `triggerOccurrenceId`; producer contract та тест повторної публікації | Якщо продюсер видає новий ID і новий occurrence key, це відповідальність продюсера |
| `TH-NTF-04` | Email, тіло листа, токен або секрет потрапляють у логи | I — Information Disclosure | Логи/трасування | Логувати лише погоджені JSON-поля; `SEC-NTF-LOG-01` з тестовими секрет-маркерами | Помилка сторонньої бібліотеки/інфраструктурного логера |
| `TH-NTF-05` | Хтось отримує вміст листа через журнал, API чи admin | I — Information Disclosure | Лист і журнал | Тіло не зберігається й не повертається нікому, включно з admin; тест API всіх ролей | SMTP-провайдер обробляє лист поза межами застосунку |
| `TH-NTF-06` | Ін’єкція HTML/посилання через шаблон або параметр | T — Tampering; I — Information Disclosure | Шаблони й одержувачі | Версіонування, контроль редагування, escape параметрів; тест із HTML у `displayName` | Людська помилка під час створення довіреного шаблону |
| `TH-NTF-07` | Outbox розкриває або дозволяє підмінити вміст листа | I — Information Disclosure; T — Tampering | Outbox | Outbox зберігає версію шаблону й параметри; тіло рендериться при відправленні й не зберігається; доступ до параметрів обмежений | Чутливі поля в параметрах мають окремо контролюватися |
| `TH-NTF-08` | Відмова пошти зупиняє доставку або спричиняє дубль після невизначеного результату | D — Denial of Service | SMTP, outbox, журнал | Обмежені повтори; `unknown_outcome` без автоповтору; ручне підтвердження та аудит | SMTP acceptance не є гарантією доставки в inbox |
| `TH-NTF-09` | Адреса/`accountId`/PDF підмінено, рахунок надіслано не тому клієнту | T — Tampering; I — Information Disclosure | Репліка, Odoo PDF, одержувач | Адресу брати з CRM-репліки; звірити рахунок і `accountId`; тест A→B блокується | Помилка джерельних даних CRM/Billing |
| `TH-NTF-10` | JWT підроблено, прострочено або застосовано до неправильної аудиторії | S — Spoofing; E — Elevation of Privilege | JWT, REST API | Перевірка підпису, `iss`, `aud`, `exp`, ролей; тест 401/403 | Компрометація Keycloak/секретів поза модулем |
| `TH-NTF-11` | Повторне використання `Idempotency-Key` змінює результат resend | T — Tampering | REST resend | Ключ + хеш тіла; інше тіло → 422; інтеграційні/контрактні тести | Некоректне зберігання ключів у провайдера |
| `TH-NTF-12` | Poison-повідомлення або безмежний replay виснажує ресурси | D — Denial of Service | RabbitMQ retry/DLQ | Обмежені retry, DLQ без циклу, replay лише після виправлення й аудиту; `UT-NTF-DLQALERT-01` | Високий обсяг валідних помилкових повідомлень |
| `TH-NTF-13` | Надмірні resend/звіти/PDF перевантажують API, БД або оплачувані сервіси | D — Denial of Service | REST, БД, SMTP/Odoo | Rate limits, сторінки й періоди звітів, розмір PDF та worker concurrency; тест навантаження | Межі квот залежать від ЛР4/провайдерів |
| `TH-NTF-14` | Оператор заперечує resend, replay чи зміну шаблону | R — Repudiation | Аудит дій | Append-only audit: actor, час, дія, причина, `correlationId`; тест незмінності/повноти | Втрата зовнішнього архіву журналу |
| `TH-NTF-15` | Статус `sent` помилково трактується як гарантія inbox | R — залишковий ризик (проєктна позначка; не клас STRIDE Repudiation) | SMTP, SLI й звіт | `sent` означає SMTP acceptance; окремо обробляти bounce/DSN лише якщо провайдер це підтримує | Без підтвердження провайдера немає доказу доставки/прочитання в inbox |

### 3.2. Матриця ролей і дій

| Ресурс / дія | `director` | `sales_manager` | `warehouse_operator` | `admin` | Service account |
|---|---|---|---|---|---|
| Журнал — метадані | Так | Лише записи за предикатом нижче | Лише `reserve_failed_internal`, `reserve_expired_internal`, `shipment_with_tracking`; без цін | Так | Ні |
| Деталі — метадані, без вмісту листа | Так | Лише записи за предикатом нижче | Лише дозволені типи; без цін | Так | Ні |
| `POST /notifications/{id}/resend` | Ні | Ні | Ні | Так, лише `final_failed` | Ні |
| Resend із `unknown_outcome` | Ні | Ні | Ні | Лише з `acknowledgeDuplicateRisk: true` | Ні |
| Щоденний звіт | Так | Ні | Ні | Ні | Ні |
| `GET /reports/inactive-renters` | Так | Лише своя команда | Ні | Ні (`DEC-LR6-06`) | Ні |
| Керування шаблонами | Ні | Ні | Ні | Так | Ні |
| Вміст листа | Ні | Ні | Ні | Ні | Ні |
| Отримання PDF з Odoo | Ні | Ні | Ні | Ні | Окремий service account з мінімальним доступом |

Фільтр `sales_manager` на рівні даних:

```text
allow(record, principal) :=
  principal.role == "sales_manager"
  AND record.account.ownerId IN principal.teamMemberIds
```

Джерело `ownerId` — CRM-репліка (`Q-INT-01`). Якщо власник відсутній або репліка невизначена/застаріла, доступ закритий. Фільтри, пошук і пагінація виконуються лише після предиката; експорту немає.

### 3.3. JWT, service account і звільнення

- Кожен захищений HTTP-запит перевіряє підпис, `iss`, `aud`, `exp` і роль. Немає/невалідний/прострочений токен → 401; валідний токен без дозволу → 403.
- Виклик Odoo — окремий service account через OAuth2 `client_credentials`; JWT перевіряється за тими самими базовими claims, доступ обмежено потрібною операцією.
- При звільненні відкликаються роль і сесії, а також refresh token у Keycloak. Access token має TTL не більше 5 хв; новий токен без чинного refresh token не видається. Тест після завершення TTL очікує 401.
- Жодна роль, зокрема admin, не отримує тіло листа.

## 4. Спостережуваність

### 4.1. Логи

JSON, час UTC. Базові поля: `timestamp`, `level`, `service`, `correlationId`, `eventId`, `notificationId`, `notificationType`, `state`, `deliveryCycle`, `attemptNumber`, `errorCode`, `route`, `method`, `status`, `durationMs`, `source`, `templateVersion`, `outcome`. Для адміністративних дій actor і причина йдуть у захищений аудит.

Email, тіло листа, JWT, секрети й PDF у логах не з’являються. У outbox зберігаються версія шаблону й параметри; тіло рендериться при відправленні й не зберігається. `SEC-NTF-LOG-01` перевіряє відсутність тестових маркерів email/тіла/токена.

### 4.2. Каталог метрик

| Метрика | Тип / одиниця | Labels | Знаменник / значення |
|---|---|---|---|
| `http_requests_total` | Counter, запити | `route`, `method`, `status` | Запити по маршруту/методу/статусу |
| `http_request_duration_seconds` | Histogram, секунди | `route`, `method` | Усі HTTP-запити відповідного маршруту |
| `processed_events_total` | Counter, події | `source`, `event_type`, `result` | Отримані події; result: `processed`, `duplicate`, `failed` |
| `notification_delivery_attempts_total` | Counter, спроби | `notification_type`, `channel`, `outcome`, `error_code` | SMTP-спроби; помилки / усі спроби |
| `notification_delivery_latency_seconds` | Histogram, секунди | `notification_type`, `channel` | Від `pending` до SMTP acceptance для успішних циклів |
| `notification_delivery_sli_eligible_total` | Counter, cycles | `notification_type`, `channel` | Усі delivery cycles, що перейшли в `pending` — знаменник SLI |
| `notification_delivery_sli_met_total` | Counter, cycles | `notification_type`, `channel` | SMTP accepted за ≤5 хв від pending — чисельник SLI |
| `notification_retry_queue_depth` | Gauge, повідомлення | `queue` | Кількість у retry queue |
| `notification_retry_oldest_age_seconds` | Gauge, секунди | `queue` | Вік найстарішого retry-запису |
| `notification_dlq_depth` | Gauge, повідомлення | `queue` | Кількість у DLQ |
| `notification_dlq_oldest_age_seconds` | Gauge, секунди | `queue` | Вік найстарішого DLQ-запису |
| `notification_outbox_pending` | Gauge, завдання | `worker` | Невиконані вихідні завдання |
| `notification_outbox_oldest_age_seconds` | Gauge, секунди | `worker` | Вік найстарішого pending outbox-запису |
| `notification_final_failed_total` | Counter, cycles | `error_code`, `notification_type` | Усі кінцеві невдачі за кодом |
| `notification_pdf_attempts_total` | Counter, спроби | `outcome`, `error_code` | Спроби PDF з Odoo |
| `notification_pdf_duration_seconds` | Histogram, секунди | `outcome` | Час відповіді Odoo |
| `crm_replica_oldest_unapplied_age_seconds` | Gauge, секунди | `event_type` | Вік найстарішої очікуючої CRM-події |
| `crm_replica_events_total` | Counter, події | `result` | `applied`, `stale_ignored`, `snapshot_repair` |

`eventId`, `notificationId`, `correlationId`, `accountId` і email не використовуються як Prometheus labels через високу кардинальність/чутливість.

### 4.3. SLO/SLI

**Доставка:** за ковзні 30 днів ≥95% eligible delivery cycles прийняті SMTP за ≤5 хв від переходу в `pending`. Стан `waiting` і час 15-хвилинного очікування резерву чи очікування відвантаження не входять у SLI. У знаменнику — кожен cycle, що став `pending`. `suppressed` до pending за валідною бізнес-причиною виключається; `final_failed`, `no_recipient_email` і `unknown_outcome` є невиконаннями. `sent` означає SMTP acceptance, не inbox.

**REST:** p95 ≤500 мс — припущення Notifications на ковзному 30-денному вікні за маршрутами; `/health` і `/metrics` не включати. Це окрема локальна ціль, не прямий наслідок `NFR-PERF-01`.

`NFR-PERF-01` перевіряється на Orders endpoint окремо від асинхронної доставки. `NFR-REL-01` — окремим 10-хвилинним outage-тестом; це вимога збереження, не latency SLO.

### 4.4. Алерти

| Алерт / умова | Дія чергового | Runbook |
|---|---|---|
| DLQ depth >0; critical за віком найстарішого повідомлення після погодженого порога | Визначити причину, виправити до replay, аудитувати replay | `RB-NTF-DLQ` |
| Outbox age >2 хв — warning; >5 хв — critical | Перевірити worker, lease, БД, SMTP; після відновлення стежити за backlog | `RB-NTF-OUTBOX` |
| SMTP errors >20% за 5 хв при ≥20 спробах | Перевірити SMTP/TLS/auth/ліміти; відокремити невідому відповідь | `RB-NTF-SMTP` |
| Новий `final_failed`, групувати за `errorCode` | `no_recipient_email` — CRM; `permanent_failure` — адреса; `unknown_outcome` — SMTP-журнал, без автоповтору | `RB-NTF-FAILED` |
| PDF/Odoo-помилки вище порога, погодженого в повному конфігу | Перевірити Odoo, service account, зв’язок PDF/рахунку/адресата | `RB-NTF-PDF` |
| CRM backlog є, oldest event >2 хв warning / >5 хв critical | Перевірити подію, версію, retry; ownerId невизначений — доступ менеджеру закритий | `RB-NTF-REPLICA` |
| REST p95 >500 мс або 5xx вище погодженої цілі у вікні | Перевірити маршрут, БД і залежності, трасувати за correlationId | `RB-NTF-REST` |

### 4.5. Панелі дашборду

1. SLO доставки за 30 днів, eligible cycles і бюджет помилок.
2. Pending→SMTP p50/p95/p99 і відсоток у межах 5 хв.
3. REST RED за маршрутом.
4. Основна/retry/DLQ черги: глибина, вік, unacked.
5. Outbox pending і oldest age.
6. SMTP success/error/unknown_outcome та latency.
7. `final_failed` за `errorCode` без персональних даних.
8. PDF/Odoo attempts, помилки й latency.
9. CRM replica lag і результати застосування версій/snapshot.
10. Активні алерти й посилання на `RB-NTF-*`.

## 5. Стратегія тестування

| Рівень / ID | Вхід | Очікування |
|---|---|---|
| `UT-NTF-STATE-01/02` | Усі дозволені/заборонені переходи | Дозволені виконуються; заборонені не змінюють стан і побічні ефекти |
| `UT-NTF-DEDUP-01` | Ті самі `triggerOccurrenceId + recipientId + notificationType` | Один логічний notification; ручний resend збільшує `deliveryCycle` у тому самому записі |
| `UT-NTF-TEMPLATE-01` | Зміна використаного шаблону | Стара версія незмінна, створюється нова |
| `UT-NTF-WH-01` | Дозволені/заборонені типи для комірника, з тестовими цінами | Комірник бачить лише три дозволені типи, без цін/сум |
| `UT-NTF-RETRY-01` | Три тимчасові SMTP-відмови | Спроби 0/5/15 хв ±10%; після третьої — `final_failed`, четвертої немає |
| `UT-NTF-RETRY-02` | Постійний SMTP 5xx | `permanent_failure`, `final_failed`, без retry |
| `UT-NTF-WAIT-01` | Shipment не надходить протягом 24 год | `suppressed`; SMTP не викликається |
| `UT-NTF-RESERVE-01` | `order.confirmed`, резерв не з’явився за 15 хв; повтор того самого orderId/version | Один алерт за ключем `orderId+version`; якщо резерв прибув до дедлайну — таймер скасовано |
| `UT-NTF-DLQALERT-01` | DLQ incident, повторні сигнали; після закриття — новий інцидент | Дедуп за `alertId+incidentCycle`; новий cycle дає новий алерт |
| `UT-NTF-REPLICA-01/02` | Старіша/рівна/новіша version; snapshot тієї самої version | Upsert застосовує лише новішу; snapshot ремонтує й аудититься |
| `UT-NTF-EMAIL-01` | Email відсутній | `final_failed/no_recipient_email`; SMTP не викликається |
| `UT-NTF-TEMPLATE-02` | HTML/небезпечне посилання в параметрі | Параметр екранований або відхилений |
| `IT-NTF-EVENT-01/02` | Дублі `(source,event.id)`, конкурентна доставка | Один транзакційний ефект, ACK після commit |
| `IT-NTF-OUTBOX-01/02` | Падіння до worker; передача delivery job | Outbox зберігає версію й параметри, не тіло; рендеринг при відправленні |
| `IT-NTF-QUEUE-01` | Тимчасова помилка та poison/schema error | Обмежені retry; після ліміту DLQ; невалідна схема за правилом ЛР5 |
| `IT-NTF-SMTP-01` | SMTP міг прийняти DATA, worker упав до запису | `final_failed/unknown_outcome`; автоматичного resend немає |
| `IT-NTF-SMTP-02` | Resend для unknown_outcome без/із acknowledgment | Без `true` — 422; із `true` — прийнято, аудит актора й ризику дубля |
| `IT-NTF-RESTORE-01` | Restore плюс SMTP-прийняття після часу копії | Звірити відомі як sent; unknown лишити без auto-retry; replay після звірки |
| `CT-NTF-API-01` | Повний OpenAPI 1.1.0 | Шляхи, operationId, схеми, 401/403/409/422 відповідають контракту |
| `CT-NTF-EVENT-01` | Усі 11 AsyncAPI routing keys | Канали, receive-операції, схеми й приклади узгоджені |
| `SEC-NTF-JWT-01` | Відсутній/невалідний/прострочений JWT, неправильні iss/aud, роль | 401 для відсутнього/невалідного; 403 для валідного без ролі |
| `SEC-NTF-AUTHZ-01/02` | Чужий ownerId, кожна роль/операція | Sales manager — лише ownerId своєї команди; рольова матриця не обходиться |
| `SEC-NTF-LOG-01` | Секретні тестові маркери в email, тілі, JWT | У логах немає маркерів |
| `SEC-NTF-ZAP-01` | Повний OpenAPI у staging, неавторизовані й рольові токени | Перевірка API auth/object access; High/Medium усунути або задокументувати, повторити scan |
| `E2E-NTF-L2C-01` | `deal.won` → order confirmed → shipment → invoice → payment received | Правильні одержувачі, події, audit і correlationId; дублікати не створюють повторних ефектів |
| `E2E-NTF-PDF-01` | PDF account A, адреса account B | Перехресне надсилання заблоковано |
| `PERF-NTF-01` | Сценарій A k6 | Пороги Orders, GET і delivery SLI виконані |
| `RES-NTF-01` | Notifications без модуля 10 хв | За NFR-REL-01 немає втрати/дублювання підтверджених замовлень; backlog відновлено |

Рівні: модульні — CI; інтеграційні з PostgreSQL/RabbitMQ — CI; контрактні — CI сторін; E2E/k6/UAT — staging. Жоден із перелічених тестів у межах цього документа не запускався; це специфікації.

## 6. Навантажувальне тестування k6

### 6.1. Маршрут

Використано маршрут із доступного контрактного зразка Orders: `POST /orders/{orderId}/confirm`, `operationId: confirmOrder`. Перед здачею звірити з персональною ЛР1/OpenAPI, якщо там інша назва.

### 6.2. Сценарії та критерії

| Сценарій | Навантаження / тривалість | Пороги | Pass / fail |
|---|---|---|---|
| **A — baseline** | 30 хв: Orders confirm 4/хв, унікальні замовлення до 20 рядків; паралельно Notifications GET 10/с на 10 000 записів, pageSize 20 | Orders p95≤2 с, p99≤5 с, errors≤0,5%; GET p95≤500 мс, p99≤1 с, 5xx<0,5%; ≥95% pending cycles SMTP accepted за ≤5 хв | Pass лише якщо всі пороги та SLI виконані; інакше fail |
| **B — пік 5×** | 20 підтверджень/подій за хвилину 10 хв, генерувати через Orders для вимірювання його latency; GET зберігається 10/с | Orders/GET у межах порогів A. Backlog delivery jobs зростає не більш як на 10% очікуваних завдань (якщо 1:1 — ≤20 із 200); повертається до baseline за ≤5 хв | Pass якщо межі backlog і latency виконані. Межа — запропонована ціль, підтвердити з власником модуля |
| **C — SMTP outage** | SMTP sandbox недоступний 10 хв; продовжувати 4 підтвердження/хв | Завдання зберігаються; після відновлення втрачених повідомлень немає; auto-duplicate немає. Latency-SLI за outage очікувано порушується | Pass за збереження/відновлення, навіть якщо latency-SLI порушено; fail при втраті або автоматичному дублі |
| **Reliability — модуль відсутній** | Notifications consumer/service зупинений на 10 хв; Orders продовжує 4 підтвердження/хв, потім модуль відновити | NFR-REL-01: немає втрачених/дубльованих підтверджень; накопичена черга оброблена; контрольні ID/кількості узгоджені | Pass за нуль втрат і дублів; інакше fail |

SMTP retry за `DEC-LR6-07` — спроби близько 0/5/15 хв із jitter ±10%. У C доставка після повтору може вийти за п’ятихвилинний SLI; це очікувано й не змінює критерій надійності.

### 6.3. Скелет k6 для A

Підготувати щонайменше 120 унікальних `ORDER_IDS` і відповідних `IDEMPOTENCY_KEYS`; набір Notifications — 10 000 рядків. `TOKEN` передавати через секретне середовище й не логувати.

```javascript
import http from 'k6/http';
import { check } from 'k6';
import exec from 'k6/execution';

const ordersBase = __ENV.ORDERS_BASE;
const notificationsBase = __ENV.NOTIFICATIONS_BASE;
const token = __ENV.TOKEN;
const orderIds = JSON.parse(__ENV.ORDER_IDS || '[]');
const idempotencyKeys = JSON.parse(__ENV.IDEMPOTENCY_KEYS || '[]');

export const options = {
  scenarios: {
    orders_confirm: {
      executor: 'constant-arrival-rate', rate: 4, timeUnit: '1m',
      duration: '30m', preAllocatedVUs: 2, maxVUs: 10, exec: 'confirmOrder',
    },
    notifications_get: {
      executor: 'constant-arrival-rate', rate: 10, timeUnit: '1s',
      duration: '30m', preAllocatedVUs: 20, maxVUs: 80, exec: 'listNotifications',
    },
  },
  thresholds: {
    'http_req_duration{scenario:orders_confirm}': ['p(95)<2000', 'p(99)<5000'],
    'http_req_failed{scenario:orders_confirm}': ['rate<0.005'],
    'http_req_duration{scenario:notifications_get}': ['p(95)<500', 'p(99)<1000'],
    'http_req_failed{scenario:notifications_get}': ['rate<0.005'],
  },
};

const headers = (extra = {}) => ({
  Authorization: `Bearer ${token}`,
  ...extra,
});

export function confirmOrder() {
  const i = exec.scenario.iterationInTest;
  if (!orderIds.length || !idempotencyKeys.length) {
    throw new Error('Provide unique ORDER_IDS and IDEMPOTENCY_KEYS');
  }
  const index = i % orderIds.length;
  const res = http.post(
    `${ordersBase}/orders/${orderIds[index]}/confirm`, null,
    { headers: headers({ 'Idempotency-Key': idempotencyKeys[index] }) }
  );
  check(res, { 'confirmOrder returns 200': r => r.status === 200 });
}

export function listNotifications() {
  const page = (exec.scenario.iterationInTest % 500) + 1;
  const res = http.get(
    `${notificationsBase}/api/v1/notifications?page=${page}&pageSize=20`,
    { headers: headers() }
  );
  check(res, { 'notifications GET returns 200': r => r.status === 200 });
}
```

`http_req_failed` налаштовано строго `<0.005`, трохи суворіше за `≤0,5%`. Delivery SLI зчитується окремо з метрик після прогону: знаменник — усі cycles, що стали `pending`; `waiting` не враховується.

### 6.4. Метрики діагностики

Orders p95/p99/errors; Notifications RED; RabbitMQ depth/unacked/oldest age; outbox/retry/DLQ depth та age; pending→SMTP SLI, SMTP errors/unknown_outcome; worker throughput/prefetch/in-flight; CPU/memory; DB latency, pool і locks; CRM replica lag. Масштабувати worker, змінювати prefetch чи індекси лише після локалізації вузького місця й повторного порівняльного прогону.

## 7. UAT і протокол приймання

| ID | Роль | Передумови й кроки | Очікування | Посилання на ЛР1 |
|---|---|---|---|---|
| `UAT-NTF-01` | Клієнтка — зовнішня одержувачка; worker | Чинний email у CRM-репліці; `inventory.shipment.dispatched`; SMTP sandbox доступний | Один лист із ТТН, без цін; повтор події не створює дубля | `К1`; власний US/AC ID не надано |
| `UAT-NTF-02` | Клієнтка — зовнішня одержувачка; worker | Рахунок і PDF належать клієнту; shipment підтверджений | PDF рахунку надіслано лише правильному адресату; тіло листа ніде не зберігається/не повертається | `К2`; власний US/AC ID не надано |
| `UAT-NTF-03` | `director` | Дані звіту за тестову дату є | Показано прийняті замовлення, відвантаження, дебіторку за визначеннями | `Д1`; власний US/AC ID не надано |
| `UAT-NTF-04` | `sales_manager` команди A | `ownerId` належить команді B; запит журналу/деталей | 403, жодних чужих метаданих | US/AC про обмеження клієнтів — ID не надано |
| `UAT-NTF-05a` | QA/worker | Email відсутній у репліці; є eligible notification | `final_failed/no_recipient_email`; SMTP не викликається | `К1`/`К2`; власний US/AC ID не надано |
| `UAT-NTF-05b` | QA/worker | Email наявний, SMTP повертає постійну 5xx відмову | `permanent_failure`, `final_failed`, без повторів | `К1`/`К2`, `NTF-R4`; власний US/AC ID не надано |
| `UAT-NTF-06` | QA/ІТ, worker | SMTP недоступний 10 хв; події продовжують надходити | Outbox зберігає листи; після відновлення немає втрат/автодублів; latency-SLI очікувано порушено | `NFR-REL-01`, `К1`/`К2`; власний US/AC ID не надано |
| `UAT-NTF-07` | `admin` | `final_failed/errorCode=unknown_outcome` | Без/false ack →422; з true — resend прийнято, ризик та актор аудитуються | `DEC-LR6-04/05`; US/AC не надано |

### Протокол

| ID | Результат | Зауваження | Класифікація |
|---|---|---|---|
| UAT-NTF-01 | Не виконано (проєктне приймання) |  | Не оцінено |
| UAT-NTF-02 | Не виконано (проєктне приймання) |  | Не оцінено |
| UAT-NTF-03 | Не виконано (проєктне приймання) |  | Не оцінено |
| UAT-NTF-04 | Не виконано (проєктне приймання) |  | Не оцінено |
| UAT-NTF-05a | Не виконано (проєктне приймання) |  | Не оцінено |
| UAT-NTF-05b | Не виконано (проєктне приймання) |  | Не оцінено |
| UAT-NTF-06 | Не виконано (проєктне приймання) |  | Не оцінено |
| UAT-NTF-07 | Не виконано (проєктне приймання) |  | Не оцінено |

**Блокує реліз:** порушення безпеки/приватності, чужий адресат або PDF, доступ до чужих даних, втрата/дублювання бізнес-ефекту, авто-resend при `unknown_outcome`, невиконаний блокувальний NFR. **Не блокує:** косметичне зауваження або проблема з безпечним обхідним шляхом без впливу на дані, гроші, відвантаження чи безпеку. Критичність виставляється після фактичного приймання.

## 8. Супровід, зміни та go/no-go

### 8.1. Runbook здоров’я — `RB-NTF-HEALTH`

1. Перевірити `/health`; 200 свідчить лише про відповідь процесу.
2. Перевірити RabbitMQ main/retry/DLQ depth, unacked і oldest age.
3. Перевірити outbox pending/oldest age, consumer і worker leases.
4. Перевірити CRM replica backlog/версії; ownerId невизначений — менеджерський доступ закритий.
5. Перевірити SMTP/PDF метрики, `final_failed`, unknown_outcome та активні алерти.

### 8.2. Збої та runbook-и

**SMTP — `RB-NTF-SMTP`**

1. Перевірити errors, backlog, коди SMTP, TLS/auth і стан провайдера без логування PII.
2. Відрізнити тимчасову відмову від постійної та можливого прийняття DATA.
3. Тимчасові помилки повторювати за 0/5/15 хв ±10%; permanent failure — без retry.
4. `unknown_outcome` лишити `final_failed`, не повторювати автоматично; звірити журнал провайдера.
5. Після відновлення перевірити контрольну доставку, backlog і audit; ручний resend — тільки з підтвердженням ризику.

**DLQ — `RB-NTF-DLQ`**

1. Перевірити depth/age, `source`, event type, схему, причину і кількість спроб.
2. Класифікувати тимчасову помилку, poison message чи контрактну невідповідність.
3. Виправити причину; не запускати нескінченний цикл replay.
4. Погоджено replay виконати з дедуплікацією та аудитом.
5. Переконатися, що повідомлення застосоване один раз і DLQ зменшилась.

**PDF/Odoo — `RB-NTF-PDF`**

1. Перевірити Odoo latency/errors і service account.
2. Перевірити відповідність рахунку `accountId` та клієнту.
3. Перевірити формат/розмір PDF без виведення його вмісту.
4. Не надсилати неперевірений або чужий документ.
5. Виконати контрольне отримання та перевірити доставку sandbox.

**Outbox — `RB-NTF-OUTBOX`**

1. Перевірити oldest age (warning >2 хв, critical >5 хв) і pending count.
2. Перевірити worker, lease, DB locks/connections і SMTP.
3. Визначити цикл та errorCode; `unknown_outcome` не автоповторювати.
4. Після усунення причини відновити worker із чинною дедуплікацією.
5. Переконатися, що backlog зменшується й SMTP-прийняті листи не дублюються.

**`final_failed` — `RB-NTF-FAILED`**

1. Згрупувати записи за errorCode і часом.
2. `no_recipient_email` — перевірити CRM; `permanent_failure` — адресу; `unknown_outcome` — SMTP журнал.
3. Не повторювати невідомий результат автоматично.
4. Ручний resend тільки admin із ризик-confirmation і аудитом.
5. Перевірити кінцевий стан та закрити/ескалювати інцидент без перегляду тіла.

**CRM-репліка — `RB-NTF-REPLICA`**

1. Перевірити backlog, oldest event age, source/type/version.
2. Звичайну подію застосовувати лише при новішій version.
3. Для repair використати `crm.account.snapshot`, включно з тією самою version; аудитувати.
4. До підтвердження ownerId доступ менеджера закритий.
5. Перевірити replica freshness, queue і team predicate.

**REST — `RB-NTF-REST`**

1. Перевірити RED за маршрутом: rate, p95/p99, 5xx/timeouts.
2. Трасувати за correlationId, без пошуку за email/тілом/токеном.
3. Перевірити DB pool, locks, slow queries і залежності.
4. Переконатися, що ACL і data filters не вимкнені для діагностики.
5. Перевірити контрольний запит, метрики та відсутність чужих даних після відновлення.

### 8.3. Повна втрата середовища — `RB-NTF-RESTORE`

1. Оголосити відновлення, зупинити consumer/worker і зафіксувати ціль відновлення.
2. Відновити схему з перевіреної копії в окрему БД; перевірити кількості, контрольні суми й версію міграції.
3. Відновити конфігурацію/секрети з джерела ЛР4; exact source/процедура ЛР4 не надані, не вигадувати.
4. Відновити Keycloak realm `kavohub`, ролі та клієнтів із затверджених артефактів ЛР4; перевірити issuer/audience і Odoo service account.
5. Перевірити sending/outbox/processed_events; звірити SMTP acceptance після часу копії за `notificationId` або occurrence key.
6. Відомі SMTP-прийняття відновити як sent разом із notification, ключем дедуплікації й processed_events; unknown лишити `final_failed/unknown_outcome` без автоповтору.
7. Не запускати replay/worker до завершення звірки; після — запустити consumer, перевірити backlog і обмежено ввімкнути worker.
8. Перевірити `/health`, репліку, outbox, метрики, ReportSnapshot, аудит; записати фактичні RPO/RTO.

Параметри ЛР5: RPO 1 год за наявності базових копій, WAL/PITR, контролю lag і retention; без PITR — RPO 24 год за щоденного дампу (прийнятий ризик, потребує погодження). RTO 4 год — припущення, перевірити drill. План: щоденна копія схеми в зовнішньому зашифрованому сховищі, retention 30 днів; restore drill щомісяця на staging. Це план, не факт підтвердженого бекапу.

### 8.4. Процес змін API/подій і CHANGELOG

1. Записати причину, власника, споживачів, вплив на дані/права/черги й план сумісності.
2. Оновити OpenAPI/AsyncAPI, приклади та версію; отримати перевірку споживача до реалізації.
3. Запустити контрактні тести всіх сторін і погодити mock-сценарії.
4. Несумісну зміну випускати з міграційним періодом і порядком deployment producer/consumer; старе поле/подію не видаляти до підтвердженого переходу.
5. Міграції БД проводити з expand/contract і перевіреним rollback.
6. У `CHANGELOG.md` фіксувати дату, версію, Added/Changed/Fixed/Deprecated/Removed, consumer impact, міграцію та rollback.

### 8.5. Go/no-go

| Критерій | Джерело перевірки | Поточний стан |
|---|---|---|
| Немає блокувальних UAT-дефектів | Протокол UAT | UAT не виконано |
| `NFR-PERF-01` пройдено | k6 A, Orders p95/p99/errors | Результату немає |
| Пік B і backlog у межах погодженої цілі | k6 B, RabbitMQ/outbox | Результату немає; межа backlog запропонована |
| SMTP outage без втрат/автодублів | k6 C, outbox, SMTP reconciliation | Результату немає |
| `NFR-REL-01` перевірено окремим 10-хв outage | `RES-NTF-01` | Результату немає |
| Алерти й runbook перевірені | Тести алертів, `RB-NTF-*` | Результату немає |
| Бекап restore перевірений у межах RPO/RTO | Restore drill, ЛР5 | Не підтверджено; RPO/RTO мають припущення |
| План відкату є й відпрацьований | План відкату з ЛР4 | Факти ЛР4 — припущення, документ/результат не надано |
| Повні `openapi.yaml` 1.1.0 і `asyncapi.yaml` 1.1.0 валідні | Файли/звіт валідатора | За наданим статусом валідні; не погоджені з Orders (`Q-INT-01`) |
| Keycloak/секрети відновлюються за процедурою | Артефакти ЛР4 | Не підтверджено |

**Рішення: NO-GO для релізу 1.0.** Причини: не виконані UAT, k6 і reliability/restore перевірки; не підтверджені факти ЛР4 про rollback і секрети; контракти не погоджені з Orders за `Q-INT-01`.

### 8.6. Відкриті ризики

- `Q-INT-01`: Orders не погодив контракт/передумови ownerId та інтеграційну взаємодію.
- Фактичний план rollback і джерело секретів/Keycloak з ЛР4 не підтверджені.
- RPO 1 год залежить від WAL/PITR; RPO 24 год без PITR є прийнятим ризиком до погодження; RTO 4 год не підтверджено drill.
- `unknown_outcome` може дати фізичний дубль при ручному resend, якщо SMTP вже прийняв DATA.
- Паузи 5 і 10 хв (спроби 0/5/15) означають, що повторний лист порушить SLI ≤5 хв; більше 5% таких cycles зламають SLO 95%.
- `sent` — SMTP acceptance, не підтвердження inbox; bounce/DSN залежать від провайдера.
- Помилка ownerId у джерелі CRM або відставання репліки закриє менеджеру доступ (fail closed), але може тимчасово блокувати роботу.
- PDF залежить від доступності Odoo та коректної прив’язки рахунку до account.
- Перелік дев’яти базових routing key має бути звірений із повним AsyncAPI; дев’ять назв не дублюються в цьому зведеному документі.
- UAT/k6/security/restore/alert tests описані як специфікації; фактичних результатів немає.

## 9. Журнал рішень, припущення, питання та самоперевірка

### 9.1. Нові рішення ЛР6

| ID | Назва | Рішення |
|---|---|---|
| `DEC-LR6-01` | Джерело адреси одержувача | CRM-репліка з `crm.account.upserted`/snapshot; замінює `DEC-011`, `ASM-01`, `Q-INT-02`. Без email — `final_failed/no_recipient_email`, SMTP не викликається |
| `DEC-LR6-02` | Повний набір підписок Notifications | 9 підписок ЛР3 + 2 CRM-підписки `crm.account.upserted`, `crm.account.snapshot` = 11 |
| `DEC-LR6-03` | Канонічний ідентифікатор account | `customerId` і `accountId` — одна сутність; контракт лишає `accountId` |
| `DEC-LR6-04` | Невизначений результат SMTP | Замінює `RES-10` і частину ADR-0005; без нового стану: `final_failed/errorCode=unknown_outcome`, без автоповтору; ручний resend з підтвердженням ризику й аудитом |
| `DEC-LR6-05` | Підтвердження ризику для resend | У `POST /notifications/{id}/resend` є необов’язковий boolean `acknowledgeDuplicateRisk`; для unknown_outcome обов’язковий `true`, інакше 422 |
| `DEC-LR6-06` | Доступ admin до inactive-renters | Admin прибраний із `GET /reports/inactive-renters`; дозволені director і manager за командним предикатом |
| `DEC-LR6-07` | Наростальна SMTP-пауза | Пауза 5 хв, потім 10 хв, jitter ±10%, 3 спроби 0/5/15; потім `final_failed`; оновлює `RES-01` і `UT-NTF-RETRY-01` |

### 9.2. Припущення

- REST p95 ≤500 мс — локальне SLO Notifications, не безпосередня вимога ЛР1.
- Навантаження GET 10/с, dataset 10 000 і backlog межа B ≤10% очікуваних delivery jobs — тестові цілі для погодження.
- Outbox/backoff параметри, SMTP reconciliation, доступність журналу провайдера й replay джерел залежать від реального середовища.
- RPO 1 год потребує PITR/WAL; інакше RPO 24 год. RTO 4 год — до перевірки.
- Факти про rollback, deployment, secret store, Keycloak restore та production thresholds з ЛР4 не надані й не вигадуються.

### 9.3. Відкриті питання

1. Які точні `US/AC` Notifications у персональній ЛР1 відповідають `К1`, `К2`, `Д1`, доступу та помилковому email?
2. Які саме дев’ять базових routing key у повному AsyncAPI ЛР3; чи всі 11 погоджені з consumer-командами?
3. Як Orders підтверджує `Q-INT-01` і стабільний `ownerId` у репліці CRM?
4. Який затверджений secret store/rollback/Keycloak restore процес у ЛР4?
5. Чи погоджено RPO/RTO, restore drill, PDF/Odoo error thresholds і SMTP bounce/DSN?
6. Хто має право ручного resend, як фіксується причина та скільки зберігаються audit records?

### 9.4. Самоперевірка за вимогами ЛР6

| Вимога завдання | Де виконано | Статус |
|---|---|---|
| STRIDE, ≥6 загроз, контролі й залишкові ризики | 3.1 | Є; якісні оцінки попередні |
| Матриця ролей, JWT, service account, offboarding, 401/403, ZAP | 3.2–3.3, 5 | Є як проєкт і тест-специфікація |
| Логи, метрики, SLO, dashboard, alerts з діями/runbook | 4 | Є |
| Unit/integration/contract/e2e/security/UAT test strategy | 5, 7 | Є; тести не запускались |
| k6 проти NFR із критеріями | 6 | Є сценарії й скелет A; прогін не виконаний |
| UAT ≥6, позитивні/негативні/збій і протокол | 7 | 8 сценаріїв; проєктне приймання не виконано |
| Runbook, restore, зміни, go/no-go | 8 | Є; факти ЛР4 і restore drill не підтверджені |
| Рішення та ризики | 2, 8.6, 9.1–9.3 | Є; релізне рішення NO-GO |
| Контрольні питання ≥5 та робота з ШІ | 9.5–9.6 | Є; посилання на діалог треба додати |

### 9.5. Контрольні питання й відповіді

1. **Що перевіряє Notifications у JWT?** Підпис, `iss`, `aud`, `exp` і роль; лише підпис не гарантує, що токен виданий довіреним issuer, призначений цьому API та має потрібні права.
2. **Чим відрізняються 401 і 403?** 401 — токена немає або він невалідний/прострочений; 403 — токен валідний, але ролі чи доступу до запису немає.
3. **Чому manager-фільтра недостатньо зробити роллю?** Роль визначає тип користувача, а доступ до конкретного запису — `ownerId` у CRM-репліці. Предикат застосовується на сервері до фільтрів і пагінації.
4. **Як виявляється дубль події?** `(source,event.id)` записується транзакційно з бізнес-ефектом; notification додатково дедуплікується за `triggerOccurrenceId + recipientId + notificationType`.
5. **Що відбувається при `unknown_outcome`?** SMTP міг прийняти DATA, але результат невідомий. Стан `final_failed`, код `unknown_outcome`, автоматичного resend немає; ручний resend вимагає acknowledgment ризику й аудиту.
6. **Чому outbox не гарантує exactly-once лист?** Він зберігає завдання, але SMTP — зовнішня неатомарна дія. Падіння після прийняття DATA лишає невідомий результат; дедуплікація зменшує, але не усуває фізичний дубль при ручному повторі.
7. **Як вимірюється delivery SLI?** Від переходу delivery cycle в `pending` до SMTP acceptance; `waiting` виключений, усі cycles, що стали pending, лишаються у знаменнику, включно з `final_failed` і `unknown_outcome`.
8. **Чи є `sent` гарантією inbox?** Ні. Це лише SMTP acceptance; inbox/bounce підтверджуються тільки за наявності окремої інтеграції провайдера.
9. **Чому retry 0/5/15 конфліктує з 5-хвилинним SLO?** Будь-який успішний повтор після п’ятихвилинної паузи вже запізнюється відносно SLI; якщо таких cycles більше 5%, 95%-й SLO не виконується.
10. **Що перевіряє окремий 10-хвилинний reliability-тест?** Під час недоступності Notifications підтвердження й події не губляться; після відновлення немає повторного бізнес-ефекту та черга обробляється.

### 9.6. Робота з ШІ-асистентом

ШІ-асистент допоміг сформувати таблицю простежуваності, рецензувати STRIDE і матрицю доступу, визначити SLI/метрики/алерти, скласти тест-специфікації, UAT, k6-план, runbook-и та критерії go/no-go. Студент прийняв рішення `DEC-LR6-01…07` і зберіг NO-GO через відсутні результати перевірок та непогоджений `Q-INT-01`.

Точні `US/AC` не вигадувалися, оскільки замість списку в чаті надійшов заповнювач `[вставте список]`. Факти ЛР4, що не були надані, позначені як припущення/відкриті питання. Тести не запускалися; цей документ містить проєктні специфікації. Посилання/експорт діалогу: `<додати>`.
