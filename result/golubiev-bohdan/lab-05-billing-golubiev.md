# ЛР5. Дані КПС: узгодженість, міграція та аналітика — Billing

## 1. Узгодженість: outbox і сага

### 1.1. Вихідні рішення

Billing зберігає власні рахунки, платежі, розподіли платежів і кредит-ноти; Odoo є зовнішнім бухгалтерським контуром. Видача рахунку та запис відповідної події в outbox відбуваються в одній транзакції PostgreSQL. Синхронізація з Odoo асинхронна, має довговічний стан і не повинна створювати дубль після неоднозначного timeout. Вхідні повідомлення обробляються через inbox; повтори дедуплікуються за `eventId`, а повторна поставка — також за `shipmentId`.

Цей розділ продовжує контракти ЛР3. Події `billing.invoice.payment_status_changed` і `billing.credit_note.issued` у ЛР3 були позначені як пропозиції до погодження з Orders. Нові події про реєстрацію платежу, allocation та невдале зіставлення також є зміною контракту: перед інтеграційним використанням їх потрібно внести до AsyncAPI/каталогу подій і погодити зі споживачами. Подія про невдале зіставлення не повинна розкривати зайві банківські чи персональні дані.

### 1.2. Таблиця `billing.outbox`

Один рядок відповідає одному незмінному конверту події. Повторна публікація використовує ті самі `id`, `event_type`, `payload` і `correlation_id`; змінюється лише технічний стан доставки.

| Поле | Тип | Обмеження / призначення |
|---|---|---|
| `id` | `uuid` | PK; дорівнює `id` конверта події й не змінюється при повторній публікації |
| `event_type` | `text` | NOT NULL; версійований тип, наприклад `billing.invoice.issued` |
| `aggregate_type` | `text` | NOT NULL; `invoice`, `payment` або `credit_note` |
| `aggregate_id` | `text` | NOT NULL; ID сутності Billing |
| `aggregate_version` | `bigint` | NOT NULL; монотонна версія агрегату для виявлення пропуску/застарілої події |
| `recovery_epoch` | `bigint` | NOT NULL DEFAULT 0; незалежна монотонна епоха Billing, що не відкочується разом із PITR; споживачі порівнюють пару `(recovery_epoch, aggregate_version)` |
| `occurred_at` | `timestamptz` | NOT NULL; час бізнес-зміни в UTC |
| `correlation_id` | `uuid` | NOT NULL; наскрізний ID сценарію з envelope ЛР3 |
| `causation_id` | `uuid` | NULL; ID вхідної події або команди, що спричинила зміну |
| `payload` | `jsonb` | NOT NULL; повний envelope, включно з `specversion`, `source`, `type`, `time`, `correlationId`, `dataschema`, `data` |
| `created_at` | `timestamptz` | NOT NULL DEFAULT `now()`; час запису outbox |
| `available_at` | `timestamptz` | NOT NULL DEFAULT `now()`; не раніше цього часу дозволено наступну спробу |
| `attempt_count` | `integer` | NOT NULL DEFAULT 0, CHECK `>= 0`; кількість спроб публікації |
| `locked_by` | `text` | NULL; ідентифікатор екземпляра relay, що тимчасово орендував рядок |
| `locked_until` | `timestamptz` | NULL; завершення lease; протермінований lease може бути захоплений повторно |
| `published_at` | `timestamptz` | NULL до підтвердженої публікації; час publisher confirm |
| `last_error` | `text` | NULL; скорочена технічна причина останньої помилки без секретів/персональних даних |
| `dead_lettered_at` | `timestamptz` | NULL; час переведення в ручний розбір після вичерпання політики повторів |
| `superseded_at` | `timestamptz` | NULL; використовується лише після контрольованого recovery для застарілої події, яку замінив snapshot/reconciliation event |
| `superseded_by` | `uuid` | NULL; ID нового recovery event; payload старого рядка лишається незмінним |

Ключові індекси:

```sql
CREATE INDEX billing_outbox_ready
  ON billing.outbox (available_at, created_at)
  WHERE published_at IS NULL AND dead_lettered_at IS NULL AND superseded_at IS NULL;

CREATE INDEX billing_outbox_aggregate_version
  ON billing.outbox (aggregate_type, aggregate_id, recovery_epoch, aggregate_version);
```

Lease-поля утворюють пару: обидва NULL означають вільний запис; обидва заповнені — активний lease. Умовна перевірка `locked_until < now()` дозволяє повернути роботу в пул після аварійного завершення власника lease. `recovery_epoch` береться з незалежного control/recovery ledger при створенні події; після rewind ledger збільшується до поновлення relay. `superseded_*` заповнюються лише окремою аудійованою recovery-операцією; звичайний relay не публікує такі рядки.

`aggregate_version` унікальним не є: одна транзакція може створити кілька різних подій одного агрегату з однією версією, якщо це передбачено контрактом. Схема не зберігає секретів Odoo чи банківських реквізитів у `last_error`. Outbox-події не редагуються після commit; помилкову бізнес-подію виправляють новою подією/компенсацією, а не переписуванням історії.

#### Події Billing, що проходять через outbox

| Бізнес-зміна | Тип події | Момент запису в outbox і суттєві дані |
|---|---|---|
| Видача рахунку | `billing.invoice.issued` | Транзакційно з issue, номером Billing і зміною invoice state. Відображає локальну видачу; Odoo sync може бути `pending` |
| Видача кредит-ноти до проведеного рахунку | `billing.credit_note.issued` | Транзакційно з випуском кредит-ноти; посилання на invoice, причина, сума/валюта. Якщо створення чернетки є окремим видимим бізнес-фактом, для нього потрібен окремий контракт; ця подія означає вже виданий документ |
| Реєстрація отриманого платежу | `billing.payment.registered` **(нова пропозиція)** | Після імпорту/реєстрації платежу, до зіставлення; `paymentId`, дата, сума, валюта, безпечний зовнішній reference або його масковане/хешоване подання |
| Зіставлення платежу з рахунком | `billing.payment.received` **(канонічна назва з ЛР3)** | Після commit підтвердженого бухгалтером allocation; `paymentId`, набір `invoiceId` та сум розподілу, версії рахунків |
| Платіж не вдалося зіставити | `billing.payment.unmatched` **(нова пропозиція)** | Після переведення платежу в чергу ручного розгляду; ID платежу, причина/код стану, час і correlation. Не включати повний текст призначення без потреби |
| Зміна статусу оплати рахунку | `billing.invoice.payment_status_changed` | Після зміни `unpaid` / `partially_paid` / `paid` (або визначених доменом станів); `invoiceId`, старий/новий статус, залишок, `invoiceVersion`. Подія була пропозицією для погодження в ЛР3 |

**Зафіксоване рішення щодо сумісності:** `billing.payment.received` залишається єдиною канонічною подією підтвердженого розподілу, відповідно до ЛР3. `billing.payment.allocated` є застарілою назвою/alias лише для документації та перехідного читання старих контрактів; Billing її не публікує. Споживачі переходять на `billing.payment.received`, а стару назву можна прибрати лише після погодженого періоду сумісності. `billing.payment.registered` лишається окремою подією про реєстрацію до зіставлення.

### 1.3. Проєкт алгоритму ретранслятора

Початкові параметри проєкту: опитування кожні **500 мс**, пачка до **100 записів**. Це конфігуровані стартові значення, які слід перевірити навантажувальним/інтеграційним прогоном; вони не є виміряною характеристикою production.

1. Екземпляр relay відкриває коротку транзакцію й захоплює до 100 готових рядків атомарним `SELECT … FOR UPDATE SKIP LOCKED` із подальшим `UPDATE`: встановлює `locked_by = <instance_id>`, `locked_until = now() + 30 seconds`, збільшує `attempt_count` і повертає payload через `RETURNING`. Умова відбору включає вільний або протермінований lease та `superseded_at IS NULL`. Транзакція комітиться після запису lease; саме lease, а не row lock, захищає пачку під час публікації.
2. Публікація виконується поза DB-транзакцією. Якщо пачка не завершилась за lease, екземпляр поновлює lease лише для власних ще не опублікованих рядків. Після падіння екземпляра інший relay зможе забрати їх після `locked_until`; довший timeout не блокує чергу назавжди.
3. Для кожного рядка опублікувати незмінний persistent message у durable exchange `kavohub.events` з routing key `event_type`, `message_id = id`, `correlation_id = correlation_id` та envelope headers. Увімкнути publisher confirms і перевіряти mandatory return, щоб повідомлення без маршруту не вважалося успішним.
4. Лише після позитивного confirm у короткій DB-транзакції встановити `published_at`, очистити `last_error` і звільнити lease (`locked_by = NULL`, `locked_until = NULL`), з умовою `id = … AND locked_by = <instance_id> AND published_at IS NULL`. Якщо lease вже перехоплено, старий власник не змінює рядок; повторна публікація безпечна за незмінним event ID.
5. Якщо confirm не отримано або з'єднання втрачено, вважати результат неоднозначним: не позначати подію опублікованою; записати безпечний `last_error`, призначити `available_at` із експоненційним backoff і jitter (наприклад, 1, 2, 4, 8 секунд із верхньою межею 5 хвилин) та звільнити lease умовним update за `locked_by`. Та сама подія повториться з тим самим ID; inbox споживачів усуває повторний бізнес-ефект.
6. Після встановленого ліміту/віку retry перевести запис у `dead_lettered_at`, створити alert і звільнити lease; запис лишається для ручного розбору/replay. Payload не видаляється й не змінюється. Replay дозволений оператору після усунення причини, зі збереженням event ID та записом дії в аудит.
7. Вимірювати кількість і вік неопублікованих записів, кількість повторів, DLQ, активні/протерміновані lease, час від `created_at` до confirm і помилки broker. Alert потрібен, коли backlog зростає, oldest unpublished перевищив погоджений поріг або lease часто протерміновуються.
8. Опубліковані рядки зберігати для аудиту/діагностики протягом погодженого строку, після чого архівувати або очищати пакетно. Очищення не торкається unpublished/dead-lettered рядків; строк узгоджується з політикою зберігання аудиту й відновлення.

Подвійна публікація можлива, якщо RabbitMQ підтвердив повідомлення, але процес упав до запису `published_at`. Це очікувана семантика at-least-once, а не дефект: споживач дедуплікує за `eventId`, inbox і бізнес-зміна комітяться атомарно, ACK від споживача надсилається лише після commit.

### 1.4. ADR-05-01: координація саги виконання замовлення

**Статус:** обрано для проєкту — хореографія; міжмодульне погодження з Orders та Inventory ще потрібне.

**Контекст.** У ЛР3 уже закладено, що Billing сам споживає `inventory.shipment.dispatched` і виставляє рахунок, а також споживає `orders.order.cancelled` і за станом рахунку вирішує, чи скасувати draft, створити задачу бухгалтеру або випустити кредит-ноту. У ЛР2 Billing видає локальний рахунок і синхронізується з Odoo окремо. Тому перенесення рішень Billing до центрального координатора змінює наявну межу відповідальності.

| Варіант | Як працює | Переваги | Наслідки / ризики для Billing та системи |
|---|---|---|---|
| **A. Хореографія — обрано** | Orders публікує `orders.order.confirmed`/`orders.order.cancelled`; Inventory резервує й видає `inventory.shipment.dispatched`; Billing сам реагує на shipment і cancellation. Модулі публікують наступні факти через власний outbox | Відповідає контрактам ЛР3 і межам власності; немає центрального компонента-координатора; Billing контролює invoice, кредит-ноту й асинхронний Odoo sync | Наскрізний стан саги треба відновлювати з подій/кореляції; складніше побачити загальну картину й керувати тайм-аутами; необхідні idempotency, версії, компенсації, моніторинг і узгоджений каталог подій. Для cancellation, що прийшов до shipment, Billing має перевірити актуальний стан замовлення/подій і не виставити рахунок за скасовану поставку |
| **B. Оркестрація Orders** | Orders зберігає стан саги, видає команди Inventory/Billing і приймає результати; Billing виконує `IssueInvoice` після команди координатора та `CreateCreditNote` після погодженого кроку компенсації | Централізоване бачення стану, тайм-аутів і ручного відновлення; зрозуміліша послідовність для довгого процесу; простіше показати, на якому кроці застрягло замовлення | Orders стає критичним координатором і має зберігати/відновлювати стан саги; додаються command/reply контракти, retry та deduplication команд; затримка/недоступність Orders може затримати Billing навіть коли shipment уже відбувся. Billing усе одно має гарантувати локальну ідемпотентність, захищати issued invoice від редагування, а Odoo sync лишається окремою асинхронною інтеграцією |

**Рішення.** Для поточної версії обирається хореографія, оскільки вже визначені вхідні події та власні рішення Billing. Billing не видає рахунок лише через факт підтвердження замовлення: тригер — `inventory.shipment.dispatched`, з перевіркою shipment-scoped рядків/цінового snapshot і унікальності `shipmentId`. На `orders.order.cancelled` Billing скасовує пов'язаний draft без номера; для виданого/частково оплаченого/оплаченого рахунку не переписує історію, а застосовує погоджене правило коригування (кредит-нота або ручний розгляд за доменними умовами). У разі фактичного випуску кредит-ноти вона є компенсаційним документом, а не видаленням рахунку. Це узгодити з попереднім формулюванням ЛР5 «кредит-нота на повну суму»: воно не повинно автоматично застосовуватися до частково оплаченого рахунку без бухгалтерського правила.

**Умови перегляду ADR.** Перейти до оркестрації варто, якщо кількість кроків/тайм-аутів і ручних ескалацій зросте настільки, що командам потрібне централізоване керування; якщо бізнес вимагає єдиного відновлюваного статусу саги; або якщо подієва хореографія створює неузгоджені правила компенсації. Рішення потребуватиме нових командних контрактів і узгодження Orders, Inventory та Billing.

#### Позиції команд і масштабування

- **Orders (позиція для міжмодульного погодження):** хореографія зберігає наявний контракт і не робить Orders центральною точкою відмови. Orders має зберігати свою локальну історію станів і correlation; якщо процес виросте до приблизно 15 кроків із тайм-аутами та альтернативними гілками, відстежити повний прогрес подіями стане складніше. Тоді Orders пропонує перейти до оркестратора або додати окрему saga projection/monitor, не переносячи доменне володіння рахунками з Billing.
- **Inventory (позиція для міжмодульного погодження):** хореографія відповідає поточному контракту: резерв і відвантаження належать Inventory; після `shipment.dispatched` компенсація резерву вже неможлива, потрібен процес повернення. Для 15 кроків збільшаться число підписок, версій і залежностей від порядку подій, тому Inventory підтримує явний coordinator/status monitor, якщо зростуть ручні інциденти; команда не погоджує команд, що дозволяють Billing напряму керувати складським станом.

Це архітектурні позиції, які треба підтвердити у відповідних команд, а не вже отримані цитати стейкхолдерів. У хореографії завислу сагу виявляти через `correlationId`/`orderId` у структурованих логах і звітній проєкції: очікувані переходи та SLA для кожного кроку, метрики віку останньої події й незакритих shipment/invoice/cancellation, alert на перевищення timeout, а також періодичне звіряння стану Orders, Inventory і Billing. DLQ, outbox backlog та `odooSyncStatus=pending` є окремими сигналами, не заміною бізнес-моніторингу саги.

#### Свідоме уточнення правила кредит-ноти

Вихідний сценарій ЛР5 §5.1 каже «кредит-нота на повну суму» після `orders.order.cancelled`. Для Billing це не можна застосовувати безумовно до будь-якого стану: чернетка скасовується без номера; issued, partially paid або paid рахунок не переписується; якщо рахунок уже виданий, випадок проходить перевірку бухгалтером. У цій роботі приймається як **проєктне уточнення**: повна кредит-нота автоматично допускається лише для виданого рахунку без отриманих/розподілених оплат і за підтвердженої відповідності cancellation; для частково чи повністю оплаченого рахунку — manual review, а сума кредит-ноти та доля отриманих коштів визначаються бухгалтером. Це свідоме обмеження автоматичної поведінки порівняно з узагальненим прикладом §5.1, зумовлене інваріантами незмінності рахунку та окремого обліку оплат. Потребує підтвердження Наталією Шевчук.

### 1.5. Діаграма саги (хореографія)

```mermaid
sequenceDiagram
    autonumber
    participant C as Клієнт/менеджер
    participant O as Orders
    participant I as Inventory
    participant B as Billing
    participant Q as RabbitMQ
    participant D as Odoo
    participant A as Бухгалтер

    C->>O: Підтвердити замовлення
    O->>O: Зберегти confirmed + outbox в одній транзакції
    O-->>Q: orders.order.confirmed
    Q-->>I: orders.order.confirmed
    I->>I: Зарезервувати товар (ідемпотентно за orderId)

    alt Резерв не вдався
        I-->>Q: inventory.stock.reservation_failed
        Q-->>O: inventory.stock.reservation_failed
        O->>O: Перевести замовлення в on_hold; сповістити менеджера
        Note over O,I: Команда може скасувати або повторно підтвердити
    else Резерв успішний
        Note over I: Успіх резерву — внутрішній стан Inventory; окрема success-подія не додається до каталогу без погодження
        I->>I: Комплектувати та відвантажити
        Note over I: Точка неповернення: після відвантаження — лише процес повернення
        I->>I: Commit shipment + outbox
        I-->>Q: inventory.shipment.dispatched
        Q-->>B: inventory.shipment.dispatched
        B->>B: Inbox dedup + перевірка snapshot/версії + UNIQUE(shipmentId)
        B->>B: Видати invoice + billing.invoice.issued в одній транзакції
        B-->>Q: billing.invoice.issued
        B->>D: Асинхронно синхронізувати рахунок (idempotent lookup)
        alt Odoo доступна
            D-->>B: Підтвердження / Odoo journal number
            B->>B: Позначити sync як synced
        else Odoo недоступна або timeout
            B->>B: Залишити sync pending; retry без повторного issue
        end
    end

    opt Замовлення скасовано до відвантаження
        O->>O: Commit cancellation + outbox
        O-->>Q: orders.order.cancelled
        Q-->>I: orders.order.cancelled
        I->>I: Якщо резерв активний — зняти його (компенсація)
        Q-->>B: orders.order.cancelled
        B->>B: Inbox dedup; перевірити стан рахунку та shipment
        alt Рахунок ще draft
            B->>B: Скасувати draft без видачі номера
        else Рахунок уже виданий, не оплачений і cancellation підтверджено
            B->>B: Створити й видати кредит-ноту + outbox атомарно
            B-->>Q: billing.credit_note.issued
            B->>D: Передати кредит-ноту в Odoo з idempotent lookup
        else Є оплата, відвантаження або неоднозначний стан
            B->>A: Створити manual review; не змінювати issued invoice
        end
    end

    opt Скасування отримано після inventory.shipment.dispatched
        O->>O: Commit cancellation + outbox
        O-->>Q: orders.order.cancelled
        Q-->>I: orders.order.cancelled
        I->>I: Активного резерву вже немає; не виконувати release
        I->>I: Повернення товару — окремий процес із власними подіями
        Q-->>B: orders.order.cancelled
        B->>B: Не трактувати cancellation як автоматичне анулювання shipment/invoice
        B->>A: Передати на ручне рішення щодо повернення/кредит-ноти
    end

    A->>B: Підтвердити allocation платежу
    B->>B: Записати allocation + зміну invoice status + outbox атомарно
    B-->>Q: billing.payment.received (канонічна подія allocation)
    B-->>Q: billing.invoice.payment_status_changed
```

**Примітка до діаграми.** Схема показує хореографію, а не синхронну розподілену транзакцію. Кожен модуль фіксує власну зміну та outbox локально; доставка at-least-once, обробка ідемпотентна. Позитивний резерв залишається внутрішнім станом Inventory, бо відповідної success-події в каталозі немає; Inventory публікує наявний `inventory.stock.reservation_failed` лише при невдачі. Подія `orders.order.cancelled` після відвантаження не звільняє резерв: запускається окремий процес повернення й ручний розгляд Billing.

## 2. Сценарії збою та тест-специфікації

Наведені нижче тести є специфікаціями для майбутньої реалізації, їх не запускаємо в межах цієї лабораторної. У кожному сценарії повторна доставка допускається (at-least-once), але повторний бізнес-ефект — ні. Для всіх алертів потрібні labels `environment`, `service`, `event_type`/`sync_target`; не додавати до labels рахунок, клієнта, ЄДРПОУ або інші висококардинальні чи персональні значення. `correlationId` і ID сутностей зберігаються у захищених структурованих логах.

### SC-BIL-01. Odoo недоступна під час передачі рахунку

| Поле | Специфікація |
|---|---|
| **Передумови** | Shipment відвантажений; Billing прийняв `inventory.shipment.dispatched`; є валідний Orders pricing snapshot. Issue рахунку та `billing.invoice.issued` закомічені локально; створене довговічне Odoo sync завдання зі станом `pending`. |
| **Ін'єкція** | Зробити Odoo недоступною (connection refused/timeout) на 15 хвилин, починаючи перед першим запитом адаптера. Додатково один раз імітувати timeout після того, як Odoo могла виконати запис, але до відповіді Billing. |
| **Що очікується** | Локальний рахунок, його номер і подія лишаються зафіксованими; API видачі не видає другий рахунок. Sync job зберігається з backoff і rate limit, `odooSyncStatus=pending`. Після відновлення адаптер спершу шукає Odoo запис за стабільним `x_billing_invoice_id`/унікальним зовнішнім ID. Якщо пошук не дає однозначної відповіді, job переходить у `manual_review`, а не сліпо повторює create. Після успіху зберігаються Odoo ID і `odooJournalNumber`. |
| **Інваріант** | На один `invoiceId`/Billing number існує рівно один локальний рахунок і не більше одного Odoo `account.move`; повтори не змінюють номер Billing і не дублюють `billing.invoice.issued`. Після відновлення кожен job завершується як `synced` або видимо ескальований у `manual_review`, а не губиться. |
| **Тест** | Створити 5 shipment events; підтвердити 5 рахунків у Billing; зупинити Odoo на 15 хв і перевірити 5 `pending` jobs та 5 локальних номерів. Відновити Odoo; дочекатися завершення retry; порівняти за зовнішнім Billing ID множини рахунків у Billing/Odoo. Окремо змусити Odoo створити документ, але загубити HTTP-відповідь; повторний job має знайти його й не створити другий. Якщо середовище не має унікального зовнішнього ID, очікувати `manual_review`, а не автоматичний повтор write. |
| **Алерт** | Warning, якщо найстарший `pending` sync > 30 хв або кількість pending зростає 10 хв поспіль; critical при будь-якому дубльованому `x_billing_invoice_id`, невизначеному результаті create без reconciliation чи `manual_review` старше 1 робочого дня. Метрики: `billing_odoo_sync_pending`, `billing_odoo_sync_oldest_seconds`, `billing_odoo_sync_manual_review_total`. |

### SC-BIL-02. `orders.order.cancelled` після виставлення рахунку

| Поле | Специфікація |
|---|---|
| **Передумови** | Для замовлення є shipment і виданий рахунок у Billing; його номер незмінний. Підготувати три варіанти стану: unpaid, partially paid, paid. Cancellation має унікальний `eventId`, `orderId`, `correlationId`. |
| **Ін'єкція** | Опублікувати `orders.order.cancelled` після commit issue; повторити подію тим самим `eventId`. Для окремого підсценарію надіслати cancellation після `inventory.shipment.dispatched`, коли резерв уже знятий через відвантаження. |
| **Що очікується** | Inbox дедуплікує повтор cancellation. Виданий рахунок не видаляється й не редагується. За прийнятим уточненням повну кредит-ноту можна автоматично створити лише для неоплаченого issued invoice і підтвердженої відповідності cancellation; для partially paid/paid — сформувати бухгалтерську задачу, не випускати кредит-ноту автоматично. Після dispatched Inventory не виконує release неіснуючого резерву; повернення товару та фінансове коригування — окремі процеси. Кредит-нота, якщо бухгалтер її підтвердила, має власний номер, outbox і окрему Odoo sync роботу. |
| **Інваріант** | Issued invoice незмінний; один cancellation не створює кількох кредит-нот; сума кредит-нот не перевищує дозволену бухгалтером суму коригування. Оплати не стираються і не губляться. Після відвантаження cancellation не змінює факт shipment і не відновлює резерв. |
| **Тест** | Для кожного з трьох invoice status доставити cancellation двічі з тим самим `eventId`, потім із новим `eventId` того самого бізнес-сценарію. Перевірити inbox, кількість credit notes, суму, audit trail і відсутність змін issued invoice. Для after-dispatched перевірити нуль команд release та створення окремої задачі повернення/manual review. |
| **Алерт** | Warning, якщо cancellation після issued invoice лишається без рішення > 1 робочого дня; critical, якщо є більше однієї credit note на один cancellation без окремого audit-approved рішення, змінено issued invoice або отримано команду release після dispatched. Метрики: `billing_cancel_review_oldest_seconds`, `billing_credit_note_duplicate_total`, `billing_post_dispatch_release_attempt_total`. |

### SC-BIL-03. Падіння між записом рахунку й публікацією події

| Поле | Специфікація |
|---|---|
| **Передумови** | Обробляється валідний `inventory.shipment.dispatched`; inbox і invoice створюються однією локальною транзакцією з outbox подією `billing.invoice.issued`. |
| **Ін'єкція** | Завершити процес у точках: (а) перед commit транзакції; (б) відразу після commit, до того як relay опублікував outbox. |
| **Що очікується** | При падінні до commit rollback прибирає і invoice, і inbox, і outbox; RabbitMQ повідомлення буде redelivered, після відновлення Billing обробить його. При падінні після commit збережені invoice, inbox і outbox лишаються; relay публікує подію після restart. Повтор вхідного shipment стає no-op через inbox/унікальність shipment. |
| **Інваріант** | Немає стану, де invoice committed, але подія відсутня в outbox; або outbox повідомляє про invoice, якого немає. Для одного `shipmentId` — не більше одного invoice. |
| **Тест** | Використати fault injection/process kill у двох точках. Після restart перевірити транзакційні записи, повторно доставити shipment, дочекатися relay та порахувати: один invoice, один логічний `billing.invoice.issued` (доставка може повторитися, але `eventId` стабільний), один processed inbox record. До/після порівняти outbox і broker events за ID. |
| **Алерт** | Warning, якщо oldest unpublished outbox > 60 секунд; critical > 5 хвилин або якщо виявлено invoice без очікуваного outbox event після reconciliation. Метрики: `billing_outbox_unpublished`, `billing_outbox_oldest_seconds`, `billing_invoice_outbox_reconciliation_mismatch_total`. |

### SC-BIL-04. Повторна доставка `inventory.shipment.dispatched`

| Поле | Специфікація |
|---|---|
| **Передумови** | Перша доставка події вже створила й видала один рахунок для `shipmentId`; наявні inbox record і outbox `billing.invoice.issued`. Унікальне обмеження `UNIQUE(shipment_id)` діє в БД. |
| **Ін'єкція** | Повторно доставити ту саму подію з тим самим `eventId`; потім окремо доставити інше повідомлення з новим `eventId`, але тим самим `shipmentId`. |
| **Що очікується** | Для того самого `eventId` inbox відкидає повтор як уже оброблений. Для нового event ID, але того самого shipment, унікальність `shipmentId` блокує повторне issue; повідомлення фіксується як duplicate/no-op або контрольований conflict для аудиту, без другого номера. Consumer ACK надсилається після завершення безпечної обробки. |
| **Інваріант** | Рівно один issued invoice на один shipment; повтори не резервують новий номер і не створюють повторну Odoo sync job чи другу `billing.invoice.issued` бізнес-подію. |
| **Тест** | Після першої успішної обробки подати 50 копій одного event ID та ще одну копію з новим event ID/тим самим shipment ID. Перевірити один invoice, один shipment link, незмінний номер, один логічний outbox event і записи duplicate у логах/метриках. |
| **Алерт** | Зазвичай метрика, не paging alert: `billing_consumer_duplicate_total` зростає — dashboard; warning, якщо частка дублікатів > 5% за 15 хв або виникає `UNIQUE(shipment_id)` conflict із різними payload (це може бути розбіжність даних). |

#### Діаграма послідовності SC-BIL-04

```mermaid
sequenceDiagram
    autonumber
    participant I as Inventory
    participant Q as RabbitMQ
    participant C as Billing consumer
    participant DB as Billing PostgreSQL
    participant R as Outbox relay

    I->>Q: inventory.shipment.dispatched (eventId=E1, shipmentId=S1)
    Q->>C: delivery E1/S1
    C->>DB: BEGIN; INSERT inbox(E1); створити й видати invoice(S1); INSERT outbox(invoice.issued)
    C->>DB: COMMIT
    C->>Q: ACK E1

    alt Redelivery з тим самим eventId E1
        Q->>C: delivery E1/S1 (redelivered)
        C->>DB: Знайти inbox(E1)=processed
        DB-->>C: Уже оброблено — no-op
        C->>Q: ACK повтору
    else Новий eventId E2 для того самого shipmentId S1
        I->>Q: inventory.shipment.dispatched (eventId=E2, shipmentId=S1)
        Q->>C: delivery E2/S1
        C->>DB: BEGIN; INSERT inbox(E2); спроба створити invoice(S1)
        DB-->>C: UNIQUE(shipment_id) conflict; invoice не створено
        C->>DB: Зафіксувати duplicate/conflict audit та processed inbox
        C->>DB: COMMIT
        C->>Q: ACK E2 (контрольований бізнес-дубль)
    end

    Note over DB,R: Один invoice і один логічний billing.invoice.issued в outbox
    R->>DB: Захопити outbox рядок lease-ом
    R->>Q: Опублікувати billing.invoice.issued з тим самим eventId
    Q-->>R: Publisher confirm
    R->>DB: published_at=now(); звільнити lease
```

Якщо conflict супроводжується іншим payload для того самого `shipmentId`, це не звичайний duplicate: повідомлення треба відправити в контрольований розбір/DLQ і підняти alert про розбіжність контрактних даних; не позначати inbox успішно обробленим до збереження діагностичної інформації.

### SC-BIL-05. Падіння після обробки, але до ACK

| Поле | Специфікація |
|---|---|
| **Передумови** | Billing consumer отримав `inventory.shipment.dispatched`; обробник однією транзакцією зафіксував invoice, outbox і `inbox.status=processed`. Правило ЛР3: ACK тільки після успішного commit. |
| **Ін'єкція** | Примусово завершити consumer після DB commit, але перед RabbitMQ ACK. Брокер має повернути unacked delivery у чергу після втрати каналу/consumer. |
| **Що очікується** | RabbitMQ доставляє повідомлення повторно. Billing знаходить `eventId` зі статусом processed, не повторює бізнес-зміну та швидко ACK-ить redelivery. Якщо падіння відбулося до commit, inbox та invoice транзакція rollback-яться, тому повторна доставка виконає операцію один раз. |
| **Інваріант** | ACK не випереджає commit; після будь-якої точки падіння повідомлення або буде повторно оброблене, або дедупліковане, але invoice не втратиться і не задублюється. |
| **Тест** | Додати failpoint після commit/до ACK, доставити shipment, перевірити один invoice та processed inbox, дочекатися redelivery і повторно перевірити ті самі кількості. Повторити з failpoint до commit і підтвердити, що після redelivery створився один invoice. |
| **Алерт** | Warning, якщо `redelivered`/inbox duplicate rate перевищує baseline або один consumer постійно завершується до ACK; critical, якщо брокерна черга зростає, oldest message > 10 хв або є ACK до фіксації inbox (перевіряється інваріантним аудитом/тестом). Метрики: `billing_consumer_redelivered_total`, `billing_inbox_duplicate_total`, `rabbitmq_queue_messages_ready`, `billing_consumer_processing_seconds`. |

### SC-BIL-06. Одночасна робота двох ретрансляторів

| Поле | Специфікація |
|---|---|
| **Передумови** | Є 200 готових outbox rows; relay A і B використовують атомарне захоплення пачки через `FOR UPDATE SKIP LOCKED` та lease `locked_by`/`locked_until`. RabbitMQ publisher confirms увімкнені. |
| **Ін'єкція** | Запустити два relay одночасно з бар'єром синхронізації, щоб вони почали захоплення в один момент. Окремо зупинити A після publish/confirm, але до оновлення `published_at`, і дочекатися завершення lease перед перехопленням B. |
| **Що очікується** | За активного lease A і B захоплюють неперетинні набори рядків. Кожен успішний confirm призводить до `published_at`; lease звільняється умовним update за власним `locked_by`. Після падіння A рядок стає доступним після lease expiry; B може опублікувати його повторно, якщо confirm відбувся, але DB update не встиг. Такий повтор має незмінний event ID і безпечний для consumer inbox. Втрачених рядків не має бути. |
| **Інваріант** | Кожен outbox event зрештою опублікований щонайменше один раз або видимо переведений у DLQ/manual review; жоден рядок не втрачається через конкурентне захоплення. Паралельна доставка одного ID можлива лише в аварійному неоднозначному вікні та не спричиняє подвійного бізнес-ефекту. |
| **Тест** | Зафіксувати набір 200 ID до тесту; одночасно запустити A/B і зберегти списки lease. Перевірити відсутність перетину серед активних lease, підтвердження всіх event ID, `published_at` для всіх успішних, нуль завислих lease після expiry та відсутність пропусків у порівнянні з початковим набором. Повторити з падінням A у вказаному вікні; consumer має зарахувати event ID один раз. |
| **Алерт** | Warning, якщо протерміновані lease > 0 довше 1 хв або частіше 3 разів за 10 хв; critical, якщо outbox oldest > 5 хв, кількість unpublished зростає 10 хв або рядок має багато повторних publish confirms. Метрики: `billing_outbox_active_leases`, `billing_outbox_expired_leases`, `billing_outbox_lease_reclaims_total`, `billing_outbox_unpublished`, `billing_outbox_oldest_seconds`. |

Пороги тут — початкова проєктна конфігурація для погодження з експлуатацією, а не вже виміряні SLO. Алерт на дубль/повтор сам по собі не означає втрату даних: paging має вмикатися на порушення інваріанта, зростання черги або довгу невирішену ручну роботу.

## 3. Аудит ключових змін Billing

### 3.1. Призначення та дії аудиту

Журнал `billing.audit_log` — append-only слід бізнес-рішень і фінансових переходів. Запис аудиту комітиться в тій самій локальній транзакції, що й ключова зміна сутності: якщо операція rollback-иться, її audit record також rollback-иться. Для зовнішнього Odoo виклику журналюються окремі спроби/результати синхронізації, не секрети запиту.

| Сутність / процес | Дії для аудиту |
|---|---|
| Рахунок | `invoice.issued`, `invoice.voided` лише для дозволеного draft, зміни settlement status (`unpaid` → `partially_paid` → `paid`) |
| Кредит-нота | `credit_note.created`, `credit_note.issued`, `credit_note.manual_review_requested`; зв'язок із початковим рахунком, причина та сума |
| Платіж | `payment.registered`, `payment.marked_unmatched`, `payment.match_proposed`, `payment.allocated`, `payment.allocation_reversed` лише за дозволеним коригуванням |
| Розподіл | Створення/підтвердження allocation, рахунок-одержувач, сума й валюта; хто підтвердив (роль `accountant`) |
| Odoo sync | `odoo_sync.queued`, `odoo_sync.attempted`, `odoo_sync.succeeded`, `odoo_sync.manual_review`; зберігати статус, зовнішній ID і безпечний код помилки, не payload із credentials |
| Імпорт/повтор | `payment_import.started/completed`, `legacy_invoice_import.started/completed`, `outbox.replay_requested`; batch/file hash, підсумки й actor. Не копіювати весь файл або персональні дані до аудиту |
| Ручне рішення | Підтвердження/відхилення зіставлення, кредит-ноти, списання різниці, replay чи розв'язання конфлікту; обов'язково причина/коментар |

Читання звітів та звичайні GET-запити не дублюються тут як бізнес-події; доступ до персональних/фінансових даних фіксується окремим security/access log за загальною політикою системи.

### 3.2. Структура запису

| Поле | Тип | Призначення |
|---|---|---|
| `id` | `bigint` identity | Первинний ключ; технічний порядок запису, не єдиний порядок бізнес-подій |
| `audit_record_id` | `uuid` | Власний унікальний ID запису журналу; не є ID бізнес-події |
| `entity_type` | `text` | `invoice`, `payment`, `allocation`, `credit_note`, `odoo_sync`, `import_batch` |
| `entity_id` | `text` | Внутрішній стабільний ID сутності; для зв'язку між документами — окремі reference поля в `new_value`/`metadata` |
| `action` | `text` | Стабільний код дії з таблиці вище, не довільний текст |
| `actor_type` | `text` | `user` або `service` |
| `actor_id` | `text` | `sub` користувача з перевіреного OIDC token або service account ID (`svc-billing`, `svc-odoo-adapter`); не email/секрет |
| `actor_roles` | `text[]` | Ролі, релевантні на момент дії (наприклад `accountant`), для відтворення авторизаційного контексту |
| `correlation_id` | `uuid` | Наскрізний ID операції з HTTP/event envelope; дозволяє пов'язати invoice, payment, event і Odoo sync |
| `source_event_id` | `uuid` NULL | ID вхідної події з envelope (поле `id`, яке в тексті називаємо `eventId`); окремий від `audit_record_id` |
| `causation_ref` | `text` NULL | ID команди/request/job або попереднього audit record, що спричинив зміну; префікс/тип reference не допускає плутанини з event ID |
| `changed_at` | `timestamptz` | Час дії UTC, встановлюється сервером |
| `old_value` | `jsonb` NULL | Мінімальний whitelist попередніх бізнес-полів, потрібний для пояснення зміни |
| `new_value` | `jsonb` NULL | Мінімальний whitelist нових значень; суми з валютою, статуси, версії, зовнішній ID за потреби |
| `reason_code` | `text` NULL | Машиночитаний код причини для ручного рішення/відхилення |
| `reason_note` | `text` NULL | Коротке пояснення користувача; заборонено вводити секрети та зайві персональні дані |
| `source` | `text` | `api`, `event_consumer`, `odoo_adapter`, `migration`, `operator_replay` |

Ескіз таблиці:

```sql
CREATE TABLE billing.audit_log (
  id              bigserial PRIMARY KEY,
  audit_record_id uuid NOT NULL UNIQUE,
  entity_type     text NOT NULL,
  entity_id       text NOT NULL,
  action          text NOT NULL,
  actor_type      text NOT NULL CHECK (actor_type IN ('user', 'service')),
  actor_id        text NOT NULL,
  actor_roles     text[] NOT NULL DEFAULT '{}',
  correlation_id  uuid NOT NULL,
  source_event_id uuid,
  causation_ref   text,
  changed_at      timestamptz NOT NULL DEFAULT now(),
  old_value       jsonb,
  new_value       jsonb,
  reason_code     text,
  reason_note     text,
  source          text NOT NULL
);

CREATE INDEX billing_audit_entity_time
  ON billing.audit_log (entity_type, entity_id, changed_at DESC);
CREATE INDEX billing_audit_correlation
  ON billing.audit_log (correlation_id, changed_at);
```

Не записувати в `old_value`, `new_value` або `reason_note` повний банківський CSV, повний текст призначення платежу, токени, паролі, Odoo API key чи зайві контактні дані. Зміни сум фіксувати як decimal string разом із кодом валюти, не як floating point.

### 3.3. Незмінність, права й зберігання

- Runtime DB role Billing має лише `INSERT` і `SELECT` на `billing.audit_log`; `UPDATE` і `DELETE` заборонені. Власник таблиці/міграцій — окрема роль, credentials якої не доступні runtime контейнеру. Не надавати application role права TRUNCATE або зміну таблиці.
- `accountant` і призначені аудитори мають читати журнал у межах своїх повноважень; `director` — лише потрібні для контролю записи/представлення. `sales_manager` і `warehouse_operator` не отримують загального доступу до фінансового audit trail. Адміністратор інфраструктури не використовує прикладний UI для перегляду змісту платежів.
- `correlationId` обов'язковий для бізнес-операцій; для фонової задачі без вхідного correlation створюється новий UUID, а попередній job/event ID записується в `causation_id`.
- Записи зберігаються **щонайменше 7 років як проєктний строк** для фінансового аудиту; до production цей строк має підтвердити власник бухгалтерського процесу/відповідальний за зберігання даних. Retention job не видаляє й не від'єднує рядки: вона має лише `SELECT` до джерела та додає зашифрований архівний snapshot у контрольоване незмінне сховище (WORM/object lock), звіряє checksum і доступність копії. Рядки лишаються в append-only таблиці. Якщо політика надалі вимагає знищення, це окремий контрольований процес із погодженням власника даних і записом у незалежний журнал; це не є частиною routine retention job і не надає runtime ролі `DELETE`, `UPDATE` чи `TRUNCATE`.
- Перевірка цілісності: регулярний контроль послідовності/кількості записів, тест заборони UPDATE/DELETE runtime role, контроль наявності audit record для issue/allocation/credit-note transitions і резервне копіювання таблиці разом зі схемою Billing. Для додаткової виявлюваності непомітного втручання можна експортувати підписані щоденні digest у незалежне сховище; це окрема експлуатаційна вимога.

### Поточний етап роботи

**Етап 2 — сценарії збоїв та аудит: виконано як проєктний розділ.** Додано sequence diagram SC-BIL-04 і append-only модель аудиту з діями, схемою, правами та адитивним архівуванням без видалення рядків. Строк зберігання та доступ auditor/director потрібно погодити з власником бухгалтерського процесу до production. Поточний етап — **Етап 3: профілювання та план міграції `open_invoices.csv`**.

## 4. Міграція `open_invoices.csv` до Billing

### 4.1. Профілювання джерела

У репозиторії є опис і фрагмент `open_invoices.csv`, але немає повного файла. Тому повну статистику унікальності/порожніх клітинок не можна достовірно обчислити з матеріалів; наведені нижче факти з методички та статистику її 3-рядкового прикладу не слід плутати з профілем усіх 213 рядків.

**Відомо з кейсу:** повний експорт містить 213 рядків; дата у форматі `мм/дд/рррр` зустрічається лише у рахунках, експортованих одним менеджером із США-локаллю, і лише в номерах формату `РРРР/NNNN`. Власниця даних вимагає, щоб імпортований борг збігався з Odoo до копійки, а старий номер зберігався в `legacyNumber`.

**Колонки, які наразі підтверджені:** `Номер`, `Клієнт`, `Дата`, `Сума`, `Оплачено`. Наявність строку оплати, валюти, ПДВ, статусу, менеджера чи коментаря не підтверджена. До dry run слід отримати header повного файла й зафіксувати фактичну схему. Рахунок, валюта, податкова ознака та due date є обов'язковими для правильного запису в Billing; якщо джерело їх не містить, відповідні значення мають прийти з підтвердженого Odoo/legacy master або перейти на ручний розгляд — не вигадуються під час імпорту.

| Колонка (підтверджена) | Порожні / непорожні у всіх 213 рядках | Унікальні значення у всіх 213 рядках | Що перевірити у профілі |
|---|---:|---:|---|
| `Номер` | Потрібен профайлер повного файла | Потрібен профайлер; також дублікати після нормалізації | Точні повтори й колізії на кшталт `КХ-123` / `КХ-000123`; формат серії; пробіли/регістр |
| `Клієнт` | Потрібен профайлер | Потрібен профайлер | ЄДРПОУ/ІПН, формат ключа, чи всі клієнти є в реєстрі Billing |
| `Дата` | Потрібен профайлер | Потрібен профайлер | Частоти `dd.mm.yyyy`, `mm/dd/yyyy`, неоднозначних дат; діапазон і parse errors |
| `Сума` | Потрібен профайлер | Потрібен профайлер | Кома/крапка, пробіли/роздільники тисяч, валюта, нульові/від'ємні/надмірно точні значення |
| `Оплачено` | Потрібен профайлер | Потрібен профайлер | Порожнє значення, часткові платежі, сума більша за рахунок, формат decimal |
| Інші поля | З'ясувати з header | Після отримання схеми | Не мапити невідомі колонки автоматично; зафіксувати власника й призначення |

#### Відповідь у ролі ІТ-адміністратора про доступний профіль

**[Олег Савчук, ІТ-адміністратор — дані з матеріалів кейсу]:** повний CSV мені не передали, а де лежать старі копії, я не знаю. Тому виконаного профайлера/версії та точних null, distinct, min/max і parse-error counts наразі немає; не можна записувати вигадані значення як результат запуску. За специфікацією відомо, що експорт має 213 рядків; формати дат змішані, а `mm/dd/yyyy` трапляється лише в експорті менеджера із США й лише для номерів `YYYY/NNNN`. Скільки рядків кожного формату — повний файл має порахувати dry run.

**Статус колонок із запитань:** повний перелік полів не підтверджений; у видимому фрагменті є тільки п'ять полів (`Номер`, `Клієнт`, `Дата`, `Сума`, `Оплачено`). Інші поля, включно з due date, currency, VAT, status, manager і comment, треба перевірити за header оригіналу. Min/max дат і сум, logical outliers та parse errors також не надані методичкою.

**Статистика лише 3 показаних прикладових рядків (не всього файла):** 3 рядки; blank counts: `Номер=0`, `Клієнт=0`, `Дата=0`, `Сума=0`, `Оплачено=1`; literal distinct counts: `Номер=3`, `Клієнт=2`, `Дата=3`, `Сума=3`, `Оплачено=2` серед непорожніх. У фрагменті видно дві дати з крапками й одну з косими рисками; один `Оплачено` порожній. Ці значення не можна переносити в статистику 213 рядків.

**Інструмент профілювання:** запуску ще не було. Для погодженого dry run призначити `profile_open_invoices.py` версії `0.1.0`, Python `3.12.x` із зафіксованим patch version у звіті, лише стандартна бібліотека (`csv`, `decimal`, `datetime`, `hashlib`, `unicodedata`), щоб уникнути незафіксованих залежностей. У batch report записати точний результат `python --version`, версію скрипта/commit, SHA-256 файла та час. **Це план інструмента, не твердження про вже виконане профілювання.**

Для орієнтиру, лише у показаному фрагменті з 3 прикладових рядків: усі 3 мають номер, клієнта, дату й суму; `Оплачено` заповнено у 2 з 3. Номери мають 3 різні текстові значення, клієнт — 2, дати — 3, суми — 3; це статистика прикладу, не повного файла.

Dry-run профайлер має повертати для кожної фактичної колонки: row count, null/blank count, distinct count, частоти форматів, min/max або діапазон (де безпечно), parse errors, точні дублікати й нормалізовані колізії. У звіт не виводити сирі клієнтські/банківські значення; приклади маскувати. Для відтворюваності зберігати version профайлера, source file SHA-256 і час запуску.

### 4.2. Рішення власниці даних і бізнес-ключ

Наведені нижче вердикти оформлені як відповіді у рольовій симуляції стейкхолдера для навчального проєкту. Відомі з ЛР2 правила відділені від нових уточнень; останні позначені й потребують фактичного підтвердження Наталії перед production.

| Правило / питання | Рішення власниці | Зафіксоване правило |
|---|---|---|
| Дата `mm/dd/yyyy` для рахунків `YYYY/NNNN` | **Погоджено (нове уточнення, рольова відповідь Наталії)** | Ці рядки походять із США-локалі; розбирати як місяць/день/рік лише для цієї групи. Неможливі/неоднозначні дати — `manual_review`, без вгадування |
| Як зберігати старий номер | **Погоджено (узгоджується з фактом ЛР5)** | Raw номер зберігати незмінним у `legacyNumber`. Нормалізоване значення — окреме поле лише для пошуку/зіставлення; не замінює ні оригінал, ні новий номер Billing |
| Нормалізація `КХ-123` і `КХ-000123` | **Змінено (нове уточнення, рольова відповідь Наталії)** | Для порівняння в межах відомої серії числову частину звести до 6 цифр, отже обидва приклади дають той самий ключ. Оригінальні написання лишаються в `legacyNumber`; колізії з різними сумами/клієнтами не зливати, передавати на розгляд |
| Єдиний бізнес-ключ upsert | **Погоджено (нове уточнення, рольова відповідь Наталії)** | `legacy_number_key` — один природний бізнес-ключ, у межах namespace `legacy_open_invoices`. Він не включає file hash або номер рядка. Повторний/змінений файл із тим самим номером знаходить той самий legacy invoice; якщо бізнес-дані змінилися — це конфлікт/корекція на розгляд, не новий рахунок |
| Правило дублікатів | **Погоджено (нове уточнення, рольова відповідь Наталії)** | Див. таблицю рішень нижче; автоматичне об'єднання різних фінансових записів за схожістю заборонене |
| `due_at` для aging Б5 | **Погоджено на основі факту ЛР2; джерело уточнено** | `due_at = invoice_date + payment term`, термін брати з договору/Odoo payment terms, чинного на дату рахунку: стандартно 14 днів, для договірних клієнтів 30 днів. Якщо договірне правило не знайдено або джерела суперечать одне одному — manual review; не підставляти 14 днів без перевірки сегмента клієнта |

`source_system`, SHA-256 файла та `source_row_number` зберігаються як технічна lineage/idempotency інформація batch, але **не є бізнес-ключем рахунку**. Нормалізований `legacy_number_key` — єдиний ключ upsert. File hash відрізняє версії джерельного файла, але зміна файла не створює другий рахунок із тим самим ключем.

#### Рішення дедуплікації

| Ситуація | Рішення імпорту | Категорія звіту / дія |
|---|---|---|
| Однаковий `legacy_number_key` і всі значущі бізнес-поля однакові | Вважати точним дублікатом; імпортувати один раз, решту рядків не створюють рахунок | `duplicate_exact`; пропущений дубль показати окремо, зберегти row references |
| Однаковий `legacy_number_key`, але різний клієнт або сума | Не вибирати головний запис автоматично | `manual_review` з обома source row numbers та Odoo reconciliation |
| Однаковий ключ, але відрізняється дата/paid amount/валюта/додаткові фінансові поля | Не робити overwrite і не сумувати | `manual_review`; бухгалтер визначає, чи це виправлення, окремий документ або помилка джерела |
| Різні `legacy_number_key`, але той самий клієнт, дата й сума | Позначити як підозріле можливе дублювання; не об'єднувати автоматично | `suspected_duplicate`; перевірити оригінали/Odoo, власник даних вирішує |
| Той самий бізнес-ключ уже імпортований у попередньому batch і дані незмінні | Ідемпотентний no-op | `already_imported`; не створювати новий invoice/outbox event |

До підрахунку джерельних рядків кожний рядок отримує рівно одну підсумкову категорію: accepted unchanged, accepted corrected, rejected, manual review або duplicate (якщо дубль окремо рахується, він має бути виключений з accepted і явно включений у total classification equation). Для узгодження з вимогою методички точне визначення, чи duplicate входить у rejected чи окрему взаємовиключну категорію, закріпити у report schema до імпорту.

### 4.3. Правила очищення й мапінгу

| Поле джерела | Поле Billing | Перетворення / валідація | Некоректне або неоднозначне значення |
|---|---|---|---|
| Рядок файла | `source_system`, `source_file_hash`, `source_row_number` | Зберегти `legacy_open_invoices`, SHA-256 файла й стабільний номер рядка для трасування | Без стабільного row identity не починати import |
| `Номер` | `legacy_number`, `legacy_number_key` | Raw номер зберегти побайтно/текстово як у файлі; окремо обчислити нормалізований ключ для пошуку та dedup | Порожній номер або колізія ключа з різними бізнес-даними → `manual_review`/rejected, без авто-merge |
| `Клієнт` | `account_id` | Нормалізувати лише формат ключа; зіставити з Billing account registry за точним tax ID/approved crosswalk | Нуль або кілька збігів → `UNKNOWN_ACCOUNT` / `AMBIGUOUS_ACCOUNT`, ручний розгляд |
| `Дата` | `invoice_date` | Парсити лише за однозначним форматом для рядка; для `РРРР/NNNN` дозволити підтверджене US `mm/dd/yyyy`; зберегти raw дату в staging | Неможлива/неоднозначна дата → `INVALID_DATE` / `AMBIGUOUS_DATE` |
| `Сума` | `total_amount`, `currency` | Decimal з точністю до копійки, прибрати дозволені пробіли розрядів; decimal separator визначається за профілем, не евристикою одиничного рядка | Невідомий формат/валюта, сума ≤ 0, зайва точність → `INVALID_AMOUNT`/ручний розгляд |
| `Оплачено` | `paid_amount` та історичний opening allocation | Порожнє значення може бути 0 лише після погодження; зберегти як стартовий розподіл із source reference, якщо платіжних деталей немає | Від'ємне або `paid_amount > total_amount` → `INVALID_PAID_AMOUNT`, ручний розгляд |
| Відсутні в source поля: due date, VAT, статус, валюта тощо | `due_at`, tax/currency/status | `due_at` розрахувати як `invoice_date + payment term` з договору/Odoo, чинного на дату рахунку: 14 днів стандартно або 30 за договором. Статус обчислити з валідованих сум; валюту/VAT брати з авторитетного запису | Немає підтвердженого payment term, валюти чи tax context → `MISSING_REQUIRED_CONTEXT`, manual review |

Гроші зберігати decimal, не float. Для legacy рахунку зберігається історичний рахунок/залишок; не створювати заднім числом банківський `Payment` без доказу транзакції. Якщо `Оплачено` переноситься як opening balance/allocation, явно позначити тип джерела `legacy_opening_balance` і не публікувати його як новий банківський платіж.

### 4.4. План прогонів та повторний запуск

1. **Підготовка джерела:** отримати файл через контрольований канал; зафіксувати власника, ім'я, розмір, кодування/роздільник, SHA-256 і час отримання. Не редагувати оригінал; робоча копія read-only.
2. **Dry run / профілювання:** виконати schema detection та profile без запису у production таблиці. Перевірити 213 рядків проти опису, заголовки, null/unique counts, формати й колізії. Згенерувати masked звіт і список рядків на погодження. Власник даних затверджує таблицю правил/exception list.
3. **Контрольований import:** імпортувати спершу в staging/тимчасову схему; перевірити constraints, валідність клієнта, сум, дат і Odoo reconciliation. Потім транзакційно записувати прийняті рахунки в Billing із `legacyNumber`, source lineage і idempotency key. Не видавати нові серійні Billing numbers для старих рахунків.
4. **Commit/cutover:** після підписаного звіту й звірки з Odoo власник процесу схвалює batch. Імпортовані сутності та `billing.invoice.upserted` outbox rows комітяться атомарно для кожного рахунку або узгодженої пачки; жодна подія не публікується до commit.
5. **Повторний запуск:** batch визначається `source_system + file_hash`; `source_row_number` служить тільки для lineage. Єдиний бізнес-ключ upsert — `legacy_number_key` у namespace джерела `legacy_open_invoices`. Повтор того самого batch повертає попередній результат; нова версія файла з тим самим ключем знаходить уже наявний рахунок. Якщо payload незмінний — no-op; якщо бізнес-поля змінилися — conflict/manual review, а не новий invoice і не сліпий overwrite вже імпортованого/оплаченого рахунку.
6. **Розбіжність:** зупинити batch/cutover, сформувати exception report; виправлення робити новою контрольованою корекцією з audit trail, не редагувати source-файл і не видаляти вже підтверджені записи.

### 4.5. Звіт імпорту та критерії звірки

Звіт batch містить: `batch_id`, SHA-256 файла, ім'я/розмір, версію профайлера й мапінгу, `started_at`/`finished_at` UTC, виконавця (`actor_id`/service account), середовище, totals та контрольні суми, а також деталі помилок за `source_row_number`. Детальні клієнтські дані маскуються; причина відхилення має стабільний код і коротке пояснення.

| Підсумок | Значення |
|---|---:|
| Рядків джерела | 213 (очікуване з опису кейсу; звірити з фактичним файлом) |
| Прийнято без перетворення | Заповнити з dry-run/import report |
| Прийнято після виправлення | Заповнити з report; кожне виправлення має rule ID |
| Відхилено з причиною | Заповнити; розбивка за error code та source row |
| Ручний розгляд | Заповнити; лишається unresolved, не рахувати як прийняте |
| Точний дублікат у файлі | Заповнити; окрема взаємовиключна категорія, не створює другого рахунку |
| Уже імпортований без змін | Заповнити при replay; окрема взаємовиключна категорія `already_imported` |
| Класифіковано | Має виконуватися: source rows = accepted unchanged + accepted corrected + rejected + manual review + duplicate_exact + already_imported; категорії взаємовиключні |

Звірку проводити на однаковий момент часу/cutoff і в одній валюті. Спочатку зіставити записи за підтвердженим mapping номера/клієнта, потім виконати контрольні рівності:

- кількість рядків джерела = accepted unchanged + accepted corrected + rejected + unresolved manual review + duplicate_exact + already_imported; кожен source row має одну категорію;
- сума face value прийнятих legacy invoice по валюті збігається з відповідним набором відкритих рахунків у Odoo;
- сума `Оплачено` (після погодженого трактування порожніх) збігається з Odoo applied payments/opening allocations;
- сума залишку `total_amount − paid_amount` по кожному рахунку та загалом збігається з Odoo **до копійки**; також звірити кількість документів і список unmatched;
- відхилені/manual-review рядки окремо показані в reconciliation report і не включаються в імпортований підсумок.

Якщо валюта або VAT context відрізняється, не агрегувати різні валюти в одну цифру й не маскувати tax mismatch: отримати конвертацію/податкову розбивку з авторитетного джерела або залишити рядки на ручному розгляді. Batch не переходить у завершений стан, доки відхилення від Odoo не пояснені й не затверджені бухгалтером.

### 4.6. Події після імпорту та захист файлів

Після commit для кожного успішно імпортованого рахунку публікується **одна** `billing.invoice.upserted` із `invoiceId`, `legacyNumber`, `accountId`, invoice date, валютною сумою/залишком, статусом, `invoiceVersion`, `batchId` і `correlationId`. Не публікувати окрему подію на кожне поле. Якщо рахунок не пройшов імпорт, подія не створюється; для завершення batch можна окремо додати узгоджену `billing.legacy_invoice_import.completed` з підсумками без персональних значень. Обидва типи — нове доповнення каталогу/AsyncAPI, погодити з Orders/Reporting/Notifications перед використанням.

Публікувати не одним гігантським payload, а по одному envelope на рахунок через outbox; relay читає обмежені пачки (до 100), rate limit налаштовується конфігурацією, наприклад початково 50 messages/sec із можливістю зменшити, якщо ростуть latency/queue depth. Імпортний потік має окрему низькопріоритетну чергу/routing key та prefetch 10 (початкове значення), щоб регулярні invoice/payment події не чекали сотні міграційних подій. Успішний ack consumer надсилає після локального commit.

Споживачі використовують inbox UNIQUE за event ID, а для сутності — upsert із `invoiceId` + монотонною `invoiceVersion`; повторний ID — no-op, стара/повторна версія — ignore, пропуск версії — reconciliation/read API, не сліпе перезаписування. Якщо імпорт створює сотні подій, обмеження швидкості, consumer concurrency та prefetch налаштовуються окремо від foreground traffic; backlog/age контролюються, а несправні повідомлення йдуть у durable retry/DLQ із replay-аудитом.

Файл містить фінансові дані й ідентифікатори клієнтів. Доступ до оригіналу — лише бухгалтерка-власниця та уповноважені виконавці міграції за least privilege; використовувати контрольований корпоративний каталог/сховище з MFA/ACL, шифруванням at rest і TLS під час передачі. Оригінал read-only; робочі копії/тимчасові staging extracts шифруються, не потрапляють у Git, email, загальні логи чи неконтрольовані локальні папки. Витягувати лише потрібні колонки, маскувати звіти, вести access log, а тимчасові копії видаляти контрольованим cleanup після прийняття batch і строку відновлення, погодженого власником даних. Хеш файла зберігається для доказу цілісності, не як заміна шифрування.

### Поточний етап роботи

**Етап 3 — міграція `open_invoices.csv`: план і правила підготовлено.** Відомі кейсові факти відокремлені від статистики, яку можна отримати лише з повного файла; задані правила мапінгу, повторного запуску, звірки до копійки, публікації `billing.invoice.upserted` і захисту даних. Потрібно отримати повний файл для точного профілювання та підтвердити два нові правила з Наталією. Далі — **Етап 4: аналітика й резервне копіювання**.

## 5. Аналітика Billing

### 5.1. Контракт `reporting_billing.receivables_aging`

Схема `reporting_billing` — стабільний read-only контракт для Metabase та інших BI-споживачів. Представлення містить один рядок на виданий рахунок із `outstanding_amount > 0`, включно з legacy invoice; чернетки та повністю погашені рахунки не показуються. Дата зрізу обчислюється явно як `(now() AT TIME ZONE 'Europe/Kyiv')::date`, не залежить від часового поясу сесії; грошові значення залишаються у валюті рахунку, агрегація між валютами заборонена без окремої конвертації.

| Колонка контракту | Джерело | Правило обчислення | Персональна? |
|---|---|---|---|
| `customer_id` | `billing.invoice.customer_id` → `billing.customer_replica.id` | Стабільний ID клієнта для фільтра/зв'язку | Ні сам по собі; ідентифікатор контрагента фінансово чутливий |
| `customer_name` | `billing.customer_replica.name` | Поточна назва клієнта; для історичного звіту не змінює snapshot рахунку | Може бути так, якщо ФОП/фізособа або назва містить ПІБ; трактувати як персональну до класифікації |
| `billing_invoice_number` | `billing.invoice.billing_number` | Виданий номер Billing, незмінний після issue | Ні, але фінансова інформація обмеженого доступу |
| `legacy_number` | `billing.invoice.legacy_number` | Початковий номер старої системи без нормалізації | Зазвичай ні; містить фінансовий ідентифікатор |
| `invoice_date` | `billing.invoice.issue_date` | Календарна дата видачі, Europe/Kyiv | Ні, фінансові дані |
| `due_at` | `billing.invoice.due_date` | Погоджений термін; для legacy — дата + підтверджений payment term (14 днів стандартно або 30 за договором) | Ні, фінансові дані |
| `last_payment_date` | `billing.payment_allocation` JOIN `billing.payment` | Максимум `payment.payment_date` лише для confirmed allocations цього рахунку; без allocation — NULL | Ні, фінансова поведінка клієнта |
| `original_amount` | `billing.invoice.total` | Первісна сума виданого рахунку, `NUMERIC(14,2)` | Ні, фінансові дані |
| `paid_amount` | `billing.invoice_balance.allocated_total` | Сума підтверджених allocations; кредит-ноти сюди не включаються | Ні, фінансові дані |
| `credited_amount` | `billing.invoice_balance.credited_total` | Сума виданих/проведених кредит-нот, що застосовані до рахунку | Ні, фінансові дані |
| `outstanding_amount` | `billing.invoice_balance.outstanding` | `original_amount − paid_amount − credited_amount`; має дорівнювати persisted Billing balance та бути не від'ємним | Ні, фінансові дані |
| `days_overdue` | `due_at` + дата зрізу | `0`, якщо ще не прострочено; інакше `((now() AT TIME ZONE 'Europe/Kyiv')::date − due_at)`; NULL, якщо термін не встановлено | Ні |
| `aging_bucket` | `days_overdue` | `not_due`, `0–30` (1–30 днів), `31–60`, `61+`, або `unknown_due_date`; залишок нуль не потрапляє у view | Ні |
| `currency` | `billing.invoice.currency` | ISO currency code; потрібен для коректних групувань | Ні |

SQL-ескіз (фізичні назви відповідають моделі ЛР2; `invoice_balance` — транзакційна проєкція):

```sql
CREATE SCHEMA IF NOT EXISTS reporting_billing;

CREATE OR REPLACE VIEW reporting_billing.receivables_aging AS
WITH as_of AS (
  SELECT (now() AT TIME ZONE 'Europe/Kyiv')::date AS as_of_date
),
payment_by_invoice AS (
  SELECT pa.invoice_id,
         max(p.payment_date) AS last_payment_date
  FROM billing.payment_allocation pa
  JOIN billing.payment p ON p.id = pa.payment_id
  WHERE pa.confirmed_at IS NOT NULL
  GROUP BY pa.invoice_id
)
SELECT cr.id AS customer_id,
       cr.name AS customer_name,
       i.billing_number AS billing_invoice_number,
       i.legacy_number AS legacy_number,
       i.issue_date AS invoice_date,
       i.due_date AS due_at,
       pbi.last_payment_date,
       i.total AS original_amount,
       ib.allocated_total AS paid_amount,
       ib.credited_total AS credited_amount,
       ib.outstanding AS outstanding_amount,
       CASE WHEN i.due_date IS NULL THEN NULL
            WHEN as_of.as_of_date <= i.due_date THEN 0
            ELSE as_of.as_of_date - i.due_date END AS days_overdue,
       CASE WHEN i.due_date IS NULL THEN 'unknown_due_date'
            WHEN as_of.as_of_date <= i.due_date THEN 'not_due'
            WHEN as_of.as_of_date - i.due_date <= 30 THEN '0-30'
            WHEN as_of.as_of_date - i.due_date <= 60 THEN '31-60'
            ELSE '61+' END AS aging_bucket,
       i.currency
FROM billing.invoice i
JOIN billing.customer_replica cr ON cr.id = i.customer_id
JOIN billing.invoice_balance ib ON ib.invoice_id = i.id
LEFT JOIN payment_by_invoice pbi ON pbi.invoice_id = i.id
CROSS JOIN as_of
WHERE i.status IN ('issued', 'partially_paid', 'paid')
  AND ib.outstanding > 0
  AND ib.outstanding = i.total - ib.allocated_total - ib.credited_total;

GRANT USAGE ON SCHEMA reporting_billing TO bi_reader;
GRANT SELECT ON reporting_billing.receivables_aging TO bi_reader;
```

Для користувача `bi_reader` створити окрему read-only роль без доступу до `billing.*`; доступ до персональних полів обмежити представленням/політикою. Схема view не змінюється непомітно: імена, типи, nullable semantics, enum values і часовий пояс є контрактом. Сумісні зміни (додавання nullable колонки) робляться additive. Перейменування/видалення/зміна типу — нове `receivables_aging_v2`, паралельна підтримка v1, міграція й підтвердження споживачів, період deprecation, потім окремий реліз видалення v1. Контракт перевіряти schema/consumer tests і повідомляти BI-власника до deployment.

### 5.2. Картки метрик Billing

Наведені частоти й freshness — проєктні значення, які варто підтвердити Іриною/Наталією та експлуатацією. Питання про «неправильну» метрику вирішує її owner із бухгалтерією та командою-власником джерела; звірка робиться за прикладними рахунками/платежами, не лише за числом на дашборді.

#### Метрика BIL-M1 — старіння дебіторки

| Поле картки | Визначення |
|---|---|
| Бізнес-питання / рішення | **Наталія, Б5:** кого й на яку суму потрібно включити у список прострочених рахунків та пріоритезувати для нагадування/звірки; Ірина дивиться загальний борг щодня |
| Формула | Для кожного bucket — `SUM(outstanding_amount)` груповано за `currency`, де `aging_bucket` = `0-30`, `31-60`, `61+`; `not_due` показувати окремо. `outstanding = original − paid − credited`; дні рахуються від `due_at` до явної дати зрізу Europe/Kyiv |
| Джерело | `reporting_billing.receivables_aging`: `original_amount`, `paid_amount`, `credited_amount`, `outstanding_amount`, `aging_bucket`, `currency`, `customer_id`, `customer_name`, `billing_invoice_number`, `due_at` |
| Зрізи | Клієнт, валюта, bucket, термін прострочення; менеджер лише після узгодженого join із CRM/Orders і перевірки прав |
| Частота / свіжість | Оновлення view запитово (live до Billing DB); очікувана freshness — до 5 хв після commit платежу/кредит-ноти (проєктний target). Дашборд директорки читається щодня; бухгалтерський список — за потреби й на початку робочого дня |
| Власник | Наталія Шевчук — визначення та підтвердження сум; технічний owner — Billing |
| Коли неправильна | Рахунок не має того самого залишку, що invoice balance/Odoo на однаковий cutoff; bucket не відповідає `due_at`; legacy account або credit note пропущені/подвоєні |
| Крайні випадки | Часткова оплата зменшує outstanding, але не original; кредит-нота відображається окремо в `credited_amount` і зменшує outstanding; арифметика `original − paid − credited = outstanding`; legacy invoice включається, якщо issued/open і має валідний залишок; draft виключено; due date NULL → `unknown_due_date`, не вигаданий bucket |

#### Метрика BIL-M2 — прострочені рахунки

| Поле картки | Визначення |
|---|---|
| Бізнес-питання / рішення | **Наталія, Б5:** які конкретно рахунки прострочені, скільки днів і який борг потребує дії; вирішує порядок бухгалтерської звірки/контакту з клієнтом |
| Формула | Кількість рахунків з `outstanding_amount > 0 AND due_at < as_of_date`; додатково відображати суму їх залишку, не змішуючи валюти |
| Джерело | `reporting_billing.receivables_aging`: `due_at`, `days_overdue`, `outstanding_amount`, invoice/customer identifiers |
| Зрізи | Клієнт, валюта, дні прострочення/bucket, дата зрізу; manager — лише через погоджений довідник і рольову фільтрацію |
| Частота / свіжість | View live; dashboard refresh щогодини (проєктна пропозиція), freshness ≤ 5 хв після фінансових змін; список бухгалтерки має бути доступний on demand |
| Власник | Наталія Шевчук; технічний owner — Billing |
| Коли неправильна | Є issued/open invoice з due date у минулому і позитивним балансом, якого немає у списку; або відображено draft/нульовий баланс |
| Крайні випадки | Часткова оплата лишає рахунок простроченим, доки outstanding > 0; кредит-нота прибирає/зменшує залишок після issue ноти; legacy рахунок включений за підтвердженим due date; draft виключений; due date NULL не рахується простроченим і виводиться окремо як невідомий термін |

#### Метрика BIL-M3 — частка автоматично підготовлених зіставлень платежів

| Поле картки | Визначення |
|---|---|
| Бізнес-питання / рішення | **Наталія, Б2:** чи зменшує система ручний пошук платежів і скільки імпорту потребують ручної уваги; це оцінка ефективності, не автоматичне бухгалтерське проведення |
| Формула | `100 × count(distinct paymentId із одним однозначним системним кандидатом, allocation якого бухгалтер підтвердив без зміни) / count(distinct eligible registered paymentId у періоді)`. Повторні банківські рядки, відхилені дублікати та voided/reversed не входять у denominator; unmatched входять |
| Джерело | Billing-звітне представлення `reporting_billing.payment_matching`: `payment_id`, `registered_at`, `proposal_count`, `proposal_source`, `confirmed_at`, `confirmed_by`, `allocation_changed`, `status`, `currency` (новий стабільний контракт) |
| Зрізи | Дата/тиждень імпорту, банк/source, валюта, payment type; клієнт лише для accountant і з privacy ACL |
| Частота / свіжість | Оновлення щогодини; freshness ≤ 15 хв після allocation або переведення в unmatched (проєктний target). Щотижневий перегляд у понеділок відповідає поточній ручній роботі Наталії |
| Власник | Наталія Шевчук; технічний owner — Billing |
| Коли неправильна | У denominator немає прийнятих платежів, дублікати рахуються як платежі, системна пропозиція видана за неоднозначну, або бухгалтер змінив allocation, а чисельник її рахує як автоматично підготовлену без змін |
| Крайні випадки | Частковий/багаторахунковий платіж — один payment у denominator, однозначний повний набір розподілу рахується у numerator лише після підтвердження без змін; unmatched — denominator так, numerator ні; credit note не є платежем; legacy opening balance не є новим payment; draft invoice не впливає |

Назва «автоматично зіставлені» в UI потребує пояснення: правила ЛР1 залишають фінальне підтвердження `accountant`, тож метрика вимірює автоматично підготовлений однозначний match, підтверджений без правок, а не автоматичне проведення без бухгалтера.

Макет Billing dashboard для бухгалтера:

```text
┌──────────────────────────── BILLING · оновлено 10:00 Europe/Kyiv ────────────────────────────┐
│ Aging дебіторки (за валютою) │ Прострочені рахунки │ Match без ручних змін за 7 днів          │
│ 0–30  … · 31–60  … · 61+ …  │ К-сть … · сума …   │ … %  · eligible платежів …              │
│ not_due … · unknown due …    │ Найстарший … днів  │ Оновлено … · джерело payment_matching     │
└──────────────────────────────────────────────────────────────────────────────────────────────┘
```

Суми завжди показуються окремо за валютою; картки ведуть до рядків `receivables_aging`/`payment_matching` із рольовою фільтрацією для accountant.

### 5.3. «Три цифри дня» для директорки

| Цифра | Визначення і джерело | Власник / freshness |
|---|---|---|
| Прийнято замовлень | Кількість distinct `orderId`, для яких `confirmed_at` припадає на поточний день Europe/Kyiv; джерело-пропозиція `reporting_orders.accepted_orders_daily` (Orders має підтвердити назву, поле й семантику) | Orders; щогодини, freshness ≤ 15 хв (погодити з Orders) |
| Відвантажено | Кількість distinct `shipmentId` із фактом `dispatched_at` сьогодні; окремо не рахувати повторні події. Джерело-пропозиція `reporting_inventory.shipments_daily` (Inventory підтверджує контракт); за потреби Orders може показувати distinct orders, але не підмінює shipments | Inventory; щогодини, freshness ≤ 15 хв (погодити з Inventory) |
| Сума дебіторки | На момент зрізу — сума `outstanding_amount` за всіма виданими рахунками з ненульовим залишком, груповано за валютою; джерело `reporting_billing.receivables_aging` | Наталія підтверджує визначення; Billing owner технічного view; freshness ≤ 5 хв після commit, дашборд щогодини |

**Сума дебіторки включає:** залишок issued/partially paid invoices, зменшений на підтверджені allocations і видані кредит-ноти; legacy open invoices з валідним залишком. **Виключає:** draft, повністю погашені/скасовані документи, unmatched payments та непідтверджені payment proposals. Не згортає різні валюти в одне число. Порівнювати з Odoo на тому самому cutoff: Billing — оперативний субреєстр клієнтських рахунків/зіставлень, Odoo — бухгалтерські проведення й остаточний облік. Затримана Odoo sync може дати тимчасову різницю; показати `odooSyncStatus`/час останньої звірки, створити reconciliation item і не переписувати Billing цифру на основі непідтвердженого Odoo стану. Якщо відхилення лишається після завершення sync SLA, Наталія розбирає список документів; до цього цифра має позначку «звірка не завершена».

Wireframe:

```text
┌───────────────────────── ТРИ ЦИФРИ ДНЯ · станом на 10:00 Europe/Kyiv ─────────────────────────┐
│ Прийнято замовлень        Відвантажено               Сума дебіторки                           │
│             —                    —              Валюта A ————  ·  Валюта B ————              │
│ Orders · оновлено …      Inventory · оновлено …  Billing · звірено з Odoo о …                 │
└───────────────────────────────────────────────────────────────────────────────────────────────┘
```

На картках не підставляються вигадані значення: `—` означає макет. Валютні рядки динамічні за наявними кодами рахунків: валюта у `open_invoices.csv` не підтверджена, а UAH — лише припущення до профілювання/звірки з Odoo. Невідому валюту поміщати у винятки, не агрегувати. Orders/Inventory представлення — запропоновані назви; команди мають надати точні контракти. Дашборд показує timestamp/freshness і попередження про незвірений Odoo стан.

## 6. Резервне копіювання і відновлення Billing

### 6.1. Цілі RPO/RTO

ЛР1 має NFR-REL-01: підтверджене замовлення не втрачається й не дублюється під час недоступності будь-якого одного модуля до 10 хв. Це вимога до надійності обміну, а **не** числові RPO/RTO для втрати БД. ЛР1 також містить факт про нічний бекап на зовнішній диск в офісі, який ніколи не тестували; у ЛР4 обрано production на одній хмарній VM і зазначено, що backup має бути поза VM. Тому існуючий нічний бекап не доводить ні RPO, ні відновлюваність.

| Показник | Запропоноване значення | Підстава / статус |
|---|---|---|
| RPO Billing | ≤ 5 хв втрати підтверджених локальних транзакцій | Нове проєктне значення для invoice/payment/allocation/outbox/audit. Потребує погодження Іриною Мельник та Олегом Савчуком; NFR-REL-01 сам по собі цього значення не задає. Досягається безперервним архівуванням WAL у зовнішнє сховище з перевіркою лагу ≤ 5 хв |
| RTO Billing | ≤ 4 год від оголошення інциденту до read/write відновлення та перевірки reconciliation | Нове проєктне значення для одновузлової VM і малого ІТ складу; погодити з Іриною та Олегом. Це не ціль HA й не гарантія до restore rehearsal |
| NFR-REL-01 | 10 хв без втрати/дублювання підтверджених замовлень за відмови одного модуля | Прийнятий NFR ЛР1; забезпечується outbox/inbox, durable retries і reconciliation. Не замінює бекап та disaster recovery |

### 6.2. План резервного копіювання

- **Об'єкт:** PostgreSQL із Billing: `invoice`, lines, counters, credit notes, payments, allocations, balances, inbox, outbox, Odoo sync jobs, import lineage та audit log. Також backup каталогу міграцій і manifest сумісної версії застосунку. Не включати доступні у звичайному backup plaintext secrets; credentials відновлювати через контрольований secret vault.
- **Межа відновлення:** поточна топологія ЛР4 — модульні схеми на спільному PostgreSQL instance/VM. Physical base backup + WAL PITR відновлює весь instance/cluster, а не лише `billing`; пряме перемикання production на старіший cluster відкотить CRM/Orders/Inventory та інші схеми. Для окремого Billing recovery відновлювати повний cluster лише в ізольоване recovery середовище, далі витягнути/звірити Billing schema та застосувати контрольоване відновлення Billing у чинному production контурі; не переводити спільний production cluster на старішу точку без погодженого загальносистемного disaster recovery. Як додатковий швидкий шлях можна тримати зашифрований логічний dump `billing` поза VM, але він не заміняє PITR/WAL і має власний RPO.
- **Метод/частота (цільовий дизайн):** PostgreSQL base backup щодня; безперервне архівування WAL із цільовою доставкою сегментів у зовнішнє сховище щонайменше кожні 5 хв; щотижневий повний restore rehearsal у ізольоване середовище. Зберігати щонайменше 35 днів PITR chain і 12 місячних контрольних копій — проєктні строки, узгодити з політикою/вартістю.
- **Місце/захист:** зашифроване об'єктне сховище в іншій failure domain/регіоні, ніж VM; TLS під час передачі, encryption at rest, окремий backup service account із write-only/append до backup prefix та контрольованим restore read. MFA/рольовий доступ до recovery, immutability/object lock для захисту від випадкового видалення чи шифрувальника. Офісний зовнішній диск із ЛР1 не є єдиною копією.
- **Контроль:** метрики останнього успішного base backup, WAL archive lag, checksum/manifest, використаний обсяг, невдалі job; alert при backup старшому 24 год, WAL lag > 5 хв, помилці checksum або нестачі retention chain. Щотижневий restore у чисту БД із перевіркою кількостей/сум та `/ready`; протокол містить backup ID, точку часу, тривалість, виконавця й розбіжності.
- **Власники:** Олег Савчук/черговий адміністратор — технічний backup і restore; Наталія Шевчук — підтвердження фінансової звірки; Ірина Мельник або делегований власник бізнес-процесу — дозвіл на production data recovery.
- **Odoo:** зовнішня база належить партнеру; Billing backup не замінює бекап Odoo. Після відновлення звірити фінансові записи з Odoo за зовнішнім `x_billing_invoice_id` і номерами обох систем.

### 6.3. Runbook відновлення Billing

#### Ролі та дозвіл

Інцидент може оголосити Олег/черговий адміністратор, on-call власник Billing або відповідальний за бізнес-процес після підтвердженої втрати/пошкодження даних. Production restore схвалює Ірина Мельник або письмово призначений нею власник процесу; Наталія підтверджує, що запропонована точка відновлення і фінансові наслідки прийнятні. Олег виконує технічні кроки. Якщо загроза триває й затримка збільшує втрати, incident commander фіксує аварійне рішення і негайно повідомляє бізнес-власника; не відновлювати production за одноосібним рішенням виконавця без зафіксованої причини.

#### Кроки

1. **Оголосити інцидент і зафіксувати стан.** Призначити incident commander (Олег/черговий), отримати дозвіл власника, записати `correlationId`, останній відомий успішний час, backup/WAL candidate та оцінку фактичного RPO/RTO. Повідомити бухгалтерію про read-only/недоступність Billing.
2. **Припинити нові записи без втрати delivery.** Перевести API у maintenance/read-only та відхиляти нові write-команди з retryable response; зупинити/поставити на pause Billing event consumers, дозволивши завершитися in-flight транзакціям і ACK лише вже committed повідомленням. Не ACK-ити непроцесовані доставки; не purge-ити queues. Потім зупинити outbox relay після завершення коротких publish/confirm операцій, щоб не створювати нові публікації під час фіксації restore point. Зупинити Billing app/writers; PostgreSQL лишити доступним адміністративному restore процесу.
3. **Вибрати restore point.** Не брати просто «найновіший файл». Вибрати найновіший checksum-valid base backup із повним WAL chain до узгодженого consistent recovery target, який вкладається у погоджений RPO. Врахувати інцидентний час і встановити PITR target до першого підтвердженого пошкодження. Оскільки це physical PITR, відновити весь PostgreSQL instance у тимчасовий ізольований cluster, перевірити WAL replay/consistency, а потім експортувати лише Billing schema/дані для окремого аналізу. Не переключати інші production-модулі на відновлений старіший cluster.
4. **Перевірити контрольні кількості та суми до перемикання.** Порівняти invoice counts за `draft/issued/partially_paid/paid/cancelled`, унікальність Billing номерів і лічильника (`next_value > max(sequence_no)`), суму первісних виданих рахунків за валютою, суму підтверджених allocations, суму issued credit notes, `outstanding` за рахунками та загалом, кількість payments/import batches, inbox/outbox pending/DLQ і Odoo sync statuses. Звірити invoice/credit note IDs, Billing number, Odoo `x_billing_invoice_id`/journal number, суми, оплату й залишок з Odoo на одному cutoff; бухгалтер затверджує пояснення кожної різниці.
5. **Застосувати Billing-only recovery.** На спільному production cluster не робити cluster-wide PITR cutover. Зіставити дані з ізольованого recovery cluster з поточною production схемою Billing, Odoo та consumer projections; підготувати транзакційний merge/correction plan, що не зачіпає чужі схеми й не переписує вже видані рахунки. Якщо повну узгоджену схему відновити вибірково неможливо, оголосити загальносистемне DR: погодити з власниками всіх модулів зупинку, restore усього cluster і послідовне відновлення всіх сервісів. Після Billing-only correction перевірити сумісність міграцій/image, лічильник номерів, `/health`, `/ready` та read-only smoke; лише після sign-off від Наталії дозволити Billing writes.
6. **Безпечно відновити outbox та consumers.** Порядок після нижче; спершу reconcile невизначених публікацій, потім керований replay/redelivery, спостереження за inbox та чергами. Не робити bulk purge/replay усіх jobs.
7. **Закрити інцидент.** Зафіксувати restore point, backup ID, досягнуті RPO/RTO, втрачений/відновлений інтервал, суми та кількості до/після, Odoo reconciliation, помилки й підпис бізнес-власника. Провести post-incident review і призначити виправлення.

#### Outbox, RabbitMQ і застарілі події після старішого відновлення

- Звичайне відновлення — PITR до найновішої валідної точки; повідомлення в RabbitMQ не видаляються. Непубліковані outbox рядки, що є у відновленій БД, лишаються в черзі relay і публікуються зі своїми незмінними event IDs після reconciliation.
- Якщо відновлена копія старіша за вже зроблені commit-и, у БД можуть бути відсутні invoice/payment/outbox рядки, хоча RabbitMQ або Odoo вже бачили їх. Спершу тримати consumers/relay на паузі, зіставити Billing із Odoo та сусідніми read models за IDs/correlation/version, відновити відсутні бізнес-записи через погоджені idempotent reconciliation commands. Не створювати нові рахунки або повторно проводити Odoo записи навмання.
- Для кожного невизначеного outbox event перевірити event ID, наявність результату в consumer inbox/projection і відповідний Odoo state. Якщо доставка вже відбулася — не генерувати другий бізнес-факт. Якщо подію точно не доставлено — replay того самого payload з тим самим ID допустимий після перевірки.
- **Версії після rollback часу:** старіший backup відкотить `aggregate_version`/`invoiceVersion`, тому просто продовжити нумерацію з відновленої БД небезпечно — споживачі, що вже бачили більші версії, відкинуть події як stale. До відновлення зафіксувати monotonic `billing_recovery_epoch` у незалежному recovery ledger поза PITR-кластером; при rewind збільшити epoch. Новий версійований контракт Billing несе пару `(recoveryEpoch, aggregateVersion)` з `billing.outbox.recovery_epoch`, яку consumers порівнюють лексикографічно; новий epoch вищий за будь-який попередній незалежно від зменшеної aggregate version. Споживачі мають підтримати цю пару до ввімкнення recovery-публікацій.
- Після epoch bump не публікувати старі непубліковані рядки з відновленого outbox як нібито нові події незміненої історії. Звірити event ID з inbox/projections та Odoo, відновити бізнес-факти; позначити непотрібні старі outbox події superseded контрольованою audit-дією і створити нові recovery snapshot/reconciliation події з новими event IDs, актуальним станом, вищим epoch і `correlationId` інциденту. Точне правило supersede та recovery event має бути додане до outbox/event contract до реалізації. Не переписувати payload уже створених подій.
- Не replay-ити застарілий `invoiceVersion` поверх новішого стану. Consumers дедуплікують за event ID та відкидають меншу пару `(recoveryEpoch, aggregateVersion)`. Якщо contract ще не підтримує epoch, лишити consumers на паузі й виконати звірку/snapshot через read API; не відновлювати публікацію звичайних Billing events, доки споживачі не зможуть розпізнати актуальну версію.
- Залишити черги durable; відновлювати consumers із низьким prefetch/обмеженим темпом, спостерігати за DLQ, outbox backlog і розбіжностями проєкцій. ACK — лише після локального commit inbox + бізнес-ефекту. Після завершення reconciliation поступово відновити звичайний concurrency/rate.
- Для номерів рахунків ніколи не зменшувати counter і не повторно використовувати номер. Якщо у Odoo/backup виявлено issued number, якого немає у відновленому Billing, зупинити issue та виконати manual reconciliation до поновлення запису.

### Поточний етап роботи

**Етап 4 — аналітика й резервне копіювання: проєктний розділ підготовлено та уточнено.** View використовує явний Europe/Kyiv as-of date та показує `credited_amount`, тож баланс перевіряється як `original − paid − credited`. Валюта лишається динамічною, бо legacy CSV її не підтверджує. Додані картки метрик, макет директорського дашборду, план бекапу й runbook. RPO ≤ 5 хв, RTO ≤ 4 год і частоти/freshness — нові цілі для погодження з Іриною та Олегом; module-only recovery не відкатує shared PostgreSQL cluster, а старіший Billing state вимагає monotonic recovery epoch. Імена `reporting_orders`/`reporting_inventory` і consumer contract мають підтвердити відповідні команди. Далі — **Етап 5: самоперевірка й підготовка до захисту**.

## 7. Самоаналіз і самоперевірка

Оцінка нижче перевіряє повноту **проєктних артефактів**, а не працездатність реалізації. Методичка вимагає опис тестів, але не запуск коду; restore rehearsal, профілювання відсутнього CSV і міжкомандне погодження контрактів також не виконувалися.

### 7.1. Самоаналіз за етапами роботи

| Етап | Що виконано | Самооцінка та що лишається |
|---|---|---|
| 1. Outbox і сага | Спроєктовано `billing.outbox`, relay з lease/publisher confirms/retry, ADR хореографії проти оркестрації, Mermaid-сагу з точкою неповернення й compensation credit note. | **Виконано як проєкт.** Виправлено конкурентне захоплення lease, дубльовану семантику payment event і cancellation після dispatched. Потрібні погодження Orders/Inventory, event additions та перевірка контракту recovery epoch до реалізації. |
| 2. Сценарії збоїв й аудит | Є шість сценаріїв із передумовою, ін'єкцією, очікуванням, інваріантом, тестом і alert; sequence diagram SC-BIL-04; append-only `audit_log` зі структурою, діями, правами та архівуванням. | **Виконано як специфікація.** Виправлено плутанину audit ID/event ID і retention/delete. Не запускали fault-injection tests; retention term/access roles потребують затвердження. |
| 3. Міграція | Описано відомий профіль, правила мапінгу й дедуплікації, природний ключ, прогон dry run/import/replay, звіт, звірку до копійки, events та захист даних. | **Частково виконано.** Підготовлено план; повний `open_invoices.csv` відсутній, тому null/distinct/min/max/parse-error counts не отримані й нові дефекти не підтверджені. Рольові вердикти Наталії — навчальна симуляція, не фактичний підпис власниці даних; потрібні файл і реальне погодження. |
| 4. Аналітика й резервне копіювання | Є контракт `reporting_billing.receivables_aging`, картки трьох метрик, макети Billing і «Три цифри дня», визначення дебіторки, план backup та runbook із outbox/consumer recovery. | **Виконано як проєкт із погодженнями.** Виправлено Europe/Kyiv as-of date, арифметику credited amount, валютну невизначеність і scope shared-cluster PITR. RPO/RTO, freshness, Orders/Inventory report contracts та recovery epoch consumer contract ще мають бути погоджені; реальний restore test не проводився. |
| 5. Самоперевірка, захист і оформлення | Виконано самоаналіз за етапами та критеріями, зафіксовано корективи й відкриті питання. | **Самоперевірку виконано; підготовка до захисту часткова.** Нижче наведені контрольні питання для усної відповіді студента; відповіді й посилання/експорт діалогу ще потрібно додати перед здачею. |

### 7.2. Самоперевірка за критеріями оцінювання

| Критерій (максимум) | Статус | Підстава / що треба доробити |
|---|---|---|
| Outbox, relay, сага й ADR (1,5) | **Переважно покрито проєктом** | Таблиця, lease, at-least-once, компенсація, point of no return та два варіанти ADR є. Потрібні міжмодульне погодження й дизайн/контракт recovery epoch для всіх consumers. |
| Сценарії збоїв і тест-специфікації (1) | **Покрито специфікаціями** | Є сценарії з кейсу й чотири власні з інваріантами та перевірками. Це не результати виконаних тестів; код не запускався за умовами проєктної роботи. |
| Журнал аудиту (0,5) | **Переважно покрито** | Append-only структура, `correlationId`, actor, дії, ролі й права описані. Строк зберігання й доступ аудиторів треба погодити; retention робить лише additive archive. |
| Міграція (2) | **Частково покрито** | План, правила, один природний ключ, dedup table, report/reconciliation та privacy є. Не вистачає фактичної статистики повного файла, виявлених позаперелікових дефектів і фактичного погодження власниці. |
| Аналітика (1,5) | **Переважно покрито проєктом** | View і контракт, однозначні картки, дашборди та три цифри дня описані. Точні звітні контракти Orders/Inventory і freshness targets не підтверджені командами; SQL ще не проганявся проти реалізованої схеми. |
| Резервне копіювання й відновлення (1,5) | **Переважно покрито планом** | RPO/RTO обґрунтовано окремо від NFR-REL-01; є off-VM backup і runbook для outbox/consumers/shared cluster. RPO/RTO нові й не погоджені; відновлення не репетирували, фактичне вкладання в RTO не доведено. |

Офіційний бал не виставляється. Найбільші залежності для повного підтвердження — доступ до джерельного CSV, рішення Наталії, узгодження Orders/Inventory та успішна контрольована репетиція restore.

### 7.3. Корективи, внесені під час рецензування

1. `FOR UPDATE` не захищає рядки після commit, тому додано `locked_by`/`locked_until` та lease-алгоритм.
2. `billing.payment.received` залишено канонічною подією підтвердженого allocation; `billing.payment.allocated` не публікується.
3. Після `shipment.dispatched` резерв не знімається; повернення є окремим процесом.
4. Для повторного shipment додано розрізнення повторного `eventId` та нового `eventId` з тим самим `shipmentId`, із sequence diagram.
5. Для аудиту розділено `audit_record_id` і `source_event_id`; звичайний retention більше не видаляє append-only записи.
6. Для імпорту визначено один природний ключ `legacy_number_key`, рішення дедуплікації та статуси погодження власниці; відсутню статистику CSV не підмінено припущеннями.
7. В aging додано явний Europe/Kyiv as-of date, `credited_amount` та арифметичну перевірку залишку.
8. Ураховано, що physical PITR повертає весь PostgreSQL cluster; для старішого Billing стану передбачено recovery epoch, щоб consumers могли прийняти нову версію стану.

### 7.4. Питання для захисту

Студент відповів на вісім контрольних питань. Формулювання нижче збережені за змістом; у кількох місцях додані уточнення, щоб відповіді не суперечили рішенням документа.

1. Яку проблему вирішує transactional outbox і чому він усе одно допускає повторну доставку?
2. Як lease з `locked_by`/`locked_until` захищає relay із двома екземплярами, і в якому вікні можливий повтор publish?
3. Чому обрано хореографію, що стане складнішим для 15 кроків і як виявити завислу сагу?
4. Що робить Billing при `orders.order.cancelled` до та після `inventory.shipment.dispatched`? Чому issued invoice не редагується?
5. Як `legacy_number_key`, точний дублікат і конфлікт суми/клієнта впливають на повторний імпорт?
6. Як перевірити `original_amount − paid_amount − credited_amount = outstanding_amount`, зокрема для частково оплаченого та legacy рахунку?
7. Чому старіший backup може вимагати `recovery_epoch`, і чому не можна просто повторно опублікувати весь outbox?
8. Які RPO/RTO запропоновані, що каже NFR-REL-01 і що ще має бути погоджено/перевірено?

#### Відповіді студента

1. Без outbox зміна в БД і публікація в RabbitMQ є двома окремими діями, тож між ними може статися збій: рахунок уже є, а події немає, або навпаки. Outbox записує подію в ту саму транзакцію, що й рахунок, а relay публікує її пізніше. Relay може впасти після publisher confirm, але до запису `published_at`, тому подія може бути доставлена повторно. Отже, доставка — at-least-once, і споживачеві все одно потрібна idempotency.
2. Relay у короткій транзакції бере рядки через `FOR UPDATE SKIP LOCKED` і ставить `locked_by` та `locked_until`. Другий екземпляр пропускає рядки з активним lease. Якщо перший упав, після завершення lease їх може забрати інший. Повтор можливий між publisher confirm та записом `published_at`; той самий event ID робить його безпечним для idempotent consumer.
3. Обрана хореографія, бо Billing уже сам споживає `inventory.shipment.dispatched` і `orders.order.cancelled` за контрактами ЛР3, а власність над рахунками й кредит-нотами лишається в Billing. Для 15 кроків ускладняться наскрізна картина (стан розподілений між подіями), керування timeout/компенсаціями й налагодження. Зависання виявляється за `correlationId`/`orderId`, очікуваними переходами й SLA, наприклад alert «shipment є, invoice немає за N хвилин», а також за outbox backlog і DLQ.
4. До `dispatched` рахунок за цим shipment ще не виставляється; якщо є пов'язаний draft, Billing скасовує його без номера. Після `dispatched` резерв уже неактивний і cancellation запускає окремий процес повернення. Для виданого неоплаченого рахунку кредит-нота можлива після підтвердження cancellation/повернення; якщо є часткова оплата або стан неоднозначний — manual review. Виданий рахунок не редагують: це пронумерований фінансовий документ, який міг бути переданий в Odoo і клієнту; корекцію роблять окремим документом, зберігаючи історію.
5. `legacy_number_key` є єдиним бізнес-ключем upsert. Якщо ключа ще немає — рядок може бути імпортований після валідації. Точний дублікат за значущими полями пропускається без створення нового рахунку; конфлікт того самого ключа з іншою сумою/клієнтом іде на ручний розгляд. Різні ключі з тим самим клієнтом, датою та сумою позначаються як підозрілий дубль, але автоматично не зливаються.
6. Перевірка — `original_amount − paid_amount − credited_amount = outstanding_amount`. Часткова оплата збільшує `paid_amount`; видана кредит-нота відображається окремо у `credited_amount`; обидві зменшують залишок, не змінюючи первісну суму. Для legacy рахунку ті самі рівності звіряються після імпорту з Odoo на однаковий cutoff і в тій самій валюті.
7. Старіший backup може повернути `aggregate_version`/`invoiceVersion` назад. Recovery epoch — перша складова пари `(recoveryEpoch, aggregateVersion)`, яку споживачі порівнюють лексикографічно; новий epoch дає відновленому актуальному стану вищий порядок, навіть якщо локальний лічильник версій менший. Не можна сліпо повторити весь outbox: частина подій уже доставлена або застаріла. Треба звірити кожну невизначену подію з inbox, проєкціями та Odoo; відновлений стан публікувати контрольованим recovery/reconciliation способом.
8. Запропоновано RPO ≤ 5 хв і RTO ≤ 4 год; обидва значення нові й потребують погодження Іриною Мельник та Олегом Савчуком і перевірки restore rehearsal. NFR-REL-01 вимагає не втрачати й не дублювати підтверджені замовлення при недоступності одного модуля до 10 хв; це вимога до міжмодульного обміну, а не цілі втрати БД. Також потрібно звірити цілі з планом бекапу ЛР4 і підтвердити їх тестовим відновленням: бекап, який не перевіряли відновленням, не можна вважати надійним.

**Поточний етап: Етап 5 — самоаналіз, самоперевірку та відповіді на контрольні питання оформлено.** Перед здачею ще потрібні посилання/експорт діалогу та закриття відкритих погоджень і даних, зазначених у самооцінці.

