# Згенеруй задачу для лабораторної 4

> згенеруй задачу для лабораторної 4 на основі попередніх даних

<details><summary>4 previous messages</summary>

> Перегляну файли та попередні матеріали в робочій теці, щоб сформулювати завдання для лабораторної 4 на їх основі.
>
> <details><summary>Ran 6 commands</summary>
>
> - Ran `Get-ChildItem -Force | Select-Object Mode,Length,LastWriteTime,Name`
> - Ran `rg --files`
> - Ran `Get-Content README.md; Get-Content lab-01.md; Get-Content lab-02.md; Get-Content lab-03.md; Get-Content lab-04.md; Get-Content result\yehoian-valentyn\lab3.md; Get-Content result\yehoian-valentyn\lab-03-notifications-reporting-yehoian.md`
> - Ran `Get-Content lab-04.md; Get-Content lab-03.md; Get-Content result\yehoian-valentyn\lab3.md -TotalCount 180`
> - Ran `Get-Content lab-04.md | Select-Object -Skip 115; Get-Content README.md | Select-Object -Skip 190 -First 100; Get-ChildItem result\yehoian-valentyn`
> - Ran `Get-Content lab-04.md | Select-Object -Skip 205 -First 85; Get-Content result\yehoian-valentyn\ADR-0005-email-unavailable-notifications.md -TotalCount 50`
>
> </details>
>
> Попередні матеріали показують, що ваш наскрізний модуль — Notifications / Reporting, зі стеком і контрактами з ЛР3 та окремим рішенням щодо SMTP. Підготую персоналізоване формулювання завдання ЛР4: воно збереже ці рішення як вихідні умови й окреслить артефакти, які треба спроєктувати.
>
> <details><summary>Ran a command</summary>
>
> - Ran ``@'
> # Лабораторна робота 4 — персоналізоване завдання
>
> **Студент:** Валентин Єгоян  
> **Модуль:** Notifications / Reporting  
> **Тема:** Контейнеризація, CI/CD та розгортання КПС «КавоХаб»  
> **Вихідні матеріали:** ЛР1–ЛР3, `openapi.yaml`, `asyncapi.yaml`, `ADR-0005-email-unavailable-notifications.md`.
>
> ## Мета
>
> Спроєктувати відтворювану збірку, перевірку й розгортання модуля Notifications / Reporting у складі «КавоХаб». Рішення має враховувати його API та подієві контракти, обмеження доступності електронної пошти, обробку RabbitMQ-повідомлень і звіти. Робочий код, збірку образу та запуск сервісів виконувати не потрібно: здається проєктний документ з чернетками конфігурацій, діаграмами й поясненням рішень.
>
> ## Зафіксовані вихідні умови з попередніх робіт
>
> - Notifications / Reporting — окремий сервіс, який споживає події RabbitMQ; він не створює бухгалтерські записи в Odoo.
> - Подія та зміна локальних даних фіксуються транзакційно; ACK RabbitMQ виконується після commit. Дублікати подій відкидаються за `(source, event.id)`.
> - Повідомлення клієнтам і працівникам доставляються через окремий outbox-worker. Збій SMTP не повинен повертати вже оброблену подію в чергу бізнес-подій.
> - За ADR-0005: SMTP connect timeout — 5 с, send timeout — 30 с; максимум 3 спроби загалом; інтервал між спробами — 5 хв ±10%; адресні постійні помилки не повторюються; помилки автентифікації/конфігурації зупиняють worker без витрати спроб.
> - RabbitMQ-повтори мають окремий ліміт і механізм від повторів SMTP та отримання PDF з Odoo. Для PDF у ЛР3 визначено до 3 спроб із кроком 5 хв.
> - Повторне споживання події, заміна контейнера або перезапуск worker не мають створювати дубль листа. Події можуть надходити не за порядком; лист із рахунком очікує відвантаження максимум 24 години.
> - У ЛР3 залишилися відкритими питання щодо поштового провайдера й його ідемпотентності, доступу до PDF в Odoo, джерела email та retention. Для ЛР4 вважати їх зовнішніми передумовами: зафіксувати, як вони впливають на конфігурацію й експлуатацію, не видаючи припущення за погоджений факт.
> - API Notifications має OpenAPI-контракт із `/health`; на ЛР4 окремо визначити readiness `/ready`. Контракти зберігаються/перевіряються на CI, у тому числі контрактні тести та приклади для mock.
> - Local працює в Docker Compose; локальна система має вкладатися у 16 ГБ RAM (бажаний мінімум 8 ГБ). Staging — одна VM із Docker, доступ через SSH-ключ. GitHub та GHCR — наявна інфраструктура.
> - Production обирається з урахуванням фактів із розділу 5.1 `lab-04.md`: офісний сервер, перебої електрики й інтернету, доступ менеджерів ззовні, хмарний бюджет до 100 USD/місяць, відсутність DevOps-команди й побажання ІТ-адміністратора мати просте розгортання та швидкий відкат.
>
> ## Завдання
>
> ### 1. Розгортання та вибір production
>
> 1. Створити C4 Deployment-діаграми для local, staging і production. Показати Notifications / Reporting, PostgreSQL, RabbitMQ, Keycloak, Odoo, Mailpit або поштовий провайдер, зовнішні межі довіри, порти й доступи.
> 2. Порівняти реалістичні варіанти production та обрати один. Оформити ADR із наслідками для доступності, вартості, резервного копіювання, доступу ззовні й супроводу однією людиною.
> 3. Зафіксувати спільні Compose-імена, мережі, профілі, порт модуля (у базовому ландшафті — 8105), окрему БД/схему та окремого користувача PostgreSQL.
>
> ### 2. Образ і конфігурація
>
> 1. Підготувати пояснену чернетку багатоетапного Dockerfile для стеку, обраного в ЛР1, та `.dockerignore`. Вказати очікуваний розмір образу, непривілейованого користувача, версіонування базового образу, поведінку сигналів завершення та виведення логів.
> 2. Спроєктувати `/health` (liveness) і `/ready` (readiness). Вирішити, чи критичні для готовності БД, міграції та RabbitMQ; SMTP і Odoo мають оцінюватися з огляду на задокументований деградований режим. Задати коди, тайм-аути й поведінку при частковій недоступності.
> 3. Скласти таблицю env-змінних і `.env.example`: мінімум DB, RabbitMQ, OIDC/Keycloak, SMTP, Odoo PDF API, рівень логування, тайм-аути й ліміти повторів. Розділити несекретну конфігурацію та секрети, пояснити їх походження й ротацію на кожному середовищі.
> 4. Додати Compose-фрагмент для сервісу, одноразового контейнера міграцій, healthcheck, мережі, профілю та залежностей. Визначити поведінку при зупинці/перезапуску worker, щоб повторне підняття не спричиняло дубль доставки.
>
> ### 3. CI/CD, реліз і відкат
>
> 1. Спроєктувати GitHub Actions-конвеєр для монорепозиторію: тригери й фільтри шляхів, lint, unit/integration та contract-check за OpenAPI/AsyncAPI, збірка й сканування образу, публікація в GHCR, staging deploy і smoke-перевірка.
> 2. Вказати гейти, артефакти, права GitHub token, фіксацію сторонніх actions за SHA, роботу із секретами, теги образів і приблизний час етапів. Один образ із тегом SHA коміту просувати між середовищами без повторної збірки; `latest` не використовувати.
> 3. Визначити спосіб production-релізу для Notifications / Reporting, критерії успішності/невдачі, автоматичний та ручний відкат. Описати вплив заміни на RabbitMQ consumer, unacked-повідомлення, outbox, SMTP-спроби й активні таймери очікування shipment.
> 4. Провести письмове «навчання з відкату»: нова версія має дефект — наприклад, readiness постійно повертає 503 або smoke-перевірка виявляє помилку. Показати хронологію від merge до виявлення та повернення попереднього образу, включно з рішеннями щодо БД і черг.
>
> ### 4. Міграція expand / contract
>
> Для зміни з методички — перенесення шаблонів із коду до таблиці `notification_template` із версіями — описати сумісну міграцію. Таблиця кроків має показати версію коду, DDL/перенесення даних, читання/запис, поведінку повідомлень у черзі, можливість відкату та умову переходу до contract. Врахувати, що старі повідомлення можуть бути доставлені вже після розгортання нової версії й що шаблон має бути відтворюваним для повторної спроби листа.
>
> ### 5. Runbook і спостереження за релізами
>
> 1. Скласти runbook для staging і production: передумови, послідовність кроків, перевірки, smoke-запити, критерії відкату, команда/процедура повернення попереднього тегу та журналювання релізу.
> 2. Як додаткове завдання Notifications / Reporting, спроєктувати сповіщення про кожне розгортання й відкат усіх модулів та щотижневий звіт для Олега Савчука. Вказати канал, адресатів і поля (модуль, тег образу, commit SHA, автор, середовище, результат, тривалість, причина відкату). Не надсилати секрети чи вміст листів.
> 3. Визначити, як доставлятимуться ці сповіщення, якщо сам Notifications / Reporting або пошта недоступні. Передбачити незалежний резервний канал (наприклад, журнал CI/GitHub) і не покладатися на сервіс, про розгортання якого надсилається повідомлення.
>
> ## Очікувана структура документа
>
> 1. Контекст і успадковані рішення ЛР3.
> 2. C4 Deployment для трьох середовищ і ADR production.
> 3. Образ, health/readiness, змінні середовища й Compose.
> 4. CI/CD: Mermaid-схема та таблиця етапів/гейтів.
> 5. Стратегія релізу та відкату; сценарій навчального відкату.
> 6. Expand/contract-міграція шаблонів.
> 7. Runbook і звітність про розгортання.
> 8. Журнал нових рішень, припущення й відкриті питання.
> 9. Самоперевірка за критеріями з `lab-04.md` та відповіді щонайменше на п’ять контрольних питань.
>
> ## Критерій завершення
>
> Документ дає змогу іншому адміністратору зрозуміти, як безпечно зібрати, перевірити, розгорнути й відкотити Notifications / Reporting та як цей процес взаємодіє з БД, RabbitMQ, Odoo і поштовим провайдером. Усі непідтверджені рішення позначені як припущення або відкриті питання. Офіційна оцінка в межах цього завдання не виставляється.
> '@ | Set-Content -Encoding utf8 result\yehoian-valentyn\lab-04-task-notifications-reporting-yehoian.md
> Get-Item result\yehoian-valentyn\lab-04-task-notifications-reporting-yehoian.md | Select-Object FullName,Length``
>
> </details>
</details>

Підготував персоналізоване завдання для ЛР4 на основі матеріалів ЛР3, контрактів Notifications / Reporting і ADR-0005 щодо SMTP.

[Відкрити завдання ЛР4](./corporate-software-systems-lessons/result/yehoian-valentyn/lab-04-task-notifications-reporting-yehoian.md)

У документі зазначені вихідні умови, потрібні артефакти, очікувана структура та критерії завершення. Це формулювання завдання, а не готове розв’язання лабораторної.

> ЛР4. Мій варіант production: одна хмарна VM з Docker Compose (як staging).\
> Чому: бюджет до 100 USD/міс, перебої світла й інтернету в офісі, один ІТ-адміністратор, простий відкат зміною тегу образу.\
> Альтернативи: офісний сервер; Kubernetes.\
> Бекапи: щоденний дамп PostgreSQL у зовнішнє сховище (припущення).\
> \
> Зроби ADR production (альтернативи, рішення, наслідки) і C4 Deployment для local, staging, production у Mermaid. Познач припущення. Перевір як рецензент.

<details><summary>2 previous messages</summary>

> Додам до завдання ADR і три Mermaid-діаграми, відокремлюючи задані вами рішення від припущень, а потім перевірю їх як архітектурний рецензент — зокрема доступність ззовні, межі мережі та відновлення після відмови VM.
>
> <details><summary>Ran 3 commands</summary>
>
> - Ran `Get-Content result\yehoian-valentyn\lab-04-task-notifications-reporting-yehoian.md -Tail 30; Get-Content lab-04.md | Select-Object -Skip 85 -First 25`
> - Ran `Get-ChildItem -Recurse -Filter '*lab-04*' | Select-Object FullName,Length`
> - Ran ````New-Item -ItemType Directory -Force result\yehoian-valentyn | Out-Null
> @'
> # ЛР4 — ADR production та C4 Deployment
>
> **Модуль:** Notifications / Reporting  
> **Статус ADR:** запропоновано  
> **Дата:** 2026-11-30  
> **Рішення:** одна хмарна VM із Docker Compose для production.
>
> ## ADR: Середовище production
>
> ### Контекст
>
> «КавоХаб» має один офісний сервер, один інтернет-провайдер і перебої електрики тривалістю до чотирьох годин за наявності ДБЖ лише на 20 хвилин. Менеджери мають працювати з телефонів звідусіль, а простої впливають на відвантаження того ж дня. Супровід виконує один ІТ-адміністратор два дні на тиждень, окремої DevOps-команди немає. Хмарні витрати обмежені 100 USD/місяць. GitHub і GHCR уже використовуються. Для staging передбачена одна VM з Docker та SSH-доступом.
>
> ### Розглянуті альтернативи
>
> | Варіант | Переваги | Недоліки / ризики |
> |---|---|---|
> | Одна хмарна VM + Docker Compose | Доступна через інтернет незалежно від офісних перебоїв; проста модель, подібна до staging; знайомі Docker/Compose; відкат можна виконати поверненням попереднього тегу образу | Одна VM лишається єдиною точкою відмови; потрібні захист публічних endpoint-ів, оновлення ОС, моніторинг і перевірене відновлення; бюджет може бути обмежений диском, трафіком і керованими backup-послугами |
> | Офісний сервер + Docker Compose | Сервер уже є; контроль над обладнанням і локальною мережею; немає щомісячної плати за compute | Перебої живлення/інтернету переривають доступ; офісний канал — єдина точка входу; доступ ззовні потребує безпечної публікації; розміщення нової системи конкурує за ресурси й диск з наявними сервісами |
> | Kubernetes | Є стандартні механізми оркестрації, health probes, rolling updates і масштабування | Для системи цього масштабу додає складність кластеру, оновлень, мережі та діагностики; потребує навичок і постійного супроводу, яких немає; витрати й операційний тягар можуть не вкладатися в бюджет та доступність одного адміністратора |
>
> ### Рішення
>
> Обрати **одну хмарну VM з Docker Compose** для production. Staging також залишається на окремій VM, щоб перевіряти реліз у подібній конфігурації, але staging і production мають бути ізольовані: окремі облікові дані, мережі, бази/схеми та секрети. Образ збирається один раз у CI, отримує незмінний тег за commit SHA у GHCR і просувається між середовищами. Відкат змінює deployment на попередній перевірений SHA-тег і запускає smoke/readiness-перевірки.
>
> PostgreSQL отримує щоденний дамп у зовнішнє сховище — це **припущення**, яке треба підтвердити для конкретного провайдера, вартості, шифрування та доступів. Дамп не є повноцінною стратегією відновлення, доки не визначено retention і не перевірено процедуру restore. Odoo лишається у хмарі партнера й доступний з VM через HTTPS; поштовий провайдер та зовнішнє сховище також розташовані поза VM.
>
> ### Наслідки
>
> **Позитивні:** production не залежить від офісного живлення та каналу; використовується знайома модель Compose; простіше навчити адміністратора; staging наближений до production; за наявності попереднього образу rollback не потребує перебудови.
>
> **Негативні та прийняті ризики:** збій VM, її диска, облікового запису хмарного провайдера або мережі VM може зупинити всю систему; Compose на одній VM не забезпечує автоматичної високої доступності; відновлення залежить від якості зовнішніх backup-ів; публічний доступ до CRM/API вимагає TLS, firewall та керованого адміністрування секретів. Повернення коду не скасовує автоматично зміни даних і не робить несумісну міграцію безпечною — для цього потрібен expand/contract.
>
> ### Припущення та відкриті перевірки
>
> - **A1 (припущення):** VM, диски, зовнішнє сховище дампів, трафік і резерви вкладаються у 100 USD/місяць; потрібен розрахунок за конкретним провайдером і регіоном.
> - **A2 (припущення):** зовнішнє сховище підтримує приватний доступ, шифрування та lifecycle/retention; це слід підтвердити.
> - **A3 (припущення):** обраний хмарний провайдер дає статичну адресу або керований ingress із TLS у межах бюджету.
> - **A4 (припущення):** щоденного backup достатньо як початкової цілі; значення RPO/RTO та частота backup для пікового сезону мають бути погоджені бізнесом.
> - **A5 (припущення):** обслуговування VM і реагування поза робочими днями покладається на доступного чергового/провайдера або приймається як ризик; нинішній графік Олега не забезпечує нічне чергування.
> - Під час першого введення в експлуатацію необхідно виконати тест відновлення PostgreSQL з зовнішнього дампу та зафіксувати тривалість і результат.
>
> ## C4 Deployment
>
> Діаграми показують спрощений розгортальний зріз наскрізної системи, з акцентом на Notifications / Reporting. Усі числові порти локального ландшафту взяті з README; production адреси навмисно показані як умовні DNS-імена. Приватні порти БД і брокера не публікуються в інтернеті.
>
> ### Local
>
> ```mermaid
> flowchart TB
>   dev["Розробник / ноутбук"]
>   subgraph local["Local — Docker Compose на ноутбуці"]
>     edge["Reverse proxy / локальний доступ\nlocalhost"]
>     subgraph appnet["Мережа app — внутрішня"]
>       n["Notifications / Reporting\ncontainer :8105"]
>       crm["CRM :8101"]
>       ord["Orders :8102"]
>       inv["Inventory :8103"]
>       bil["Billing :8104"]
>       pg[("PostgreSQL 17+\nокрема схема та user для кожного модуля")]
>       mq[("RabbitMQ\nkavohub.events :5672")]
>       kc["Keycloak\n:8080"]
>     end
>     subgraph mocknet["Мережа mocks — локальні заглушки"]
>       mail["Mailpit SMTP :1025\nUI :8025"]
>       odoo["Odoo mock / WireMock\n:8090"]
>       np["WireMock / зовнішні API mocks\n:4010–4014"]
>     end
>   end
>   dev -->|"HTTP localhost:8105"| edge
>   edge --> n
>   n --> pg
>   n --> mq
>   n -. "OIDC/JWKS" .-> kc
>   n -->|"SMTP"| mail
>   n -. "read-only PDF adapter mock" .-> odoo
>   ord --> mq
>   inv --> mq
>   bil --> mq
> ```
>
> ### Staging
>
> ```mermaid
> flowchart TB
>   staff["Команда / бізнес-перевірка"]
>   ci["GitHub Actions CI"]
>   ghcr[("GHCR\nimmutable image: commit SHA")]
>   subgraph vmstg["Staging trust boundary — одна VM з Docker"]
>     fw["Firewall: HTTPS ingress; SSH за ключем\nлише адміністративний доступ"]
>     proxy["Reverse proxy\nTLS termination"]
>     subgraph stgnet["Private Docker network"]
>       app["Notifications / Reporting\ncontainer :8105"]
>       modules["CRM / Orders / Inventory / Billing"]
>       pg[("PostgreSQL\nstaging data only")]
>       mq[("RabbitMQ\nstaging vhost")]
>       kc["Keycloak\nstaging realm/clients"]
>     end
>   end
>   mail["Mailpit або staging SMTP\nбез реальних клієнтів"]
>   odoo["Odoo sandbox/mock\nHTTPS"]
>   ci -->|"SSH deploy після CI gate"| fw
>   ci --> ghcr
>   ghcr -->|"pull exact SHA"| fw
>   staff -->|"HTTPS staging URL"| fw
>   fw --> proxy --> app
>   app --> pg
>   app --> mq
>   app -. "OIDC/JWKS" .-> kc
>   app -->|"SMTP test"| mail
>   app -. "PDF read-only" .-> odoo
>   modules --> mq
> ```
>
> ### Production
>
> ```mermaid
> flowchart TB
>   users["Менеджери / працівники\nтелефони та браузери"]
>   ci["GitHub Actions\nmanual approval production"]
>   ghcr[("GHCR\nпідписаний/перевірений image\nimmutable commit SHA")]
>   subgraph cloud["Cloud provider trust boundary"]
>     ingress["Firewall + TLS ingress\nлише HTTPS назовні"]
>     subgraph vmprod["Production VM — Docker Compose"]
>       proxy["Reverse proxy\nTLS / routing"]
>       subgraph priv["Private Docker network — не експонується"]
>         app["Notifications / Reporting\ncontainer :8105"]
>         modules["CRM / Orders / Inventory / Billing"]
>         pg[("PostgreSQL\nproduction data; least-privilege users")]
>         mq[("RabbitMQ\nprivate vhost / credentials")]
>         kc["Keycloak\nproduction realm"]
>       end
>       agent["Backup / monitoring agent\nlogs, metrics, health"]
>     end
>   end
>   storage[("Зовнішнє сховище\nзашифровані щоденні дампи\nприпущення")]
>   odoo["Odoo партнера\nHTTPS API; read-only для Notifications"]
>   smtp["Поштовий сервіс\nSMTP/TLS — провайдера ще узгодити"]
>   ci -->|"після approval: SSH deploy"| ingress
>   ci --> ghcr
>   ghcr -->|"pull exact SHA"| ingress
>   users -->|"HTTPS з будь-якої мережі"| ingress
>   ingress --> proxy --> app
>   app --> pg
>   app --> mq
>   app -. "OIDC/JWKS" .-> kc
>   app -->|"SMTP/TLS; outbox retries"| smtp
>   app -. "отримання PDF, read-only" .-> odoo
>   pg -->|"щоденний dump; шифрування та retention треба підтвердити"| storage
>   agent -. "health/logs/metrics" .-> app
> ```
>
> ## Рецензія
>
> ### Що узгоджено
>
> - Хмарна VM відповідає заданим обмеженням офісної електрики та інтернету краще, ніж локальне розміщення, і зберігає операційну простоту Compose.
> - Staging і production використовують подібну модель, але в діаграмі розділені дані, секрети та RabbitMQ vhost.
> - У діаграмах показані зовнішні залежності, межі довіри й недоступність приватних портів з інтернету; production notifications читає Odoo для PDF, а SMTP винесений за межі VM.
> - Тег SHA дозволяє повернутися до попереднього образу без перебудови. Це не підміняє сумісні міграції БД.
>
> ### Що треба уточнити до затвердження ADR
>
> 1. **Бюджет:** «до 100 USD/міс» є верхньою межею, а не підтвердженою оцінкою. Порахувати VM, диск/snapshots, egress, backup storage, DNS/TLS/ingress і податки; залишити резерв на піковий сезон.
> 2. **Надійність однієї VM:** це єдина точка відмови для API, БД і брокера. Для дорогого простою потрібні погоджені RTO/RPO, моніторинг поза VM і короткий runbook відновлення/пересоздання VM.
> 3. **Backup:** щоденний dump може втратити до доби змін. Для повідомлень важливо узгодити консистентне відновлення PostgreSQL разом із RabbitMQ/outbox; визначити retention, шифрування, ключі, обмеження доступу й регулярний restore drill.
> 4. **Відкат:** повернення тегу безпечне лише для сумісної схеми. Міграції — expand/contract; destructive contract крок не має входити в той самий rollback-віконний реліз.
> 5. **Зовнішній доступ і секрети:** потрібні TLS, firewall allowlist для SSH, MFA/короткоживучі ключі де можливо, окремі secrets на staging/prod та ротація. Паролі не повинні зберігатися у відкритому тексті на сервері чи в образі.
> 6. **Повідомлення при оновленні:** consumer має коректно зупинитися й дати завершитися in-flight транзакціям; непідтверджені RabbitMQ повідомлення повертаються брокеру. Outbox зберігається у БД, але зовнішня SMTP-відправка може мати невизначений результат при аварії після прийняття листа провайдером; це відомий ризик ADR-0005.
> 7. **Діаграми:** перед реалізацією перевірити фактичні протоколи/порти й компонування у спільному Compose. Локальний порт Notifications — 8105; інші локальні порти відповідають README.
>
> **Висновок рецензента:** напрямок рішення обґрунтований заявленими обмеженнями та можливостями команди. ADR можна прийняти умовно, після бюджетного розрахунку та погодження RPO/RTO, backup retention і процедури перевіреного відновлення. Це висновок рецензії, не підтвердження цих припущень.
> '@ | Set-Content -Encoding utf8 result\yehoian-valentyn\lab-04-production-adr-deployment-yehoian.md
> Get-Item result\yehoian-valentyn\lab-04-production-adr-deployment-yehoian.md | Select-Object FullName,Length````
>
> </details>
</details>

Підготував ADR і Mermaid C4 Deployment для local, staging та production в [окремому документі](./corporate-software-systems-lessons/result/yehoian-valentyn/lab-04-production-adr-deployment-yehoian.md).

Рецензентський висновок: хмарна VM із Compose обґрунтована умовами офісу та можливостями супроводу. Перед затвердженням треба підтвердити, що всі витрати вкладаються в бюджет, узгодити RPO/RTO, retention дампів і регулярно перевіряти відновлення. Одна VM лишається єдиною точкою відмови; повернення попереднього тегу безпечне за умови сумісної міграції БД.

> Приймаю ADR і C4 Deployment. Уточнення: бюджет A1 рахуємо для двох VM (staging і production). Keycloak у production - припущення.\
> \
> Далі образ і конфігурація. Мій обраний стек: [ВПИШІТЬ ВАШ СТЕК З ЛР1].\
> \
> Зроби:\
> 1\. Багатоетапний Dockerfile і .dockerignore: непривілейований користувач, базовий образ з фіксованою версією, SIGTERM з коректною зупинкою consumer і worker, логи в stdout JSON, очікуваний розмір образу.\
> 2\. /health (liveness) і /ready (readiness): критичні для ready - БД, міграції, RabbitMQ. SMTP і Odoo не блокують ready, але показуються як degraded. Коди, тайм-аути, часткова недоступність.\
> 3\. Таблиця env-змінних і .env.example: DB, RabbitMQ, OIDC, SMTP (таймаути 5 с і 30 с), Odoo PDF API, рівень логів, ліміти повторів (3 спроби, 5 хв ±10%). Окремо секрети й несекрети, походження і ротація по середовищах.\
> 4\. Compose-фрагмент: сервіс, одноразовий контейнер міграцій, healthcheck, мережі, профіль, залежності. Що відбувається при перезапуску worker, щоб не було дубля листа.\
> \
> Познач припущення. Перевір як рецензент.

<details><summary>2 previous messages</summary>

> Перевірю ЛР1 на зафіксований стек. Якщо його там немає, позначу стек для прикладу як припущення, щоб не приписувати вам незатверджене рішення, і підготую всі запитані артефакти для цього варіанта.
>
> <details><summary>Ran 4 commands</summary>
>
> - Ran `rg -n -i "стек|fastapi|python|nestjs|typescript|asp.net|spring|go|ADR-0001|ADR-0002" result\yehoian-valentyn README.md lab-01.md`
> - Ran `Get-ChildItem result\yehoian-valentyn | Select-Object Name,Length`
> - Ran ````@'
>
> ---
>
> # ЛР4 — образ і конфігурація Notifications / Reporting
>
> > **Уточнення до ADR із попереднього розділу:** A1 стосується сукупних витрат **двох VM** — staging і production — разом із дисками, трафіком і зовнішнім сховищем backup. Це ще треба підтвердити розрахунком за обраним хмарним провайдером. Розміщення Keycloak у production є **припущенням**, а не погодженим фактом; потрібно перевірити, чи його реально обслуговувати на тій самій VM і як відновлюватиметься realm/config.
>
> ## Важливе припущення про стек
>
> У наданих файлах ЛР1 не знайдено ADR із вибраним стеком. Для конкретних чернеток нижче тимчасово використано **Python 3.12 + FastAPI + Uvicorn**. Це **припущення для прикладу**; перед здачею замінити його на стек із фактичного ADR ЛР1. Міграції показано командою Alembic, AMQP-клієнт і PostgreSQL-драйвер мають бути зафіксовані у lock-файлі залежностей.
>
> ## 1. Dockerfile і .dockerignore
>
> ### Dockerfile (проєктна чернетка)
>
> ```dockerfile
> # syntax=docker/dockerfile:1.7
> # Для production tag слід додатково зафіксувати digest після перевірки в registry.
> FROM python:3.12.8-slim-bookworm AS build
> ENV PIP_DISABLE_PIP_VERSION_CHECK=1 PIP_NO_CACHE_DIR=1 PYTHONDONTWRITEBYTECODE=1
> WORKDIR /build
> RUN python -m venv /opt/venv
> ENV PATH="/opt/venv/bin:$PATH"
> COPY requirements.lock ./requirements.lock
> RUN pip install --no-cache-dir --require-hashes -r requirements.lock
> COPY pyproject.toml ./
> COPY src ./src
> RUN pip install --no-cache-dir --no-deps .
>
> FROM python:3.12.8-slim-bookworm AS runtime
> ENV PATH="/opt/venv/bin:$PATH" \
>     PYTHONDONTWRITEBYTECODE=1 \
>     PYTHONUNBUFFERED=1 \
>     PORT=8105
> RUN groupadd --system --gid 10001 app \
>  && useradd --system --uid 10001 --gid app --home-dir /app --no-create-home app \
>  && mkdir -p /app \
>  && chown app:app /app
> WORKDIR /app
> COPY --from=build --chown=app:app /opt/venv /opt/venv
> USER 10001:10001
> EXPOSE 8105
> STOPSIGNAL SIGTERM
> # Один процес API; Uvicorn коректно обробляє SIGTERM і завершує активні запити.
> # Compose задає stop_grace_period, довший за graceful shutdown timeout.
> CMD ["uvicorn", "kavohub_notifications.main:app", "--host=0.0.0.0", "--port=8105", "--workers=1", "--timeout-graceful-shutdown=30", "--access-log"]
> ```
>
> `requirements.lock` має містити точні версії й хеші; runtime-образ не включає compiler/toolchain або вихідний код збірки. Образ ідентифікується commit SHA, не `latest`. Для стабільності базовий образ у pipeline фіксується як `python:3.12.8-slim-bookworm@sha256:<перевірений-digest>`; digest навмисно не вигадується у документі й має бути отриманий із registry при затвердженні.
>
> Для consumer/outbox worker використовується той самий image, але окрема команда процесу (див. Compose нижче). Worker має обробляти SIGTERM: припинити отримання нових delivery, дочекатися завершення поточної DB-транзакції й ACK лише після commit; якщо не встиг завершити до grace period, закрити з'єднання без ACK, аби RabbitMQ перевидав повідомлення. Код worker повинен встановлювати shutdown handler і мати кінцевий час очікування. Контейнеру дається `stop_grace_period: 45s` (довше за 30-секундний HTTP graceful timeout). `exec`-форма `command` забезпечує, що процес отримує сигнал без shell-посередника.
>
> **Очікуваний розмір:** приблизно 120–220 MB стисненого runtime image (оцінка-припущення; залежить від бібліотек і архітектури). Зменшується slim-base, відсутністю build tools у runtime, кешу pip і тестових залежностей. Перед релізом розмір потрібно виміряти в CI; це проєктний очікуваний діапазон, не результат фактичної збірки.
>
> ### `.dockerignore`
>
> ```gitignore
> .git/
> .github/
> .venv/
> venv/
> __pycache__/
> *.py[cod]
> .pytest_cache/
> .mypy_cache/
> .ruff_cache/
> .coverage
> htmlcov/
> .env
> .env.*
> !.env.example
> secrets/
> *.pem
> *.key
> *.p12
> *.log
> dist/
> build/
> *.egg-info/
> tests/
> ```
>
> Тести не потрапляють до runtime build context; CI запускає їх із checkout до побудови образу. Файли секретів і локальні `.env` виключені, а `.env.example` лишається документацією без справжніх credentials.
>
> ## 2. Liveness і readiness
>
> | Endpoint | Перевірки | Відповіді | Тайм-аути / поведінка |
> |---|---|---|---|
> | `GET /health` | Процес HTTP-сервера відповідає; без запитів до БД, RabbitMQ, SMTP або Odoo | `200` якщо процес живий; `503` якщо endpoint не може обслужити запит через внутрішню помилку процесу | Endpoint без автентифікації тільки у внутрішньому health network/через ingress policy; локальна перевірка відповіді до 1 с. Не перезапускати через SMTP/Odoo |
> | `GET /ready` | PostgreSQL connection/query; стан потрібних міграцій; RabbitMQ connection/channel і готовність consumer topology | `200` коли БД доступна, міграції сумісні/застосовані, RabbitMQ під'єднаний. `503` якщо будь-яка критична умова не виконана. Тіло включає `status`, `checks`, `degraded` | Загальний deadline 2 с; DB query до 500 мс; RabbitMQ passive check/connection до 500 мс; міграційний стан читається з коротким deadline. Невідома відповідь — трактувати як not ready |
>
> SMTP і Odoo **не блокують readiness**. Відповідь може бути `200` із `status: "ready"`, `degraded: ["smtp_unavailable"]` або `degraded: ["odoo_pdf_unavailable"]`; сервіс приймає/зберігає події й outbox, а відправлення/отримання PDF повторюється за своїми правилами. Якщо обидва недоступні, обидва значення зазначаються у масиві. Якщо БД, міграції або RabbitMQ недоступні/не готові — `503`, навіть коли інші залежності працюють.
>
> Health payload не повинен містити DSN, hostname з секретом, токени чи SMTP credentials. Стан зовнішніх залежностей можна віддавати лише у внутрішньому readiness view, не розкриваючи деталі публічним користувачам. Оркестратор може перезапускати процес за liveness, але readiness лише вилучає контейнер із маршрутизації.
>
> ## 3. Змінні середовища і секрети
>
> У таблиці `example` — локальний placeholder, не придатний для production. У staging і production значення надходять із секретів відповідного GitHub Environment/захищеного механізму на VM; секрети не зберігаються в git, `.env.example`, Dockerfile чи image.
>
> | Змінна | Призначення | Local example | Staging / production source | Секрет? / ротація |
> |---|---|---|---|---|
> | `DATABASE_URL` | PostgreSQL DSN, окремий DB user/schema модуля | `postgresql+psycopg://notifications_svc:local-only@postgres:5432/kavohub` | Environment secret або файл із правами `0600` на VM; окремі значення для середовищ | Так, містить пароль; ротація DB user із перевіркою нового connection до відкликання старого |
> | `RABBITMQ_URL` | AMQP endpoint, vhost, credentials, TLS | `amqp://notifications_svc:local-only@rabbitmq:5672/notifications` | Secret manager/environment secret; окремі vhost і credentials | Так; створити нового користувача, перемкнути deploy, перевірити consumer, відкликати старого |
> | `OIDC_ISSUER_URL` | Очікуваний issuer Keycloak | `http://keycloak:8080/realms/kavohub` | Публічний/внутрішній issuer URL середовища | Ні; оновлювати при зміні realm/domain |
> | `OIDC_AUDIENCE` | Очікувана audience токена | `kavohub-notifications` | CI/CD config або env file | Ні; узгоджувати з client registration |
> | `OIDC_JWKS_URL` | JWKS для перевірки підпису JWT | `http://keycloak:8080/realms/kavohub/protocol/openid-connect/certs` | Config середовища; production Keycloak як окрема залежність — **припущення** | Ні; при ротації ключів підтримати overlap/cache refresh |
> | `SMTP_HOST` | SMTP host | `mailpit` | Конфіг середовища | Ні |
> | `SMTP_PORT` | SMTP port | `1025` | Конфіг; у production TLS-порт провайдера | Ні |
> | `SMTP_USERNAME` | SMTP login | `local` | Secret store/environment secret | Так; ротація в провайдера й синхронне оновлення секрету |
> | `SMTP_PASSWORD` | SMTP password/token | `local-only` | Secret store/environment secret, ніколи не записувати в логи | Так; узгоджена ротація credential провайдера |
> | `SMTP_TLS_MODE` | Режим TLS | `off` (Mailpit only) | `required` у staging/prod, якщо підтримує провайдер | Ні |
> | `SMTP_CONNECT_TIMEOUT_SECONDS` | Timeout підключення SMTP | `5` | Config | Ні; має відповідати ADR-0005 |
> | `SMTP_SEND_TIMEOUT_SECONDS` | Timeout відправлення | `30` | Config | Ні; має відповідати ADR-0005 |
> | `SMTP_MAX_ATTEMPTS` | Усі спроби доставки, разом із першою | `3` | Config | Ні |
> | `SMTP_RETRY_DELAY_SECONDS` | Базовий інтервал повтору | `300` | Config | Ні |
> | `SMTP_RETRY_JITTER_PERCENT` | Випадковий jitter навколо інтервалу | `10` | Config | Ні |
> | `ODOO_BASE_URL` | HTTPS API Odoo партнера | `https://odoo.example.invalid` | Config середовища | Ні; реальний endpoint — від партнера |
> | `ODOO_API_KEY` | Автентифікація PDF read-only API | `local-only` / mock token | Secret store; доступ лише читання; ротацію погоджувати з партнером | Так; партнер може виконувати зміну до 3 робочих днів — врахувати в плані |
> | `ODOO_CONNECT_TIMEOUT_SECONDS` | Connect timeout для PDF API | `2` | Config | Ні |
> | `ODOO_READ_TIMEOUT_SECONDS` | Read timeout для PDF API | `10` | Config | Ні |
> | `ODOO_PDF_MAX_ATTEMPTS` | Спроби отримати PDF (окремий лічильник) | `3` | Config; за DEC-010 | Ні |
> | `ODOO_PDF_RETRY_DELAY_SECONDS` | Інтервал PDF retry | `300` | Config; за DEC-010 | Ні |
> | `LOG_LEVEL` | Рівень журналювання | `INFO` | `INFO` за замовчуванням; тимчасове підвищення через керовану config зміну | Ні |
> | `PORT` | HTTP-порт | `8105` | Compose config | Ні |
> | `SHUTDOWN_TIMEOUT_SECONDS` | Верхня межа graceful shutdown | `30` | Compose config; узгодити з `stop_grace_period` | Ні |
>
> ### `.env.example`
>
> ```dotenv
> # Local placeholders only. Never put real credentials here.
> PORT=8105
> LOG_LEVEL=INFO
> DATABASE_URL=postgresql+psycopg://notifications_svc:local-only@postgres:5432/kavohub
> RABBITMQ_URL=amqp://notifications_svc:local-only@rabbitmq:5672/notifications
> OIDC_ISSUER_URL=http://keycloak:8080/realms/kavohub
> OIDC_AUDIENCE=kavohub-notifications
> OIDC_JWKS_URL=http://keycloak:8080/realms/kavohub/protocol/openid-connect/certs
> SMTP_HOST=mailpit
> SMTP_PORT=1025
> SMTP_USERNAME=local
> SMTP_PASSWORD=local-only
> SMTP_TLS_MODE=off
> SMTP_CONNECT_TIMEOUT_SECONDS=5
> SMTP_SEND_TIMEOUT_SECONDS=30
> SMTP_MAX_ATTEMPTS=3
> SMTP_RETRY_DELAY_SECONDS=300
> SMTP_RETRY_JITTER_PERCENT=10
> ODOO_BASE_URL=https://odoo.example.invalid
> ODOO_API_KEY=local-only
> ODOO_CONNECT_TIMEOUT_SECONDS=2
> ODOO_READ_TIMEOUT_SECONDS=10
> ODOO_PDF_MAX_ATTEMPTS=3
> ODOO_PDF_RETRY_DELAY_SECONDS=300
> SHUTDOWN_TIMEOUT_SECONDS=30
> ```
>
> Local `.env` формується копією прикладу й не комітиться. У production секрети бажано завантажувати як Docker secrets або з менеджера секретів; якщо Compose env file є вимушеним спрощенням, файл поза репозиторієм із доступом лише для deploy user, права `0600`, резервування й ротація документуються. Environment variables можуть бути видимі адміністратору Docker, отже це не межа захисту від root на VM.
>
> ## 4. Compose-фрагмент
>
> Це фрагмент спільного Compose; бази, брокер і Keycloak оголошуються у відповідних файлах системи. `app-net` — внутрішня мережа. Порт застосунку не публікується напряму на host у staging/production: зовнішній reverse proxy під'єднується до мережі й приймає HTTPS.
>
> ```yaml
> services:
>   notifications-migrate:
>     image: ${REGISTRY}/kavohub-notifications:${NOTIFICATIONS_TAG:-local}
>     command: ["alembic", "upgrade", "head"]
>     env_file: [.env]
>     depends_on:
>       postgres:
>         condition: service_healthy
>     restart: "no"
>     networks: [app-net]
>     profiles: [app]
>
>   notifications:
>     image: ${REGISTRY}/kavohub-notifications:${NOTIFICATIONS_TAG:-local}
>     build: ../services/notifications
>     command: ["uvicorn", "kavohub_notifications.main:app", "--host=0.0.0.0", "--port=8105", "--workers=1", "--timeout-graceful-shutdown=30"]
>     env_file: [.env]
>     environment:
>       SERVICE_NAME: notifications
>       PORT: "8105"
>     expose: ["8105"]
>     depends_on:
>       notifications-migrate:
>         condition: service_completed_successfully
>       postgres:
>         condition: service_healthy
>       rabbitmq:
>         condition: service_healthy
>     healthcheck:
>       test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8105/ready', timeout=2)"]
>       interval: 10s
>       timeout: 3s
>       retries: 3
>       start_period: 20s
>     stop_signal: SIGTERM
>     stop_grace_period: 45s
>     restart: unless-stopped
>     networks: [app-net]
>     profiles: [app]
>
>   notifications-worker:
>     image: ${REGISTRY}/kavohub-notifications:${NOTIFICATIONS_TAG:-local}
>     command: ["python", "-m", "kavohub_notifications.worker"]
>     env_file: [.env]
>     environment:
>       SERVICE_NAME: notifications-worker
>       SHUTDOWN_TIMEOUT_SECONDS: "30"
>     depends_on:
>       notifications-migrate:
>         condition: service_completed_successfully
>       postgres:
>         condition: service_healthy
>       rabbitmq:
>         condition: service_healthy
>     stop_signal: SIGTERM
>     stop_grace_period: 45s
>     restart: unless-stopped
>     networks: [app-net]
>     profiles: [app]
>
> networks:
>   app-net:
>     name: kavohub-app
>     internal: true
> ```
>
> **Примітки до Compose:** поле `build` використовується локально; staging і production мають запускати image за незмінним SHA, без build на сервері. У реальному спільному Compose `app-net` може не мати `internal: true`, якщо потрібен вихід до зовнішніх API: тоді краще сегментувати внутрішній backend і egress через контрольований proxy. В наведеному мінімальному прикладі це треба адаптувати до фактичної мережевої моделі, щоб сервіс міг звертатися до SMTP/Odoo.
>
> **Повторний запуск worker і відсутність дублів:** RabbitMQ доставляє щонайменше один раз. Worker при SIGTERM перестає брати нові повідомлення, завершені бізнес-операції commit-ить разом із `processed_events` та outbox, потім ACK-ає; незавершене повідомлення не ACK-ується й повертається брокером після закриття channel/connection. Після restart повтор перевіряється за `(source,event.id)` і не створює другий outbox-запис. Outbox має унікальний бізнес-ключ сповіщення з ЛР3 (`triggerOccurrenceId + recipientId + notificationType`), а resend веде окремий `deliveryCycle`. SMTP-відправка не може бути атомарною з БД: якщо провайдер прийняв лист, а процес упав до запису успіху, можливий фізичний дубль; це відомий ризик ADR-0005, доки провайдерська ідемпотентність не підтверджена. Після завершення worker контейнер перезапускається policy `unless-stopped`; readiness API не замінює окремий worker health/lag monitor.
>
> ## Рецензія
>
> 1. **Стек:** FastAPI/Python — тимчасове припущення, бо ADR ЛР1 не знайдено у переданих матеріалах. Перед затвердженням потрібно підставити справжній стек; команди міграції, graceful shutdown і оцінка образу залежать від нього.
> 2. **Фіксація образу:** номер patch версії є фіксованим тегом, однак для суворої повторюваності слід зафіксувати digest base image і pin/hashes усіх залежностей. Перевіряти оновлення бази планово, щоб pin не перетворився на застарілий небезпечний образ.
> 3. **Readiness:** розмежування правильне: SMTP/Odoo не зупиняють прийом подій; PostgreSQL, schema compatibility і RabbitMQ критичні. Якщо RabbitMQ короткочасно недоступний, `503` прибирає API з ingress, хоча читальні API могли б працювати; це свідомий вибір доступності, його варто зафіксувати.
> 4. **Міграції:** Compose `service_completed_successfully` задає порядок запуску, але не є блокуванням конкурентних міграцій при кількох deployment-ах. Pipeline має гарантувати один deploy за раз і використовувати DB advisory lock або аналог.
> 5. **SIGTERM:** Compose grace period довший за HTTP graceful timeout; worker повинен мати власну реалізацію drain/ack. Якщо worker і HTTP API запускаються в одному контейнері, сигнал і статус одного процесу ускладнюють керування — розділення на два сервіси тут доречне.
> 6. **Мережі:** `internal: true` забороняє звичайний egress, потрібний для зовнішнього SMTP/Odoo. Фрагмент це явно позначає; реальна схема повинна додати контрольований egress або окрему egress-мережу, не відкриваючи PostgreSQL/RabbitMQ назовні.
> 7. **Compose healthcheck:** перевірка `/ready` вимагає, щоб у фінальному образі була бібліотека для HTTP-клієнта або вбудований healthcheck command. В чернетці використовується стандартний `urllib`, тож додаткова залежність не потрібна.
> 8. **Секрети:** production env file із правами `0600` — компроміс для малого ops-процесу, не повноцінний секрет-менеджер. Docker secrets/provider secret store кращий варіант, якщо доступний у межах бюджету.
> 9. **Розмір образу:** 120–220 MB є лише оцінкою. Її треба підтвердити першим CI build, особливо якщо залежності включають важкі клієнти/криптографічні бібліотеки.
>
> **Висновок:** архітектура придатна як проєктна чернетка після підстановки фактичного стеку ЛР1 та корекції мережі для контрольованого виходу до SMTP/Odoo. Необхідно також перевірити процедуру graceful drain worker і виключити паралельні міграції під час deploy.
> '@ | Add-Content -Encoding utf8 result\yehoian-valentyn\lab-04-production-adr-deployment-yehoian.md
> Get-Item result\yehoian-valentyn\lab-04-production-adr-deployment-yehoian.md | Select-Object FullName,Length````
> - Ran `rg -n "Уточнення до ADR|Стек|Dockerfile|/health|Змінні середовища|Compose-фрагмент|Рецензія|A1|Keycloak у production" result\yehoian-valentyn\lab-04-production-adr-deployment-yehoian.md; git status --short`
>
> </details>
</details>

Додав розділи про образ і конфігурацію до [документа ЛР4](./corporate-software-systems-lessons/result/yehoian-valentyn/lab-04-production-adr-deployment-yehoian.md), включно з Dockerfile, `.dockerignore`, health/readiness, env-змінними, Compose та рецензією. Також зафіксував, що A1 охоплює staging і production, а Keycloak у production — припущення.

**Важливе припущення:** у наданих матеріалах ЛР1 не знайшов ADR зі стеком, тому для чернеток використав Python 3.12/FastAPI/Uvicorn. Перед здачею замініть його на фактичний стек із ЛР1.

Рецензентські зауваження винесені в документ: потрібна мережа з контрольованим виходом до SMTP/Odoo, блокування паралельних міграцій і перевірка graceful shutdown worker. Також оцінка розміру образу та бюджет двох VM поки що не підтверджені фактичним вимірюванням/розрахунком.

> Приймаю розділ про образ. Виправ:\
> 1\. Стек: [ВПИШІТЬ СВІЙ СТЕК З ЛР1; якщо Python/FastAPI, напиши "лишаємо"].\
> 2\. Compose: додай egress-net для notifications і worker (SMTP, Odoo), PostgreSQL і RabbitMQ лише в internal мережі.\
> 3\. Docker healthcheck через /health, а /ready для reverse proxy і smoke-перевірки.\
> 4\. Міграції: один deploy за раз плюс advisory lock.\
> \
> Далі CI/CD. Зроби GitHub Actions конвеєр для монорепозиторію:\
> \- тригери й фільтри шляхів, lint, unit/integration, contract-check за OpenAPI/AsyncAPI\
> \- збірка образу, сканування, публікація в GHCR, staging deploy, smoke\
> \- гейти, артефакти, права токена, actions закріплені за SHA, секрети, теги SHA без latest, приблизний час етапів\
> \- один образ просувається між середовищами без перезбірки\
> \- production через ручне погодження\
> \
> Дай Mermaid-схему, таблицю етапів і YAML-чернетку. Познач припущення. Перевір як рецензент.

<details><summary>2 previous messages</summary>

> Застосую правки до попередніх розділів і додам CI/CD-проєкт. Оскільки у вашому повідомленні не підставлено інший стек, трактую попередній Python/FastAPI як обраний і зафіксую «лишаємо». Для GitHub Actions перевірю актуальні SHA закріплення за першоджерелами, щоб YAML відповідав вимозі.
>
> <details><summary>Ran 6 commands, searched the web</summary>
>
> Searched the web for `site:github.com/actions/checkout releases v4 commit SHA ...`
>
> Searched the web for `actions/checkout v4.2.2 full commit SHA ...`
>
> Searched the web for `https://api.github.com/repos/actions/checkout/git/ref/tags/v4.2.2`
>
> Searched the web for `"docker/build-push-action@" "v6.18.0" SHA ...`
>
> - Ran ````$p='result\yehoian-valentyn\lab-04-production-adr-deployment-yehoian.md'
> $body=@'
>
> ## Уточнення до розділу «Образ і конфігурація» за рішеннями студента
>
> - **Стек:** Python 3.12 + FastAPI + Uvicorn — **лишаємо** як стек для цього проєктного документа.
> - **Healthcheck:** Docker Compose перевіряє лише `GET /health` (liveness). Reverse proxy використовує `GET /ready` для маршрутизації, а deploy smoke job викликає обидва endpoint-и. Так коротка залежнісна деградація не змушує Docker без потреби перезапускати живий процес.
> - **Мережі:** `app-net` має бути внутрішньою мережею для PostgreSQL і RabbitMQ та сервісів застосунку. Лише `notifications` і `notifications-worker` додатково підключаються до `egress-net` для SMTP та Odoo. PostgreSQL і RabbitMQ ніколи не приєднуються до `egress-net` і не публікують порти назовні.
> - **Міграції:** один deployment на модуль одночасно (GitHub Actions `concurrency` group без паралельних запусків); migration entrypoint додатково бере PostgreSQL advisory lock на час перевірки/застосування міграцій і звільняє його після завершення. Другий запуск чекає або завершується контрольованою помилкою/повтором, а не виконує DDL паралельно.
>
> ### Оновлений Compose-фрагмент (мережі, healthcheck, lock)
>
> ```yaml
> services:
>   notifications-migrate:
>     image: ${REGISTRY}/kavohub-notifications:${NOTIFICATIONS_TAG:-local}
>     # Wrapper бере PostgreSQL advisory lock перед alembic upgrade head.
>     command: ["python", "-m", "kavohub_notifications.migrate", "upgrade"]
>     env_file: [.env]
>     depends_on:
>       postgres:
>         condition: service_healthy
>     restart: "no"
>     networks: [app-net]
>     profiles: [app]
>
>   notifications:
>     image: ${REGISTRY}/kavohub-notifications:${NOTIFICATIONS_TAG:-local}
>     build: ../services/notifications
>     command: ["uvicorn", "kavohub_notifications.main:app", "--host=0.0.0.0", "--port=8105", "--workers=1", "--timeout-graceful-shutdown=30"]
>     env_file: [.env]
>     environment: { SERVICE_NAME: notifications, PORT: "8105" }
>     expose: ["8105"]
>     depends_on:
>       notifications-migrate: { condition: service_completed_successfully }
>       postgres: { condition: service_healthy }
>       rabbitmq: { condition: service_healthy }
>     # Liveness тільки керує перезапуском контейнера.
>     healthcheck:
>       test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8105/health', timeout=1)"]
>       interval: 10s
>       timeout: 2s
>       retries: 3
>       start_period: 15s
>     stop_signal: SIGTERM
>     stop_grace_period: 45s
>     restart: unless-stopped
>     networks: [app-net, egress-net]
>     profiles: [app]
>
>   notifications-worker:
>     image: ${REGISTRY}/kavohub-notifications:${NOTIFICATIONS_TAG:-local}
>     command: ["python", "-m", "kavohub_notifications.worker"]
>     env_file: [.env]
>     environment: { SERVICE_NAME: notifications-worker, SHUTDOWN_TIMEOUT_SECONDS: "30" }
>     depends_on:
>       notifications-migrate: { condition: service_completed_successfully }
>       postgres: { condition: service_healthy }
>       rabbitmq: { condition: service_healthy }
>     stop_signal: SIGTERM
>     stop_grace_period: 45s
>     restart: unless-stopped
>     networks: [app-net, egress-net]
>     profiles: [app]
>
>   # Core services: без egress-net і без опублікованих host-портів.
>   postgres:
>     networks: [app-net]
>     # healthcheck/volume/credentials визначаються у спільному Compose.
>   rabbitmq:
>     networks: [app-net]
>     # healthcheck/vhost/credentials визначаються у спільному Compose.
>
> networks:
>   app-net:
>     name: kavohub-app
>     internal: true
>   egress-net:
>     name: kavohub-egress
>     driver: bridge
> ```
>
> Reverse proxy має бути приєднаний до `app-net` (може мати власну ingress-публікацію TLS на host). Він пробує `GET /ready`; якщо `503`, не маршрутизує трафік до API. Smoke після deploy перевіряє `/health` і `/ready`, а також визначений безпечний API endpoint. PostgreSQL і RabbitMQ мають залишатися тільки в `app-net`; їхні host ports не експонуються.
>
> **Advisory lock — умова реалізації:** Compose сам по собі не надає DB advisory lock. Wrapper `kavohub_notifications.migrate` — проєктна назва команди, яку треба реалізувати при розробці: вона відкриває PostgreSQL session, бере сталий lock ID для Notifications, запускає Alembic, звільняє lock у `finally` і повертає ненульовий код при помилці. CI також серіалізує всі deploy-и цього модуля. Обидва рівні потрібні: concurrency захищає pipeline, DB lock — від ручного/паралельного запуску.
>
> # CI/CD для монорепозиторію
>
> ## Припущення
>
> - **A-CI-1:** workflow лежить у `.github/workflows/kavohub-notifications.yml`; корінь репозиторію містить `services/notifications`, `contracts/` і `ops/`.
> - **A-CI-2:** модуль має стабільні цілі `make -C services/notifications lint`, `test`, `integration-test`, `contract-check`, як вимагає методичка. `contract-check` перевіряє OpenAPI 3.1 та AsyncAPI 3.0, приклади й сумісність контрактів.
> - **A-CI-3:** `ops/deploy.sh` і `ops/smoke-test.sh` — проєктні скрипти на VM; вони приймають середовище й повний commit SHA. Їхні реалізаційні деталі тут не реалізуються.
> - **A-CI-4:** production GitHub Environment налаштований на ручне погодження до запуску job. На безкоштовному плані GitHub функції environment protection залежать від видимості репозиторію/поточного плану; якщо required reviewers недоступні для приватного репозиторію, окремо погодити план або реалізувати двоособовий ручний запуск за організаційною процедурою. Простий `workflow_dispatch` сам по собі є ручним запуском, але не доказом незалежного approval.
> - **A-CI-5:** staging VM і production VM мають pull-only доступ до GHCR, SSH доступ обмежений ключем і firewall allowlist. Відповідні GitHub Environment secrets налаштовані окремо.
> - Часові оцінки нижче — орієнтовні для GitHub-hosted runner і залежать від кешу/розміру dependencies.
>
> ## Mermaid-схема
>
> ```mermaid
> flowchart LR
>   pr["Pull request: зміни модуля/контрактів"] --> q["Quality gates\nlint → unit → integration → contract-check"]
>   push["Push у main після merge"] --> q
>   q -->|"PR: тільки перевірки"| done["PR status checks"]
>   q -->|"main: усі gates pass"| build["Build image один раз\ntag = commit SHA"]
>   build --> scan["Scan image\nCRITICAL/HIGH gate"]
>   scan -->|"pass"| publish["Publish у GHCR\nsha256 digest + SHA tag"]
>   publish --> stage["Deploy staging\nexact same SHA"]
>   stage --> smoke["/health + /ready + smoke"]
>   smoke -->|"pass"| ready["Image дозволений до promotion"]
>   smoke -->|"fail"| rollback["Rollback staging\nprevious SHA; pipeline fails"]
>   ready --> approval["Manual production dispatch\nEnvironment approval"]
>   approval --> prod["Deploy production\nexact same image SHA/digest"]
>   prod --> prodsmoke["Production smoke"]
>   prodsmoke -->|"fail"| prollback["Rollback production\nprevious SHA"]
> ```
>
> ## Етапи, гейти й артефакти
>
> | Етап | Тригер / робота | Гейт (умова зупинки) | Артефакт / доступ | Час |
> |---|---|---|---|---:|
> | Path filter | PR/push у `main`, якщо змінено сервіс, контракти, спільні бібліотеки, ops або workflow | Не запускається для нерелевантних шляхів; шляхові фільтри мають включати спільні залежності | Run metadata | 0–1 хв |
> | Lint | Python lint/format check | Будь-яка помилка lint/format | Логи CI; тільки `contents: read` | 1–2 хв |
> | Unit tests | Юніт-тести модуля | Ненульовий exit code або coverage gate нижче узгодженого порогу | Test report; `contents: read` | 2–4 хв |
> | Integration tests | PostgreSQL/RabbitMQ Testcontainers або CI services; тест idempotency, ACK-after-commit, outbox restart | Невдала інтеграція чи порушення дедуплікації | Test report/logs, без production secrets | 4–8 хв |
> | Contract check | OpenAPI/AsyncAPI schema validation та contract tests/mock examples | Невалідна схема, приклад або несумісна контрактна зміна без версії/погодження | Валідовані контракти й звіт | 1–3 хв |
> | Build | На push у `main` — Docker build для Notifications; тег `ghcr.io/<org>/kavohub-notifications:<full-git-sha>` | Build failure; PR не має `packages: write` і не публікує image | Image local до scan; SBOM/build metadata за можливості | 2–5 хв |
> | Scan | Сканування саме зібраного image | Блокувати на CRITICAL/HIGH (з винятком тільки з затвердженим строком/ADR); не використовувати незафіксовану scanner action | Scan report/SARIF або workflow artifact | 1–4 хв |
> | Publish | Тільки `main` після scan; push того самого локально зібраного image в GHCR | Auth/registry failure; build не повторюється | Immutable SHA tag, image digest, labels з source commit | 1–2 хв |
> | Staging deploy | Тільки після публікації; pull точного SHA, міграція, compose update | Deploy failure або `/ready` не `200` | Deployment log, deployed SHA/digest | 2–5 хв |
> | Staging smoke | `/health`, `/ready`, контрактно-безпечний smoke endpoint, базовий перегляд логів | Будь-яка невідповідність; автоматичний rollback staging на попередній SHA; job лишається failed | Smoke report; при fail rollback record | 1–3 хв |
> | Production promotion | Ручний dispatch із уже опублікованим SHA; production Environment approval перед secrets/deploy | Без approval job не отримує production secrets і не стартує; SHA має існувати в GHCR і пройти staging | Той самий GHCR digest; deployment record | Ручне рішення + 2–5 хв |
> | Production smoke | Після deploy перевірити `/health`, `/ready` та критичний безпечний сценарій | Fail → rollback previous SHA і повідомити відповідальних; несумісну міграцію не «відкочувати» автоматично | Production release/rollback log | 1–3 хв |
>
> **Сумарно:** PR checks орієнтовно 8–18 хв; main build/scan/publish/staging/smoke — ще близько 7–19 хв після quality gates; production — близько 3–8 хв плюс час на ручне погодження.
>
> ## Чернетка GitHub Actions workflow
>
> ```yaml
> name: kavohub-notifications
>
> on:
>   pull_request:
>     branches: [main]
>     paths:
>       - "services/notifications/**"
>       - "contracts/**"
>       - "shared/**"
>       - "ops/**"
>       - ".github/workflows/kavohub-notifications.yml"
>       - "Makefile"
>       - "pyproject.toml"
>       - "requirements*.lock"
>   push:
>     branches: [main]
>     paths:
>       - "services/notifications/**"
>       - "contracts/**"
>       - "shared/**"
>       - "ops/**"
>       - ".github/workflows/kavohub-notifications.yml"
>       - "Makefile"
>       - "pyproject.toml"
>       - "requirements*.lock"
>   workflow_dispatch:
>     inputs:
>       image_sha:
>         description: "Повний commit SHA вже перевіреного image з GHCR для production promotion"
>         required: true
>         type: string
>
> permissions:
>   contents: read
>
> concurrency:
>   group: notifications-deploy-${{ github.ref }}
>   cancel-in-progress: false
>
> jobs:
>   quality:
>     name: Lint, tests and contracts
>     runs-on: ubuntu-24.04
>     timeout-minutes: 25
>     steps:
>       - name: Checkout
>         uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683 # v4.2.2
>       - name: Set up Python
>         uses: actions/setup-python@a26af69be951a213d495a4c3e4e4022e16d87065 # v5.6.0
>         with:
>           python-version: "3.12.8"
>           cache: pip
>           cache-dependency-path: services/notifications/requirements*.lock
>       - name: Install locked dependencies
>         run: make -C services/notifications ci-install
>       - name: Lint
>         run: make -C services/notifications lint
>       - name: Unit tests
>         run: make -C services/notifications test
>       - name: Integration tests
>         run: make -C services/notifications integration-test
>       - name: OpenAPI and AsyncAPI contract checks
>         run: make -C services/notifications contract-check
>
>   build_scan_publish:
>     name: Build, scan and publish immutable image
>     if: github.event_name == 'push' && github.ref == 'refs/heads/main'
>     needs: [quality]
>     runs-on: ubuntu-24.04
>     timeout-minutes: 25
>     permissions:
>       contents: read
>       packages: write
>     outputs:
>       image: ${{ steps.meta.outputs.image }}
>       digest: ${{ steps.publish.outputs.digest }}
>     steps:
>       - name: Checkout
>         uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683 # v4.2.2
>       - name: Define immutable image tag
>         id: meta
>         shell: bash
>         run: |
>           echo "image=ghcr.io/${GITHUB_REPOSITORY_OWNER,,}/kavohub-notifications:${GITHUB_SHA}" >> "$GITHUB_OUTPUT"
>       - name: Build image once for scanning
>         run: docker build --pull -t "${{ steps.meta.outputs.image }}" services/notifications
>       - name: Scan image for vulnerabilities
>         uses: aquasecurity/trivy-action@57a97c7e7821a5776cebc9bb87c984fa69cba8f1 # v0.35.0
>         with:
>           scan-type: image
>           image-ref: ${{ steps.meta.outputs.image }}
>           format: table
>           exit-code: "1"
>           severity: CRITICAL,HIGH
>           ignore-unfixed: true
>       - name: Login to GHCR
>         if: success()
>         env:
>           GHCR_TOKEN: ${{ secrets.GITHUB_TOKEN }}
>         run: echo "$GHCR_TOKEN" | docker login ghcr.io -u "${GITHUB_ACTOR}" --password-stdin
>       - name: Publish the already-scanned image
>         id: publish
>         run: |
>           docker push "${{ steps.meta.outputs.image }}"
>           digest="$(docker inspect --format='{{index .RepoDigests 0}}' "${{ steps.meta.outputs.image }}" 2>/dev/null || true)"
>           echo "digest=$digest" >> "$GITHUB_OUTPUT"
>
>   deploy_staging:
>     name: Deploy exact image to staging
>     if: github.event_name == 'push' && github.ref == 'refs/heads/main'
>     needs: [build_scan_publish]
>     runs-on: ubuntu-24.04
>     timeout-minutes: 15
>     environment: staging
>     permissions:
>       contents: read
>       packages: read
>     steps:
>       - name: Checkout deployment scripts
>         uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683 # v4.2.2
>       - name: Configure SSH
>         env:
>           SSH_PRIVATE_KEY: ${{ secrets.DEPLOY_SSH_KEY }}
>           SSH_KNOWN_HOSTS: ${{ secrets.DEPLOY_KNOWN_HOSTS }}
>         run: |
>           install -m 700 -d ~/.ssh
>           printf '%s\n' "$SSH_PRIVATE_KEY" > ~/.ssh/id_ed25519
>           chmod 600 ~/.ssh/id_ed25519
>           printf '%s\n' "$SSH_KNOWN_HOSTS" > ~/.ssh/known_hosts
>           chmod 600 ~/.ssh/known_hosts
>       - name: Deploy staging image by SHA
>         env:
>           DEPLOY_HOST: ${{ secrets.DEPLOY_HOST }}
>           DEPLOY_USER: ${{ secrets.DEPLOY_USER }}
>           IMAGE_SHA: ${{ github.sha }}
>         run: ./ops/deploy.sh staging notifications "$IMAGE_SHA"
>       - name: Smoke-test staging
>         env:
>           STAGING_BASE_URL: ${{ vars.STAGING_BASE_URL }}
>         run: ./ops/smoke-test.sh notifications "$STAGING_BASE_URL"
>       - name: Roll back staging on failed deployment or smoke test
>         if: failure()
>         env:
>           DEPLOY_HOST: ${{ secrets.DEPLOY_HOST }}
>           DEPLOY_USER: ${{ secrets.DEPLOY_USER }}
>         run: ./ops/deploy.sh staging notifications --previous
>
>   deploy_production:
>     name: Manually approve and promote existing image
>     if: github.event_name == 'workflow_dispatch'
>     needs: [quality]
>     runs-on: ubuntu-24.04
>     timeout-minutes: 15
>     environment: production # configure required reviewers/protection in repository settings
>     permissions:
>       contents: read
>       packages: read
>     steps:
>       - name: Checkout source and deployment scripts
>         uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683 # v4.2.2
>         with:
>           ref: ${{ inputs.image_sha }}
>       - name: Validate requested SHA and image exists
>         env:
>           IMAGE_SHA: ${{ inputs.image_sha }}
>           GHCR_USER: ${{ github.actor }}
>           GHCR_TOKEN: ${{ secrets.GITHUB_TOKEN }}
>         run: |
>           [[ "$IMAGE_SHA" =~ ^[0-9a-f]{40}$ ]]
>           echo "$GHCR_TOKEN" | docker login ghcr.io -u "$GHCR_USER" --password-stdin
>           docker pull "ghcr.io/${GITHUB_REPOSITORY_OWNER,,}/kavohub-notifications:${IMAGE_SHA}"
>           docker image inspect "ghcr.io/${GITHUB_REPOSITORY_OWNER,,}/kavohub-notifications:${IMAGE_SHA}" >/dev/null
>       - name: Configure production SSH
>         env:
>           SSH_PRIVATE_KEY: ${{ secrets.DEPLOY_SSH_KEY }}
>           SSH_KNOWN_HOSTS: ${{ secrets.DEPLOY_KNOWN_HOSTS }}
>         run: |
>           install -m 700 -d ~/.ssh
>           printf '%s\n' "$SSH_PRIVATE_KEY" > ~/.ssh/id_ed25519
>           chmod 600 ~/.ssh/id_ed25519
>           printf '%s\n' "$SSH_KNOWN_HOSTS" > ~/.ssh/known_hosts
>           chmod 600 ~/.ssh/known_hosts
>       - name: Promote exact already-built image SHA
>         env:
>           DEPLOY_HOST: ${{ secrets.DEPLOY_HOST }}
>           DEPLOY_USER: ${{ secrets.DEPLOY_USER }}
>           IMAGE_SHA: ${{ inputs.image_sha }}
>         run: ./ops/deploy.sh production notifications "$IMAGE_SHA"
>       - name: Smoke-test production
>         env:
>           PRODUCTION_BASE_URL: ${{ vars.PRODUCTION_BASE_URL }}
>         run: ./ops/smoke-test.sh notifications "$PRODUCTION_BASE_URL"
>       - name: Roll back production on failed deployment or smoke test
>         if: failure()
>         env:
>           DEPLOY_HOST: ${{ secrets.DEPLOY_HOST }}
>           DEPLOY_USER: ${{ secrets.DEPLOY_USER }}
>         run: ./ops/deploy.sh production notifications --previous
> ```
>
> ### Секрети, права й promotion
>
> | Середовище | Secrets/variables | Коли доступні | Ротація/обмеження |
> |---|---|---|---|
> | PR quality | Немає production/staging secrets | Відсутні, зокрема для fork PR | Тести користуються ephemeral Testcontainers/моками |
> | Publish GHCR | `GITHUB_TOKEN` із job permission `packages: write` | Тільки після quality на push у `main` | Короткоживучий workflow token; не видавати `write` всьому workflow |
> | Staging deploy | `DEPLOY_SSH_KEY`, `DEPLOY_KNOWN_HOSTS`, `DEPLOY_HOST`, `DEPLOY_USER`; staging URL як variable; pull-only GHCR credential збережений на VM | Лише staging environment job | SSH key ротується окремо; known_hosts перевірений, host key не збирається через `ssh-keyscan` під час deploy |
> | Production deploy | Окремі `DEPLOY_SSH_KEY`, `DEPLOY_KNOWN_HOSTS`, `DEPLOY_HOST`, `DEPLOY_USER`; production URL variable; pull-only GHCR credential на VM | Тільки після ручного environment approval | Ніколи не повторно використовувати staging key; secrets не друкувати в лог |
>
> PR та staging pipeline можуть будувати/перевіряти артефакти, але не мають production credentials. Promotion передає лише image SHA: staging і production роблять pull одного GHCR immutable tag/digest, без rebuild. `latest` не створюється і не використовується. GitHub token має мінімальні permissions per job. Сторонні actions закріплені на full 40-character SHA; оновлення SHA виконувати контрольованим PR після перевірки upstream release.
>
> ## Рецензія CI/CD
>
> - **Тригери охоплюють монорепозиторій:** модуль, контракти, shared libs, ops і сам workflow. Перевірити, чи всі реальні спільні каталоги додані до `paths`; пропущений шлях призведе до неповного CI.
> - **Правильна межа довіри:** pull request не має секретів або `packages: write`; публікація доступна тільки після merge у `main` і успішних gates.
> - **Один образ:** чернетка збирає image один раз у publish job, сканує та пушить той самий локальний image; staging отримує `github.sha`, production приймає SHA як input і виконує pull того самого тегу. На практиці треба зафіксувати й передавати registry digest як сильнішу ідентичність, бо registry tag технічно можна перезаписати; GHCR policy/permissions мають забороняти mutable overwrite або deployment має приймати digest.
> - **Гейт сканування:** поріг CRITICAL/HIGH може зупинити реліз через false positive/відсутність fix. Винятки — лише документовані, з власником і строком завершення.
> - **Ручний production approval:** назва environment недостатня — required reviewers мають бути налаштовані в GitHub Settings. Для приватного репозиторію на безкоштовній організації ця можливість може бути недоступною; це треба перевірити до запуску. У такому разі `workflow_dispatch` без додаткової процедури забезпечує ручне натискання, але не незалежний двоособовий контроль.
> - **Rollback:** `if: failure()` у job спрацює для збоїв попередніх кроків за умови, що job має доступ до SSH secrets; rollback сам може впасти, тому потрібен окремий alert/log. DB rollback не виконується автоматично — міграції мають лишатися backward-compatible.
> - **Ротація GitHub Actions:** SHA pin робить посилання незмінним, але не автоматично безпечним назавжди. Потрібен плановий перегляд upstream і оновлення pin через PR. Для Trivy використано перевірений safe release v0.35.0 після інциденту з попередніми тегами; оновлювати pin лише після перевірки офіційного upstream.
> - **Приблизні часи** є бюджетом планування, не SLA; перший запуск може бути довшим через кеші та завантаження dependencies.
>
> **Висновок рецензента:** логіка PR → quality → build/scan/publish → staging/smoke → manual production promotion відповідає вимогам. Перед фактичним використанням виправити deployment scripts/SSH invocation відповідно до обраного способу передачі host/user, налаштувати GHCR permissions і перевірити доступність required reviewers. Digest слід зберігати в deployment record і в ідеалі розгортати за digest.
> '@
> Add-Content -Path $p -Value $body -Encoding utf8
> Get-Item $p | Select-Object FullName,Length````
>
> - Ran `Get-Content result\yehoian-valentyn\lab-04-production-adr-deployment-yehoian.md | Select-Object -Skip 430 -First 160`
>
> Searched the web for `"actions/setup-python@a26af69be951a213d495a4c3e4e4022e16d87065" ...`
>
> Searched the web for `site:docs.github.com deployments environments required reviewers GitHub Free private repositories ...`
>
> - Ran ``$p='result\yehoian-valentyn\lab-04-production-adr-deployment-yehoian.md'
> $s=Get-Content -Raw $p
> $s=$s.Replace('      - name: Checkout`r`n        uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683 # v4.2.2`r`n      - name: Set up Python', '      - name: Checkout`r`n        uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683 # v4.2.2`r`n        with:`r`n          ref: ${{ github.event_name == ''workflow_dispatch'' && inputs.image_sha || github.sha }}`r`n      - name: Set up Python')
> $s=$s.Replace('          docker push "${{ steps.meta.outputs.image }}"`r`n          digest="$(docker inspect --format=''{index .RepoDigests 0}'' "${{ steps.meta.outputs.image }}" 2>/dev/null || true)"`r`n          echo "digest=$digest" >> "$GITHUB_OUTPUT"', '          docker push "${{ steps.meta.outputs.image }}" 2>&1 | tee push.log`r`n          digest="$(awk ''/digest:/ {print $3}'' push.log | tail -n 1)"`r`n          test -n "$digest"`r`n          echo "digest=$digest" >> "$GITHUB_OUTPUT"`r`n          echo "Published ${{ steps.meta.outputs.image }} with digest $digest" >> "$GITHUB_STEP_SUMMARY"')
> $s=$s.Replace('A-CI-4:** production GitHub Environment налаштований на ручне погодження до запуску job. На безкоштовному плані GitHub функції environment protection залежать від видимості репозиторію/поточного плану; якщо required reviewers недоступні для приватного репозиторію, окремо погодити план або реалізувати двоособовий ручний запуск за організаційною процедурою. Простий `workflow_dispatch` сам по собі є ручним запуском, але не доказом незалежного approval.', 'A-CI-4:** єдиний зазначений факт — організація GitHub на безкоштовному плані; приватність репозиторію невідома. У YAML production deployment запускається вручну через `workflow_dispatch` і використовує `production` Environment. Для приватного репозиторію GitHub Free не надає environment secrets/protection rules; у такому разі потрібен Team/Pro план або інший погоджений механізм approval/secrets. Для public repository required reviewers доступні. Отже, обов’язково перевірити visibility і можливості плану до використання production job; manual dispatch без environment approval — лише ручне натискання, не незалежний approval.')
> $s=$s.Replace('Manual production dispatch\nEnvironment approval', 'Manual dispatch\nEnvironment approval if supported')
> $s=$s.Replace('не доказом незалежного approval.', 'не доказом незалежного approval.')
> Set-Content -Path $p -Value $s -Encoding utf8
> rg -n "A-CI-4|Checkout|image_sha|docker push|digest=|Python/FastAPI|лишаємо" $p``
>
> - Ran ``@'
> from pathlib import Path
> import re
> p=Path(r'result/yehoian-valentyn/lab-04-production-adr-deployment-yehoian.md')
> s=p.read_text(encoding='utf-8-sig')
> s=s.replace('''      - name: Checkout
>         uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683 # v4.2.2
>       - name: Set up Python''','''      - name: Checkout
>         uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683 # v4.2.2
>         with:
>           ref: ${{ github.event_name == 'workflow_dispatch' && inputs.image_sha || github.sha }}
>       - name: Set up Python''')
> s=s.replace('''          docker push "${{ steps.meta.outputs.image }}"
>           digest="$(docker inspect --format='{{index .RepoDigests 0}}' "${{ steps.meta.outputs.image }}" 2>/dev/null || true)"
>           echo "digest=$digest" >> "$GITHUB_OUTPUT"''','''          docker push "${{ steps.meta.outputs.image }}" 2>&1 | tee push.log
>           digest="$(awk '/digest:/ {print $3}' push.log | tail -n 1)"
>           test -n "$digest"
>           echo "digest=$digest" >> "$GITHUB_OUTPUT"
>           echo "Published ${{ steps.meta.outputs.image }} with digest $digest" >> "$GITHUB_STEP_SUMMARY"''')
> s=re.sub(r'- \*\*A-CI-4:\*\*.*?(?=\n- \*\*A-CI-5:)', '- **A-CI-4:** єдиний зазначений факт — організація GitHub на безкоштовному плані; приватність репозиторію невідома. У YAML production deployment запускається вручну через `workflow_dispatch` і використовує `production` Environment. Для приватного репозиторію GitHub Free не надає environment secrets/protection rules; у такому разі потрібен Team/Pro план або інший погоджений механізм approval/secrets. Для public repository required reviewers доступні. Отже, до запуску production job треба перевірити visibility і можливості плану; manual dispatch без environment approval — лише ручний запуск, не незалежне погодження.', s, count=1, flags=re.S)
> s=s.replace('Manual production dispatch\\nEnvironment approval', 'Manual dispatch\\nEnvironment approval if supported')
> p.write_text(s,encoding='utf-8')
> '@ | python -
> rg -n "A-CI-4|ref: \$\{\{|docker push|digest=|Environment approval if" result\yehoian-valentyn\lab-04-production-adr-deployment-yehoian.md``
>
> - Ran `rg -n "uses:|build_scan_publish:|deploy_production:|ref: \$\{\{|### Оновлений Compose|Python 3.12|A-CI-4|Примітки до Compose" result\yehoian-valentyn\lab-04-production-adr-deployment-yehoian.md`
>
> - Ran ``@'
> from pathlib import Path
> p=Path(r'result/yehoian-valentyn/lab-04-production-adr-deployment-yehoian.md')
> s=p.read_text(encoding='utf-8-sig')
> s=s.replace('''**Примітки до Compose:** поле `build` використовується локально; staging і production мають запускати image за незмінним SHA, без build на сервері. У реальному спільному Compose `app-net` може не мати `internal: true`, якщо потрібен вихід до зовнішніх API: тоді краще сегментувати внутрішній backend і egress через контрольований proxy. В наведеному мінімальному прикладі це треба адаптувати до фактичної мережевої моделі, щоб сервіс міг звертатися до SMTP/Odoo.''','''**Примітки до Compose:** цей фрагмент оновлює попередню чернетку: `app-net` лишається `internal: true`, а зовнішній вихід є лише через `egress-net`, до якої приєднано Notifications і worker. PostgreSQL і RabbitMQ підключені тільки до `app-net`. `build` використовується локально; staging і production мають запускати той самий image за SHA/digest без build на сервері.''')
> p.write_text(s,encoding='utf-8')
> '@ | python -
> rg -n "Примітки до Compose|### Чернетка GitHub Actions|production GitHub Free|uses:" result\yehoian-valentyn\lab-04-production-adr-deployment-yehoian.md``
>
> </details>
</details>

Оновив документ ЛР4: стек Python/FastAPI позначено як **«лишаємо»**; додано `egress-net` лише для Notifications і worker; healthcheck використовує `/health`, а reverse proxy і smoke-перевірки — `/ready`. Міграції серіалізуються через CI concurrency та PostgreSQL advisory lock.

Також додав Mermaid-схему CI/CD, таблицю етапів і гейтів, YAML-чернетку, секрети, права токена, теги SHA та promotion того самого образу зі staging у production. Action-посилання закріплені за повними SHA; Trivy pin відповідає релізу v0.35.0 ([upstream release](https://github.com/aquasecurity/trivy-action/releases/tag/v0.35.0)).

Рецензентське обмеження: на GitHub Free required reviewers та environment secrets у приватних репозиторіях недоступні. Тож якщо репозиторій приватний, потрібен інший план або механізм погодження й секретів; сам `workflow_dispatch` — лише ручний запуск. [Документація GitHub про environments](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments) пояснює ці обмеження.

[Відкрити оновлений документ ЛР4](./corporate-software-systems-lessons/result/yehoian-valentyn/lab-04-production-adr-deployment-yehoian.md)

> ```less
> Приймаю CI/CD. Виправ:
> 1. Production promotion перевіряє, що SHA пройшов staging deploy і smoke (запис у deployment log або статус комміту).
> 2. ops/deploy.sh зберігає previous.sha на VM перед кожним deploy; --previous бере його.
> 3. Деплой за digest (image@sha256), digest записується в deployment record.
> 4. Відкрите питання: чи репозиторій приватний і який план GitHub, вплив на reviewers і secrets.
> ```

<details><summary>2 previous messages</summary>

> Внесу promotion-проверку через commit status `staging/deploy-smoke`: staging запише success/failure і digest, а production вимагатиме найновіший успішний статус цього SHA та розгортатиме digest із нього. На VM `previous.sha` зберігатиме digest попереднього образу; окремий deployment record міститиме commit SHA, digest, середовище й час.
>
> <details><summary>Ran 5 commands</summary>
>
> - Ran ``@'
> from pathlib import Path
> import re
> p=Path(r'result/yehoian-valentyn/lab-04-production-adr-deployment-yehoian.md')
> s=p.read_text(encoding='utf-8-sig')
> # Strengthen assumptions and deployment script contract.
> s=s.replace('''- **A-CI-3:** `ops/deploy.sh` і `ops/smoke-test.sh` — проєктні скрипти на VM; вони приймають середовище й повний commit SHA. Їхні реалізаційні деталі тут не реалізуються.''','''- **A-CI-3:** `ops/deploy.sh` і `ops/smoke-test.sh` — проєктні скрипти на VM. Deploy приймає середовище, модуль, commit SHA й повний image reference за digest (`ghcr.io/...@sha256:...`); параметр `--previous` відновлює digest із `/opt/kavohub/notifications/previous.sha`. Smoke script перевіряє `/health` і `/ready`.''')
> s=s.replace('''| Staging deploy | Тільки після публікації; pull точного SHA, міграція, compose update | Deploy failure або `/ready` не `200` | Deployment log, deployed SHA/digest | 2–5 хв |''','''| Staging deploy | Тільки після публікації; deploy точного image digest, міграція під advisory lock, Compose update | Deploy failure або `/ready` не `200` | VM deployment record: commit SHA, digest, середовище, час, результат | 2–5 хв |''')
> s=s.replace('''| Production promotion | Ручний dispatch із уже опублікованим SHA; production Environment approval перед secrets/deploy | Без approval job не отримує production secrets і не стартує; SHA має існувати в GHCR і пройти staging | Той самий GHCR digest; deployment record | Ручне рішення + 2–5 хв |''','''| Production promotion | Ручний dispatch із commit SHA; перевірка найновішого `staging/deploy-smoke` commit status та digest, потім production Environment approval | Status для саме цього SHA має бути success від staging deploy+smoke; digest має пройти форматну перевірку й бути доступним у GHCR; без approval job не стартує | Той самий image digest; deployment record на VM | Ручне рішення + 2–5 хв |''')
> s=s.replace('''- **Один образ:** чернетка збирає image один раз у publish job, сканує та пушить той самий локальний image; staging отримує `github.sha`, production приймає SHA як input і виконує pull того самого тегу. На практиці треба зафіксувати й передавати registry digest як сильнішу ідентичність, бо registry tag технічно можна перезаписати; GHCR policy/permissions мають забороняти mutable overwrite або deployment має приймати digest.''','''- **Один образ:** image збирається один раз і сканується до publish. Після staging smoke workflow ставить commit status з повним digest у description; production знаходить найновіший успішний статус цього SHA, витягає digest і деплоїть `image@sha256:...`. Теги SHA лишаються зручним індексом, але не є ідентичністю artifact для deploy.''')
> s=s.replace('''- **Rollback:** `if: failure()` у job спрацює для збоїв попередніх кроків за умови, що job має доступ до SSH secrets; rollback сам може впасти, тому потрібен окремий alert/log. DB rollback не виконується автоматично — міграції мають лишатися backward-compatible.''','''- **Rollback:** `if: failure()` у job виконує `ops/deploy.sh <env> notifications --previous`; скрипт бере попередній digest із `previous.sha`. Rollback сам може впасти, тому потрібен окремий alert/log. DB rollback не виконується автоматично — міграції мають лишатися backward-compatible.''')
> s=s.replace('''deployments до staging і production роблять pull одного GHCR immutable tag/digest, без rebuild.''','''deployments до staging і production роблять pull одного GHCR digest, без rebuild.''')
> # Replace deploy commands and make staging smoke/status steps identifiable.
> s=s.replace('''      - name: Deploy staging image by SHA
>         env:
>           DEPLOY_HOST: ${{ secrets.DEPLOY_HOST }}
>           DEPLOY_USER: ${{ secrets.DEPLOY_USER }}
>           IMAGE_SHA: ${{ github.sha }}
>         run: ./ops/deploy.sh staging notifications "$IMAGE_SHA"
>       - name: Smoke-test staging
>         env:
>           STAGING_BASE_URL: ${{ vars.STAGING_BASE_URL }}
>         run: ./ops/smoke-test.sh notifications "$STAGING_BASE_URL"''','''      - name: Deploy staging image by digest
>         id: deploy
>         env:
>           DEPLOY_HOST: ${{ secrets.DEPLOY_HOST }}
>           DEPLOY_USER: ${{ secrets.DEPLOY_USER }}
>           IMAGE_SHA: ${{ github.sha }}
>           IMAGE_DIGEST: ${{ needs.build_scan_publish.outputs.digest }}
>         run: ./ops/deploy.sh staging notifications "$IMAGE_SHA" "ghcr.io/${GITHUB_REPOSITORY_OWNER,,}/kavohub-notifications@$IMAGE_DIGEST"
>       - name: Smoke-test staging
>         id: smoke
>         env:
>           STAGING_BASE_URL: ${{ vars.STAGING_BASE_URL }}
>         run: ./ops/smoke-test.sh notifications "$STAGING_BASE_URL"''')
> s=s.replace('''        run: ./ops/deploy.sh staging notifications --previous
>
>   deploy_production:''','''        run: ./ops/deploy.sh staging notifications --previous
>       - name: Record staging deploy and smoke status for promotion gate
>         if: always()
>         env:
>           GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
>           IMAGE_DIGEST: ${{ needs.build_scan_publish.outputs.digest }}
>         run: |
>           if [[ "${{ steps.deploy.outcome }}" == "success" && "${{ steps.smoke.outcome }}" == "success" ]]; then
>             state=success
>             description="staging-passed digest ${IMAGE_DIGEST}"
>           else
>             state=failure
>             description="staging-failed digest ${IMAGE_DIGEST}"
>           fi
>           payload="$(jq -n --arg state "$state" --arg description "$description" --arg url "$GITHUB_SERVER_URL/$GITHUB_REPOSITORY/actions/runs/$GITHUB_RUN_ID" '{state:$state, context:"kavohub/staging-deploy-smoke", description:$description, target_url:$url}')"
>           curl --fail-with-body --silent --show-error \\
>             -H "Authorization: Bearer $GH_TOKEN" \\
>             -H "Accept: application/vnd.github+json" \\
>             -H "X-GitHub-Api-Version: 2022-11-28" \\
>             -H "Content-Type: application/json" \\
>             -X POST "$GITHUB_API_URL/repos/$GITHUB_REPOSITORY/statuses/$GITHUB_SHA" \\
>             -d "$payload"
>
>   deploy_production:''')
> s=s.replace('''      packages: read
>     steps:
>       - name: Checkout source and deployment scripts
>         uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683 # v4.2.2
>         with:
>           ref: ${{ inputs.image_sha }}
>       - name: Validate requested SHA and image exists
>         env:
>           IMAGE_SHA: ${{ inputs.image_sha }}
>           GHCR_USER: ${{ github.actor }}
>           GHCR_TOKEN: ${{ secrets.GITHUB_TOKEN }}
>         run: |
>           [[ "$IMAGE_SHA" =~ ^[0-9a-f]{40}$ ]]
>           echo "$GHCR_TOKEN" | docker login ghcr.io -u "$GHCR_USER" --password-stdin
>           docker pull "ghcr.io/${GITHUB_REPOSITORY_OWNER,,}/kavohub-notifications:${IMAGE_SHA}"
>           docker image inspect "ghcr.io/${GITHUB_REPOSITORY_OWNER,,}/kavohub-notifications:${IMAGE_SHA}" >/dev/null''','''      packages: read
>       statuses: read
>     steps:
>       - name: Verify staging success and recover exact image digest
>         id: verify
>         env:
>           IMAGE_SHA: ${{ inputs.image_sha }}
>           GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
>           GHCR_USER: ${{ github.actor }}
>           GHCR_TOKEN: ${{ secrets.GITHUB_TOKEN }}
>         run: |
>           [[ "$IMAGE_SHA" =~ ^[0-9a-f]{40}$ ]]
>           status="$(gh api "repos/$GITHUB_REPOSITORY/commits/$IMAGE_SHA/statuses?per_page=100" \\
>             --jq '[.[] | select(.context == "kavohub/staging-deploy-smoke")][0] | [.state, .description] | @tsv')"
>           state="${status%%$'\\t'*}"
>           description="${status#*$'\\t'}"
>           [[ "$state" == "success" ]]
>           [[ "$description" =~ ^staging-passed\\ digest\\ (sha256:[0-9a-f]{64})$ ]]
>           image_digest="${BASH_REMATCH[1]}"
>           image="ghcr.io/${GITHUB_REPOSITORY_OWNER,,}/kavohub-notifications@$image_digest"
>           echo "$GHCR_TOKEN" | docker login ghcr.io -u "$GHCR_USER" --password-stdin
>           docker pull "$image"
>           echo "image_ref=$image" >> "$GITHUB_OUTPUT"
>           echo "Verified staging status and digest: $image" >> "$GITHUB_STEP_SUMMARY"
>       - name: Checkout deployment scripts
>         uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683 # v4.2.2
>         with:
>           ref: ${{ inputs.image_sha }}''')
> s=s.replace('''        run: ./ops/deploy.sh production notifications "$IMAGE_SHA"''','''        run: ./ops/deploy.sh production notifications "$IMAGE_SHA" "${{ steps.verify.outputs.image_ref }}"''')
> s=s.replace('''        run: ./ops/deploy.sh production notifications --previous''','''        run: ./ops/deploy.sh production notifications --previous''')
> # Expand artifact and open-question statements.
> s += '''
>
> ## Зміни до deploy script і deployment record
>
> **Контракт `ops/deploy.sh`:** `ops/deploy.sh <environment> notifications <commit-sha> <image@sha256:digest>` або `ops/deploy.sh <environment> notifications --previous`. Перед кожним новим deploy скрипт читає поточний `current.digest`, копіює його в `/opt/kavohub/notifications/previous.sha`, а тоді виконує pull і запуск заданого image reference саме за digest. Після успішного rollout оновлює `current.digest` та `current.sha`. При `--previous` скрипт читає digest із `previous.sha`, не перезаписує ним previous до успішного rollback і розгортає саме `image@sha256:...`. Файл пишеться атомарно (тимчасовий файл + rename), права доступу обмежені deploy user.
>
> Кожна спроба deploy додає запис у `/var/log/kavohub/deployments.jsonl` або еквівалентний журнал: `environment`, `module`, `commitSha`, `imageDigest`, `startedAt`, `finishedAt`, `result`, `actor`, `previousDigest`, `rollback`. У journal фіксуються і невдалі спроби. Секрети, env values і токени в record не потрапляють. Staging commit status `kavohub/staging-deploy-smoke` зберігає результат smoke та digest для promotion gate; production додатково записує свій результат у VM journal.
>
> ## Відкрите питання GitHub
>
> | ID | Питання | Наслідок | Статус |
> |---|---|---|---|
> | Q-CI-01 | Репозиторій приватний чи публічний і який саме GitHub plan має організація? | На GitHub Free manual required reviewers і environment secrets для приватного репозиторію недоступні; необхідно обрати public repo, підвищити план або погодити альтернативний механізм із відповідним контролем доступу. YAML позначає `production` environment, але фактичний approval/secrets gate залежить від цього рішення. | відкрите |
> '''
> p.write_text(s,encoding='utf-8')
> '@ | python -
> rg -n "staging-deploy-smoke|previous.sha|image@sha256|deploy.sh staging|deploy.sh production|Q-CI-01|statuses: read|statuses: write" result\yehoian-valentyn\lab-04-production-adr-deployment-yehoian.md``
> - Ran `Get-Content result\yehoian-valentyn\lab-04-production-adr-deployment-yehoian.md | Select-Object -Skip 670 -First 130`
> - Ran ````@'
> from pathlib import Path
> p=Path(r'result/yehoian-valentyn/lab-04-production-adr-deployment-yehoian.md')
> s=p.read_text(encoding='utf-8-sig')
> s=s.replace('''    permissions:
>       contents: read
>       packages: read
>     steps:
>       - name: Checkout deployment scripts''','''    permissions:
>       contents: read
>       packages: read
>       statuses: write
>     steps:
>       - name: Checkout deployment scripts''',1)
> s=s.replace('''  ready --> approval["Manual dispatch\\nEnvironment approval if supported"]
>   approval --> prod["Deploy production\\nexact same image SHA/digest"]''','''  ready --> verify["Verify commit status\\nand recover exact digest"]
>   verify --> approval["Manual dispatch\\nEnvironment approval if supported"]
>   approval --> prod["Deploy production\\nexact same image digest"]''')
> start=s.index('  deploy_production:\n', s.index('## Чернетка GitHub Actions workflow'))
> end=s.index('\n```', start)
> new='''  verify_production_candidate:
>     name: Verify staging deployment status and digest
>     if: github.event_name == 'workflow_dispatch'
>     needs: [quality]
>     runs-on: ubuntu-24.04
>     timeout-minutes: 5
>     permissions:
>       contents: read
>       packages: read
>       statuses: read
>     outputs:
>       image_ref: ${{ steps.verify.outputs.image_ref }}
>     steps:
>       - name: Verify latest staging success and recover exact image digest
>         id: verify
>         env:
>           IMAGE_SHA: ${{ inputs.image_sha }}
>           GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
>           GHCR_USER: ${{ github.actor }}
>           GHCR_TOKEN: ${{ secrets.GITHUB_TOKEN }}
>         run: |
>           [[ "$IMAGE_SHA" =~ ^[0-9a-f]{40}$ ]]
>           status="$(gh api "repos/$GITHUB_REPOSITORY/commits/$IMAGE_SHA/statuses?per_page=100" \\
>             --jq '[.[] | select(.context == "kavohub/staging-deploy-smoke")][0] | [.state, .description] | @tsv')"
>           state="${status%%$'\\t'*}"
>           description="${status#*$'\\t'}"
>           [[ "$state" == "success" ]]
>           [[ "$description" =~ ^staging-passed\\ digest\\ (sha256:[0-9a-f]{64})$ ]]
>           image_digest="${BASH_REMATCH[1]}"
>           image="ghcr.io/${GITHUB_REPOSITORY_OWNER,,}/kavohub-notifications@$image_digest"
>           echo "$GHCR_TOKEN" | docker login ghcr.io -u "$GHCR_USER" --password-stdin
>           docker pull "$image"
>           echo "image_ref=$image" >> "$GITHUB_OUTPUT"
>           echo "Verified staging status and digest: $image" >> "$GITHUB_STEP_SUMMARY"
>
>   deploy_production:
>     name: Manually approve and promote staged image
>     if: github.event_name == 'workflow_dispatch'
>     needs: [quality, verify_production_candidate]
>     runs-on: ubuntu-24.04
>     timeout-minutes: 15
>     environment: production # approval/protection rules are configured in repository settings
>     permissions:
>       contents: read
>       packages: read
>     steps:
>       - name: Checkout deployment scripts
>         uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683 # v4.2.2
>         with:
>           ref: ${{ inputs.image_sha }}
>       - name: Configure production SSH
>         env:
>           SSH_PRIVATE_KEY: ${{ secrets.DEPLOY_SSH_KEY }}
>           SSH_KNOWN_HOSTS: ${{ secrets.DEPLOY_KNOWN_HOSTS }}
>         run: |
>           install -m 700 -d ~/.ssh
>           printf '%s\\n' "$SSH_PRIVATE_KEY" > ~/.ssh/id_ed25519
>           chmod 600 ~/.ssh/id_ed25519
>           printf '%s\\n' "$SSH_KNOWN_HOSTS" > ~/.ssh/known_hosts
>           chmod 600 ~/.ssh/known_hosts
>       - name: Promote exact staged image digest
>         env:
>           DEPLOY_HOST: ${{ secrets.DEPLOY_HOST }}
>           DEPLOY_USER: ${{ secrets.DEPLOY_USER }}
>           IMAGE_SHA: ${{ inputs.image_sha }}
>           IMAGE_REF: ${{ needs.verify_production_candidate.outputs.image_ref }}
>         run: ./ops/deploy.sh production notifications "$IMAGE_SHA" "$IMAGE_REF"
>       - name: Smoke-test production
>         env:
>           PRODUCTION_BASE_URL: ${{ vars.PRODUCTION_BASE_URL }}
>         run: ./ops/smoke-test.sh notifications "$PRODUCTION_BASE_URL"
>       - name: Roll back production on failed deployment or smoke test
>         if: failure()
>         env:
>           DEPLOY_HOST: ${{ secrets.DEPLOY_HOST }}
>           DEPLOY_USER: ${{ secrets.DEPLOY_USER }}
>         run: ./ops/deploy.sh production notifications --previous
> '''
> s=s[:start]+new+s[end:]
> p.write_text(s,encoding='utf-8')
> '@ | python -
> rg -n "statuses: write|verify_production_candidate|deploy_production:|Environment approval|Promotion|previous.sha|image_ref" result\yehoian-valentyn\lab-04-production-adr-deployment-yehoian.md````
> - Ran `Get-Content result\yehoian-valentyn\lab-04-production-adr-deployment-yehoian.md | Select-Object -Skip 656 -First 175; Get-Content result\yehoian-valentyn\lab-04-production-adr-deployment-yehoian.md | Select-Object -Skip 816 -First 42`
> - Ran ``@'
> from pathlib import Path
> p=Path(r'result/yehoian-valentyn/lab-04-production-adr-deployment-yehoian.md')
> s=p.read_text(encoding='utf-8-sig')
> s=s.replace('''PR та staging pipeline можуть будувати/перевіряти артефакти, але не мають production credentials. Promotion передає лише image SHA: staging і production роблять pull одного GHCR immutable tag/digest, без rebuild. `latest` не створюється і не використовується.''','''PR pipeline не має deployment secrets або `packages: write`. Staging job публікує commit status із повним digest лише після успішних deploy і smoke. Promotion подає commit SHA, перевіряє цей статус, отримує digest і deploy-ить один і той самий GHCR image reference за digest; rebuild немає. `latest` не створюється і не використовується.''')
> s=s.replace('''**Висновок рецензента:** логіка PR → quality → build/scan/publish → staging/smoke → manual production promotion відповідає вимогам. Перед фактичним використанням виправити deployment scripts/SSH invocation відповідно до обраного способу передачі host/user, налаштувати GHCR permissions і перевірити доступність required reviewers. Digest слід зберігати в deployment record і в ідеалі розгортати за digest.''','''**Висновок рецензента:** логіка PR → quality → build/scan/publish → staging deploy/smoke/status → pre-approval verification → manual production approval → deploy за digest відповідає вимогам. `ops/deploy.sh` має атомарно зберігати попередній digest у `previous.sha`, вести deployment record і реалізовувати `--previous`. Перед фактичним використанням потрібно налаштувати GHCR permissions, підтвердити доступність environment approval/secrets для обраної видимості та плану GitHub і реалізувати скрипти з визначеним контрактом.''')
> p.write_text(s,encoding='utf-8')
> '@ | python -
> rg -n "Promotion подає|Висновок рецензента|Staging commit status|previous.sha" result\yehoian-valentyn\lab-04-production-adr-deployment-yehoian.md``
>
> </details>
</details>

Оновив CI/CD у [документі ЛР4](./corporate-software-systems-lessons/result/yehoian-valentyn/lab-04-production-adr-deployment-yehoian.md):

- Після успішних staging deploy і smoke workflow записує для commit SHA статус `kavohub/staging-deploy-smoke` із digest образу. Окремий job перевіряє статус і наявність digest **до** production approval.
- Production розгортає саме `image@sha256:...`; digest входить у deployment record.
- Перед новим deploy скрипт зберігає поточний digest у `previous.sha`. `--previous` відновлює образ за цим digest.
- Відкрите питання про приватність репозиторію та план GitHub оформлене в документі. Воно впливає на доступність environment secrets і required reviewers; GitHub Free не підтримує їх для приватних репозиторіїв. [Документація GitHub](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments).

> &#x20;Виправ: статус комміту беремо найновіший за created_at; перейменуй previous.sha на previous.digest.\
> \
> 1\. Спосіб production-релізу Notifications / Reporting: recreate чи rolling (одна VM, один consumer), критерії успіху й невдачі, автоматичний і ручний відкат.\
> 2\. Вплив заміни на RabbitMQ consumer (unacked), outbox, SMTP-спроби, таймери очікування shipment (24 год).\
> 3\. Письмове навчання з відкату: нова версія має дефект (/ready постійно 503). Хронологія від merge до виявлення й повернення попереднього образу, рішення щодо БД (міграція вже виконана, сумісність expand/contract) і черг.\
> \
> Познач припущення. Перевір як рецензент.

<details><summary>2 previous messages</summary>

> Виправлю CI promotion gate на явне сортування статусів за `created_at` і перейменую файл відкату на `previous.digest`. Далі додам стратегію релізу для однієї VM/одного consumer-а та хронологію дефектного релізу з правилами для міграції, черги, outbox, SMTP і 24-годинних таймерів.
>
> <details><summary>Ran a command</summary>
>
> - Ran ``@'
> from pathlib import Path
> p=Path(r'result/yehoian-valentyn/lab-04-production-adr-deployment-yehoian.md')
> s=p.read_text(encoding='utf-8-sig')
> s=s.replace('previous.sha','previous.digest')
> s=s.replace("--jq '[.[] | select(.context == \"kavohub/staging-deploy-smoke\")][0] | [.state, .description] | @tsv'", "--jq '[.[] | select(.context == \"kavohub/staging-deploy-smoke\")] | sort_by(.created_at) | reverse | .[0] | [.state, .description] | @tsv'")
> s += '''
>
> # Стратегія релізу та відкату Notifications / Reporting
>
> ## Рішення: recreate із контрольованим drain
>
> Для production обирається **recreate**: на одній VM працює один API-контейнер і один consumer/outbox-worker. Новий контейнер запускається після зупинки старого. Rolling deployment на цій VM не дає реального HA: дві версії не мають окремих вузлів, а короткочасний паралельний запуск двох consumer-ів підвищує ризик конкурентної доставки, дублювання роботи й ускладнює міграцію. Blue-green також потребував би додаткових ресурсів і маршрутизації, що не відповідають мінімальній конфігурації.
>
> Наслідок recreate — короткий період недоступності API й пауза consumer-а. Це прийнятий ризик для простішої експлуатації; тривалість перевіряється на staging і заноситься до deployment record. Перед зупинкою процеси отримують SIGTERM і завершують drain у межах grace period. API-контейнер перестає приймати новий трафік після `/ready` 503, потім завершує активні HTTP-запити. Worker припиняє новий `basic.consume`, завершує активну обробку, фіксує транзакцію та ACK-ає лише після commit. Якщо до завершення grace period він не встигає, повідомлення лишається unacked і повертається RabbitMQ після закриття channel/connection.
>
> ## Критерії успіху та невдачі
>
> | Перевірка | Успіх | Невдача / дія |
> |---|---|---|
> | Міграції | Wrapper отримав advisory lock; expand-міграція завершилася; схема сумісна з попереднім і новим кодом | Lock не отримано в межах timeout, міграція повернула помилку або виявлено несумісну зміну — deploy зупинити до заміни контейнерів |
> | Запуск контейнерів | API і worker запущені з очікуваним digest; процеси не перезапускаються циклічно | Контейнер не стартує, exit code ненульовий чи повторні рестарти — автоматичний rollback на previous digest |
> | Liveness | `/health` повертає 200 у межах 1 с на трьох послідовних перевірках | Не відповідає — deployment невдалий; повернути попередній digest |
> | Readiness | `/ready` повертає 200 протягом 60 с після запуску; БД, схема й RabbitMQ готові | `/ready` лишається 503 після 60 с або є критичний DB/RabbitMQ check failure — автоматичний rollback |
> | Degraded dependencies | SMTP/Odoo можуть бути в `degraded`, не блокуючи `/ready`; їхній статус і backlog перевірені | Не вважається причиною автоматичного rollback, якщо core ready працює; перевищення погоджених backlog/застарілості PDF створює окремий alert |
> | Smoke | `/health`, `/ready` і мінімальний безпечний API smoke успішні; немає помилок міграції чи критичних stack traces | Будь-яка обов'язкова smoke-перевірка падає — автоматичний rollback, job лишається failed |
> | Consumer/outbox | Consumer під'єднався, черга споживається; outbox worker бере записи без дублювання; lag не зростає понад погоджений поріг | Немає consumer, зростає backlog або порушено idempotency — зупинити promotion і відкотити; за потреби старий digest запускати вручну |
>
> Автоматичний rollback дозволений, якщо схема ще сумісна зі старою версією (expand/contract) і попередній image digest існує. Він повертає код/контейнери, але **не виконує down migration**. Після невдалого auto rollback або пошкодження даних — зупинити подальші deploy-и, зберегти журнали, викликати відповідального адміністратора й виконати ручний runbook. Ручний rollback: зафіксувати причину та SHA/digest, виконати `ops/deploy.sh production notifications --previous`, повторити health/readiness/smoke, перевірити consumer/outbox і записати результат у deployment journal. Якщо `previous.digest` відсутній або не проходить перевірку, не підбирати `latest`: оператор задає зафіксований раніше image reference за digest.
>
> ## Вплив заміни на повідомлення й фонова робота
>
> | Об'єкт | Поведінка під час recreate |
> |---|---|
> | RabbitMQ delivery, ще не отримана consumer-ом | Лишається в черзі; новий worker отримує її після підключення. Повідомлення не втрачається через саму заміну контейнера. |
> | Delivery уже отримана, але DB-транзакція не commit-нута | Worker закриває channel без ACK; RabbitMQ перевидає delivery. `processed_events` з унікальним `(source,event.id)` не дозволяє вдруге застосувати доменну зміну або створити повторний outbox-запис. |
> | Commit виконаний, ACK ще не підтверджений | Redelivery обробляється як дубль за `processed_events`, після чого ACK; бізнес-ефект повторно не застосовується. |
> | Outbox | Outbox зберігається в PostgreSQL і не зникає при заміні контейнера. Незавершені записи з простроченою worker lease повертаються в обробку за lease timeout. Унікальний trigger key і notification key з ЛР3 запобігають створенню другого логічного повідомлення. |
> | SMTP-спроба | Worker зупиняється контрольовано. Якщо SMTP-виклик не почався — attempt count не змінюється. Якщо результат невідомий через обрив після прийняття листа провайдером, запис лишається невизначеним/`retry_wait` за політикою ADR-0005; фізичний дубль лишається можливим без провайдерської idempotency. Retry schedule, `deliveryCycle` і attempt count зберігаються в БД, а не в пам'яті контейнера. |
> | PDF-запит до Odoo | Поточний виклик може завершитися timeout-ом; окремий PDF retry counter і час наступної спроби зберігаються в БД. Odoo не блокує `/ready`; відсутність PDF лишається degraded станом. |
> | Таймер shipment до рахунка (24 год) | Deadline зберігається як durable `dueAt` (від `event.time`), а не як in-memory timer. Після restart новий worker відновлює незавершені очікування; не починає 24 години заново. Якщо shipment надійшов до дедлайну — застосовує зв'язаний рахунок; після дедлайну стан переходить у `suppressed` згідно з ЛР3. |
> | Таймер підтвердження резерву (15 хв у ЛР3) | Аналогічно зберігається durable deadline/version. Restart не має створити другий timeout alert; дедуплікація за `orderId + version`. |
>
> ## «Навчання з відкату»: `/ready` постійно повертає 503
>
> **Сценарій:** після merge у `main` нова версія має помилку конфігурації readiness і повертає 503, хоча API process відповідає на `/health`. Для тренування приймається, що наступні значення часу — цільова оцінка, а не виміряний SLA.
>
> | Час від merge | Подія та дія | БД і черги |
> |---:|---|---|
> | 00:00 | PR уже пройшов lint, unit, integration, OpenAPI/AsyncAPI contract-check; merge у `main` запускає pipeline | Немає production змін |
> | 00:00–00:12 | Quality gates повторюються на merge commit; один Docker image збирається, сканується й публікується з commit SHA; pipeline записує digest | Немає production змін |
> | 00:12–00:17 | Автоматичний deploy точного digest у staging; expand-міграція застосовується під advisory lock | Додаються лише backward-compatible таблиця/колонки; старий і новий код сумісні |
> | 00:17–00:18 | Staging smoke бачить `/ready`=503 на кожній спробі до 60 с. Job позначається failed, staging повертає попередній digest; commit status отримує `failure`, тож production gate відхилить цей SHA | Якщо міграція вже виконалася, її не видаляють; черга й outbox не втрачаються |
> | 00:18–00:20 | Адміністратор аналізує логи; після виправлення створюється новий commit/PR і pipeline починається знову. Production не отримав зламаний SHA | Зміни БД залишаються в сумісному expanded стані; виправлена версія продовжує працювати з ним |
> | Після staging pass | Після виправленої версії staging deploy і smoke ставлять status `success` із digest. У production dispatch вводять її commit SHA; pre-approval job сортує statuses за `created_at`, перевіряє найновіший статус і витягує digest; reviewer погоджує реліз | Проводиться сумісна expand-міграція тільки якщо її ще немає; advisory lock виключає одночасний DDL |
> | 00:20–00:23 | Production recreate: reverse proxy прибирає API з маршрутизації; API drain-иться; worker зупиняється; `previous.digest` зберігає діючий digest; новий digest стартує | In-flight unacked delivery повертаються у RabbitMQ; commit-нуті події захищені `processed_events`; outbox і retry schedule лишаються у PostgreSQL; shipment deadline 24 год не перезапускається |
> | 00:23–00:24 | `/health`=200, `/ready`=200, smoke успішний; трафік повертається, worker споживає чергу; deployment record зберігає commit SHA та digest | Worker продовжує pending outbox/retries без створення повторних логічних повідомлень |
>
> **Автоматичний відкат у production, якщо дефект проявився саме там:** після застосованої additive expand-міграції `/ready` не стає 200 протягом 60 с або smoke падає; workflow виконує `--previous`, запускаючи старий digest, і перевіряє його `/health`, `/ready`, smoke. Схема залишається expanded, бо сумісна зі старим кодом. RabbitMQ unacked повертаються до черги; outbox/таймери збережені у БД. Якщо rollback health/readiness теж невдалий, ingress лишається закритим, pipeline сигналізує про ручне втручання; дані не «відкочуються» автоматично.
>
> ### Рішення щодо міграції під час відкату
>
> - Автоматично відкотити лише application image; не запускати Alembic downgrade для production.
> - Expand-етап (додати nullable колонку/нову таблицю `notification_template`, backfill з версіями) має бути сумісний зі старим кодом. Старі worker-и і нові worker-и на етапі rollout мають читати дані у сумісному форматі.
> - Contract-етап (видалення старих шаблонів/колонок) — окремий майбутній реліз після спостереження, що попередній код більше не потрібен і rollback window завершився.
> - Якщо фактична міграція виявилася несумісною, auto rollback application не вважається безпечним: зупинити deploy, лишити систему в контрольованому стані й застосувати окремий відновлювальний план.
>
> ## Рецензія: реліз і rollback
>
> - Recreate — простий і узгоджений із одним VM/одним consumer; треба виміряти в staging реальне вікно недоступності й погодити його з бізнесом.
> - Durable state для 24-годинного очікування shipment та retry/outbox — обов'язковий: in-memory timer загубився б при recreate.
> - ACK після commit та `processed_events` забезпечують безпечну redelivery для незавершеної обробки. Вони не дають exactly-once для SMTP; можливий дублікат, якщо провайдер прийняв лист до збою, тому ризик ADR-0005 лишається.
> - Відкат застосунку після expand безпечний лише якщо старий код сумісний зі схемою й уже опублікованими payloads; contract не можна об'єднувати з тим самим релізом.
> - Навчальний сценарій захищений від випадкового production rollout: failure статус staging не проходить promotion gate. Production rollback за digest і з deployment record відтворюваний.
> - **Припущення:** 60-секундне readiness-вікно, повтори smoke, timeout worker lease та пороги lag потребують конкретних значень у runbook; поточні часові оцінки є проєктними.
>
> **Висновок рецензента:** стратегія послідовна для однієї VM, якщо shutdown/drain реалізовано, durable timers і outbox існують у PostgreSQL, а migration plan гарантує сумісність. Варто окремо погодити допустиме production вікно недоступності й протестувати restore/rollback процедуру в staging.
> '''
> p.write_text(s,encoding='utf-8')
> '@ | python -
> rg -n "sort_by\(.created_at\)|previous.sha|previous.digest|Стратегія релізу|Навчання з відкату|Рецензія: реліз" result\yehoian-valentyn\lab-04-production-adr-deployment-yehoian.md``
>
> </details>
</details>

Виправив у [документі ЛР4](./corporate-software-systems-lessons/result/yehoian-valentyn/lab-04-production-adr-deployment-yehoian.md):

- Promotion сортує статуси за `created_at` і перевіряє найновіший статус staging deploy/smoke для SHA.
- `previous.sha` перейменовано на `previous.digest`; `--previous` розгортає збережений digest.
- Додав вибір **recreate** для однієї VM та одного consumer-а, критерії успіху/невдачі й автоматичний та ручний відкат.
- Описав долю unacked повідомлень, outbox, SMTP-спроб і збережених 24-годинних таймерів shipment.
- Додав хронологію дефектного `/ready`: staging виявляє збій, відкочується на попередній образ, а promotion цього SHA блокується. Сумісну expand-міграцію після відкату лишаємо; автоматичний DB downgrade не виконуємо.

Рецензентська примітка: за справним gate цей дефект не потрапить у production. Окремо описав дії, якщо readiness-помилка все ж проявиться після production deploy.

> Виправ:\
> 1\. Навчання з відкату розділи на два сценарії: A (staging ловить /ready=503, як зараз) і B (дефект проходить staging, production smoke падає, автоматичний --previous). Для B дай повну хронологію від merge до повернення образу з часом, станом БД (expand-міграція лишається), RabbitMQ, outbox і таймерів.\
> 2\. Звір таймер резерву: у ЛР3 це 15 хв чи 24 год? Виправ у таблиці.

<details><summary>2 previous messages</summary>

> Звірю тривалість таймера резерву безпосередньо з ЛР3 та базовими умовами, потім розділю навчання на два сценарії. Для B окремо зафіксую production smoke failure і покроковий автоматичний rollback зі станом БД та асинхронних процесів.
>
> <details><summary>Ran 8 commands</summary>
>
> - Ran `rg -n "15 хв|24 год|reservation.*timeout|очікування резерву|резерву до|таймер резерву|shipment.*24" README.md lab-03.md result\yehoian-valentyn\lab-03-notifications-reporting-yehoian.md result\yehoian-valentyn\lab3.md`
> - Ran `Get-Content result\yehoian-valentyn\lab-04-production-adr-deployment-yehoian.md | Select-Object -Skip 878 -First 45`
> - Ran ``@'
> from pathlib import Path
> import re
> p=Path(r'result/yehoian-valentyn/lab-04-production-adr-deployment-yehoian.md')
> s=p.read_text(encoding='utf-8-sig')
> s=s.replace('''| Таймер shipment до рахунка (24 год) | Deadline зберігається як durable `dueAt` (від `event.time`), а не як in-memory timer. Після restart новий worker відновлює незавершені очікування; не починає 24 години заново. Якщо shipment надійшов до дедлайну — застосовує зв'язаний рахунок; після дедлайну стан переходить у `suppressed` згідно з ЛР3. |
> | Таймер підтвердження резерву (15 хв у ЛР3) | Аналогічно зберігається durable deadline/version. Restart не має створити другий timeout alert; дедуплікація за `orderId + version`. |''','''| Очікування `inventory.stock.reserved` для підтвердження замовлення (15 хв) | ЛР3 фіксує deadline від `event.time` у `orders.order.confirmed`. Зберігається як durable deadline/version, не in-memory timer. `reservation_failed` скасовує таймер; після 15 хв без резерву клієнтського підтвердження немає, внутрішній IT alert дедуплікується за `orderId + version`. Restart не продовжує таймер і не створює другий alert. |
> | Очікування shipment перед листом із рахунком (24 год) | Це інший таймер: deadline для `billing.invoice.issued`, яка надійшла раніше за `inventory.shipment.dispatched`. `dueAt` зберігається довговічно; після shipment лист/PDF flow продовжується, після 24 год без shipment — `suppressed`. |''')
> start=s.index('## «Навчання з відкату»: `/ready` постійно повертає 503`')
> end=s.index('### Рішення щодо міграції під час відкату', start)
> new='''## «Навчання з відкату»: два сценарії `/ready`=503
>
> Час у таблицях — оцінка для паперового прогону, не виміряний SLA. В обох сценаріях запускаються CI quality gates, один image збирається/сканується/публікується один раз, а deploy використовує digest.
>
> ### Сценарій A — staging ловить дефект
>
> Нова версія постійно повертає `/ready` 503. Staging smoke не проходить, автоматичний rollback повертає staging на попередній digest, commit status стає `failure`, production promotion цього SHA заблокований.
>
> | Час від merge | Подія та дія | БД, RabbitMQ, outbox і таймери |
> |---:|---|---|
> | 00:00 | Merge у `main`; початок lint, unit/integration і OpenAPI/AsyncAPI contract-check | Production не змінюється |
> | 00:00–00:10 | Quality gates pass; build одного image за commit SHA, scan pass, publish у GHCR; записано digest | Немає deploy |
> | 00:10–00:15 | Staging `ops/deploy.sh` зберігає поточний digest у `previous.digest`; expand migration бере advisory lock і завершується; запускається новий image | Додаткова сумісна таблиця/колонки лишаються; schema сумісна з попереднім образом |
> | 00:15–00:16 | `/health`=200, але `/ready`=503 до кінця 60-секундного smoke window; pipeline вважає staging deployment невдалим | Reverse proxy не додає API до upstream; worker не вважається готовим і не починає нову роботу |
> | 00:16–00:18 | Автоматичний `ops/deploy.sh staging notifications --previous`; старий digest запускається, health/ready/smoke старої версії проходять | У разі зупинки worker unacked повідомлення повертаються в RabbitMQ; committed події dedupe-яться; outbox лишається у PostgreSQL. Жодна міграція не відкочується |
> | 00:18 | Pipeline фіксує staging status `failure` для SHA з digest; promotion gate відхиляє його | 15-хвилинний резервний deadline і 24-годинний shipment deadline не скидаються; невиконані durable timers лишаються в БД |
>
> ### Сценарій B — дефект проходить staging, production smoke падає
>
> Це окремий failover drill. **Припущення для несуперечності:** дефект readiness залежить від production-only конфігурації/залежності або smoke у staging не відтворив його; staging успішно поставив status `success` для цього SHA. У production після recreate `/ready` постійно дає 503, а `/health` лишається 200. Production smoke зупиняє відкриття трафіку й запускає автоматичний `--previous`.
>
> | Час від merge | Подія та дія | Стан БД | RabbitMQ / outbox / таймери |
> |---:|---|---|---|
> | 00:00 | Merge в `main`, запускаються CI gates | Production без змін | Немає production обробки під новим image |
> | 00:00–00:10 | Lint, unit/integration, contract-check проходять; будується один image | Немає змін | Немає змін |
> | 00:10–00:12 | Image scan проходить, image публікується в GHCR; зберігається commit SHA і digest | Немає змін | Немає змін |
> | 00:12–00:17 | Staging deploy за digest, expand migration під advisory lock, `/health` і `/ready` та smoke проходять; створюється status `success` з digest | Expand schema застосована й backward-compatible | Staging worker відновлюється; staging status дозволяє розглядати SHA для promotion |
> | 00:17–00:20 | Production candidate job сортує commit statuses за `created_at`, бере найновіший staging status, перевіряє success і digest; людина погоджує production Environment job | Production ще не змінена | Черги та timers працюють на старій версії |
> | 00:20–00:22 | Deploy записує поточний digest у `previous.digest`, бере advisory lock і застосовує ту саму expand migration (або підтверджує, що вона вже застосована); recreate зупиняє API/worker та запускає новий image за digest | Expand schema успішна, старий код досі сумісний. `previous.digest` містить digest попередньої версії | API drain-иться; worker припиняє отримувати нові delivery. Завершені транзакції commit+ACK; in-flight, не ACK-нуті delivery повертаються у RabbitMQ. Outbox і retry schedule залишаються в БД |
> | 00:22–00:23 | `/health`=200; `/ready`=503 на повторних перевірках; reverse proxy не маршрутизує трафік; smoke завершується fail | Expand migration лишається; **ніякого down migration** | Черга накопичує нові повідомлення. Pending outbox зберігається. SMTP-поточна спроба: якщо не почалась — лічильник незмінний; якщо результат невідомий — retry за збереженим станом і можливий фізичний дубль згідно з ADR-0005 |
> | 00:23–00:25 | Failure handler виконує `ops/deploy.sh production notifications --previous`; скрипт читає digest із `previous.digest`, запускає старий image за тим самим digest, не перезаписуючи rollback target до успішного відновлення | Expanded схема лишається, бо additive зміна сумісна зі старим образом. DDL не відкочується; contract cleanup відкладений | Старий worker під'єднується; RabbitMQ перевидає unacked delivery; `processed_events` і notification business key усувають повторний логічний ефект; outbox worker відновлює due записи за lease timeout |
> | 00:25–00:27 | Перевірки старої версії: `/health`=200, `/ready`=200, smoke pass; reverse proxy повертає API у upstream. Deployment record фіксує невдалий новий digest і успішний rollback digest | `current.digest` повертається до попереднього; `previous.digest` зберігає інформацію про попередній реліз для аудиту/операторського розбору | Worker продовжує чергу та outbox без втрати committed стану |
> | 00:27–00:30 | Pipeline лишається failed, статус production релізу — rollback; команда відкриває дефект і готує виправлений commit, повторне promotion не виконується автоматично | Expanded схема очікує наступний сумісний реліз; contract migration окремо | 15-хвилинне очікування резерву лишається від початкового `event.time`; 24-годинне очікування shipment до рахунку лишається від свого `event.time`. Жоден таймер не починається заново після restart |
>
> **Рішення щодо черг у сценарії B:** коротка пауза consumer-а допустима; повідомлення не ACK-аються до commit. Після reconnect RabbitMQ повертає unacked delivery. Outbox не очищається при deployment/rollback і повторно планує прострочені lease-записи. Для SMTP немає exactly-once гарантії: якщо провайдер прийняв лист, а worker не записав результат до зупинки, фізичний дубль лишається можливим; logical uniqueness key обмежує створення другого notification record. Retry attempt count/next-attempt і `deliveryCycle` зберігаються у БД.
>
> '''
> s=s[:start]+new+s[end:]
> s=s.replace('''- **Припущення:** 60-секундне readiness-вікно, повтори smoke, timeout worker lease та пороги lag потребують конкретних значень у runbook; поточні часові оцінки є проєктними.''','''- **Припущення:** 60-секундне readiness-вікно, повтори smoke, timeout worker lease та пороги lag потребують конкретних значень у runbook; поточні часові оцінки є проєктними. У сценарії B є окреме припущення, чому production-only дефект пройшов staging.''')
> s=s.replace('''| Таймер підтвердження резерву (15 хв у ЛР3)''','''| Очікування резерву (15 хв від `orders.order.confirmed.event.time`, ЛР3 DEC-013)''')
> p.write_text(s,encoding='utf-8')
> '@ | python -
> rg -n "Сценарій A|Сценарій B|Таймер резерву|Очікування резерву|24-годинне очікування shipment|previous.sha|previous.digest" result\yehoian-valentyn\lab-04-production-adr-deployment-yehoian.md``
> - Ran `rg -n "Навчання з відкату|Рішення щодо міграції|Таймер підтвердження" result\yehoian-valentyn\lab-04-production-adr-deployment-yehoian.md`
> - Ran ``@'
> from pathlib import Path
> import re
> p=Path(r'result/yehoian-valentyn/lab-04-production-adr-deployment-yehoian.md')
> s=p.read_text(encoding='utf-8-sig')
> s=s.replace('''| Таймер shipment до рахунка (24 год) | Deadline зберігається як durable `dueAt` (від `event.time`), а не як in-memory timer. Після restart новий worker відновлює незавершені очікування; не починає 24 години заново. Якщо shipment надійшов до дедлайну — застосовує зв'язаний рахунок; після дедлайну стан переходить у `suppressed` згідно з ЛР3. |
> | Таймер підтвердження резерву (15 хв у ЛР3) | Аналогічно зберігається durable deadline/version. Restart не має створити другий timeout alert; дедуплікація за `orderId + version`. |''','''| Очікування `inventory.stock.reserved` для підтвердження замовлення (15 хв) | ЛР3 фіксує deadline від `event.time` у `orders.order.confirmed`. Зберігається як durable deadline/version, не in-memory timer. `reservation_failed` скасовує таймер; після 15 хв без резерву клієнтського підтвердження немає, внутрішній IT alert дедуплікується за `orderId + version`. Restart не продовжує таймер і не створює другий alert. |
> | Очікування shipment перед листом із рахунком (24 год) | Це інший таймер: deadline для `billing.invoice.issued`, яка надійшла раніше за `inventory.shipment.dispatched`. `dueAt` зберігається довговічно; після shipment лист/PDF flow продовжується, після 24 год без shipment — `suppressed`. |''')
> start=s.index('## «Навчання з відкату»')
> end=s.index('### Рішення щодо міграції під час відкату', start)
> new='''## «Навчання з відкату»: два сценарії `/ready`=503
>
> Час у таблицях — оцінка для паперового прогону, не виміряний SLA. В обох сценаріях запускаються CI quality gates, один image збирається/сканується/публікується один раз, а deploy використовує digest.
>
> ### Сценарій A — staging ловить дефект
>
> Нова версія постійно повертає `/ready` 503. Staging smoke не проходить, автоматичний rollback повертає staging на попередній digest, commit status стає `failure`, production promotion цього SHA блокується.
>
> | Час від merge | Подія та дія | БД, RabbitMQ, outbox і таймери |
> |---:|---|---|
> | 00:00 | Merge у `main`; початок lint, unit/integration і OpenAPI/AsyncAPI contract-check | Production не змінюється |
> | 00:00–00:10 | Quality gates pass; build одного image за commit SHA, scan pass, publish у GHCR; записано digest | Немає deploy |
> | 00:10–00:15 | Staging `ops/deploy.sh` зберігає поточний digest у `previous.digest`; expand migration бере advisory lock і завершується; запускається новий image | Додаткова сумісна таблиця/колонки лишаються; schema сумісна з попереднім образом |
> | 00:15–00:16 | `/health`=200, але `/ready`=503 до кінця 60-секундного smoke window; pipeline вважає staging deployment невдалим | Reverse proxy не додає API до upstream; worker не вважається готовим і не починає нову роботу |
> | 00:16–00:18 | Автоматичний `ops/deploy.sh staging notifications --previous`; старий digest запускається, health/ready/smoke старої версії проходять | При зупинці worker unacked повідомлення повертаються в RabbitMQ; committed події dedupe-яться; outbox лишається у PostgreSQL. Жодна міграція не відкочується |
> | 00:18 | Pipeline фіксує staging status `failure` для SHA з digest; promotion gate відхиляє його | 15-хвилинний резервний deadline і 24-годинний shipment deadline не скидаються; невиконані durable timers лишаються в БД |
>
> ### Сценарій B — дефект проходить staging, production smoke падає
>
> Це окремий failover drill. **Припущення для несуперечності:** дефект readiness залежить від production-only конфігурації/залежності або smoke у staging не відтворив його; staging успішно поставив status `success` для цього SHA. У production після recreate `/ready` постійно дає 503, а `/health` лишається 200. Production smoke зупиняє відкриття трафіку й запускає автоматичний `--previous`.
>
> | Час від merge | Подія та дія | Стан БД | RabbitMQ / outbox / таймери |
> |---:|---|---|---|
> | 00:00 | Merge в `main`, запускаються CI gates | Production без змін | Немає production обробки під новим image |
> | 00:00–00:10 | Lint, unit/integration, contract-check проходять; будується один image | Немає змін | Немає змін |
> | 00:10–00:12 | Image scan проходить, image публікується в GHCR; зберігається commit SHA і digest | Немає змін | Немає змін |
> | 00:12–00:17 | Staging deploy за digest, expand migration під advisory lock, `/health`, `/ready` та smoke проходять; створюється status `success` із digest | Expand schema застосована й backward-compatible | Staging worker відновлюється; staging status дозволяє розглядати SHA для promotion |
> | 00:17–00:20 | Production candidate job сортує commit statuses за `created_at`, бере найновіший staging status, перевіряє success і digest; людина погоджує production Environment job | Production ще не змінена | Черги та timers працюють на старій версії |
> | 00:20–00:22 | Deploy записує поточний digest у `previous.digest`, бере advisory lock і застосовує ту саму expand migration (або підтверджує, що вона вже застосована); recreate зупиняє API/worker та запускає новий image за digest | Expand schema успішна, старий код досі сумісний. `previous.digest` містить digest попередньої версії | API drain-иться; worker припиняє отримувати нові delivery. Завершені транзакції commit+ACK; in-flight, не ACK-нуті delivery повертаються у RabbitMQ. Outbox і retry schedule лишаються в БД |
> | 00:22–00:23 | `/health`=200; `/ready`=503 на повторних перевірках; reverse proxy не маршрутизує трафік; smoke завершується fail | Expand migration лишається; **ніякого down migration** | Черга накопичує нові повідомлення. Outbox зберігається. SMTP-поточна спроба: якщо не почалась — лічильник незмінний; якщо результат невідомий — retry за збереженим станом і можливий фізичний дубль за ADR-0005 |
> | 00:23–00:25 | Failure handler виконує `ops/deploy.sh production notifications --previous`; скрипт читає digest із `previous.digest`, запускає старий image за тим самим digest, не перезаписуючи rollback target до успішного відновлення | Expanded schema лишається, бо additive зміна сумісна зі старим образом. DDL не відкочується; contract cleanup відкладається | Старий worker під'єднується; RabbitMQ перевидає unacked delivery; `processed_events` і notification key запобігають повторному логічному ефекту; outbox worker відновлює due записи за lease timeout |
> | 00:25–00:27 | Перевірки старої версії: `/health`=200, `/ready`=200, smoke pass; reverse proxy повертає API у upstream. Deployment record фіксує невдалий digest і успішний rollback digest | `current.digest` повертається до попереднього; `previous.digest` лишається для аудиту | Worker продовжує чергу та outbox без втрати committed стану |
> | 00:27–00:30 | Pipeline лишається failed, статус production релізу — rollback; команда відкриває дефект і готує виправлений commit; повторне promotion не виконується автоматично | Expanded схема очікує наступний сумісний реліз; contract migration — окремий | 15-хвилинне очікування резерву лишається від початкового `event.time`; 24-годинне очікування shipment до рахунку лишається від свого `event.time`. Жоден таймер не починається заново після restart |
>
> **Рішення щодо черг у сценарії B:** коротка пауза consumer-а допустима; повідомлення не ACK-аються до commit. Після reconnect RabbitMQ повертає unacked delivery. Outbox не очищається при deployment/rollback і повторно планує прострочені lease-записи. Для SMTP немає exactly-once гарантії: якщо провайдер прийняв лист, а worker не записав результат до зупинки, фізичний дубль лишається можливим; logical uniqueness key обмежує створення другого notification record. Retry attempt count/next-attempt і `deliveryCycle` зберігаються у БД.
>
> '''
> s=s[:start]+new+s[end:]
> s=s.replace('''- **Припущення:** 60-секундне readiness-вікно, повтори smoke, timeout worker lease та пороги lag потребують конкретних значень у runbook; поточні часові оцінки є проєктними.''','''- **Припущення:** 60-секундне readiness-вікно, повтори smoke, timeout worker lease та пороги lag потребують конкретних значень у runbook; поточні часові оцінки є проєктними. У сценарії B є окреме припущення, чому production-only дефект пройшов staging.''')
> p.write_text(s,encoding='utf-8')
> '@ | python -
> rg -n "Сценарій A|Сценарій B|Очікування `inventory.stock.reserved`|24-годинний shipment deadline|Таймер підтвердження резерву" result\yehoian-valentyn\lab-04-production-adr-deployment-yehoian.md``
> - Ran ``Get-Content result\yehoian-valentyn\lab-04-production-adr-deployment-yehoian.md | Select-Object -Skip 878 -First 15; rg -n "Таймер підтвердження|Очікування `inventory.stock|shipment перед листом" result\yehoian-valentyn\lab-04-production-adr-deployment-yehoian.md``
> - Ran `rg -n "sort_by\(.created_at\)|previous.sha|previous.digest|Сценарій B|Rішення щодо міграції|## Рецензія: реліз" result\yehoian-valentyn\lab-04-production-adr-deployment-yehoian.md; Get-Content result\yehoian-valentyn\lab-04-production-adr-deployment-yehoian.md | Select-Object -Skip 900 -First 28`
> - Ran `@'
> from pathlib import Path
> p=Path(r'result/yehoian-valentyn/lab-04-production-adr-deployment-yehoian.md')
> s=p.read_text(encoding='utf-8-sig')
> s=s.replace('''- Навчальний сценарій захищений від випадкового production rollout: failure статус staging не проходить promotion gate. Production rollback за digest і з deployment record відтворюваний.''','''- У сценарії A staging failure status блокує production promotion; у сценарії B staging status success дозволяє promotion, але production smoke виявляє конфігураційний дефект і запускає rollback за digest. Припущення про production-only/incompletely tested defect позначене явно.''')
> p.write_text(s,encoding='utf-8')
> '@ | python -
> rg -n "Навчальний сценарій|Сценарії A|staging failure status|15 хвилин очікування резерву|24-годинне очікування" result\yehoian-valentyn\lab-04-production-adr-deployment-yehoian.md`
>
> </details>
</details>

Оновив [документ ЛР4](./corporate-software-systems-lessons/result/yehoian-valentyn/lab-04-production-adr-deployment-yehoian.md):

- Навчання з відкату тепер має сценарій A для збою, знайденого на staging, і сценарій B для збою, що пройшов staging та спричинив production rollback через `--previous`. У B наведена хронологія до відновлення попереднього образу, включно зі станом expand-міграції, RabbitMQ, outbox і таймерів.
- Звірив ЛР3: резерв очікується **15 хвилин від `orders.order.confirmed.event.time`**; shipment перед листом із рахунком очікується окремо до **24 годин**. У таблиці це розділено й уточнено.

> Далі expand/contract міграція notification_template з версіями. Таблиця кроків: версія коду, DDL/перенесення даних, читання/запис, поведінка повідомлень у черзі, можливість відкату, умова переходу до contract. Врахуй: старі повідомлення можуть доставлятись після розгортання нової версії, шаблон має бути відтворюваним для повторної спроби листа.\
> \
> Потім runbook для staging і production (передумови, кроки, перевірки, smoke-запити, критерії відкату, повернення попереднього тегу, журналювання релізу).\
> \
> Познач припущення. Перевір як рецензент.

<details><summary>2 previous messages</summary>

> Додам план міграції, що зберігає версію шаблону й сформований вміст листа для повторів, навіть якщо старі події ще лежать у RabbitMQ. Потім оформлю runbook для обох середовищ із перевірками до/після deploy та відкатом за збереженим digest.
>
> <details><summary>Ran 5 commands</summary>
>
> - Ran ````@'
>
> # Expand/contract: `notification_template` із незмінними версіями
>
> ## Модель даних і правила відтворення
>
> `notification_template` зберігає окремий запис для кожної версії шаблону: `(template_key, version)` — унікальний ключ; поля: `locale`, `subject`, `body`, `format`, `checksum`, `created_at`, `status`. Опубліковану версію заборонено редагувати: будь-яка зміна створює нову версію. Окрема таблиця `notification_template_release` визначає версію за `template_key` і `effective_from` (UTC), а попередню версію лишає доступною.
>
> При першій транзакційній обробці події сервіс вибирає template version за `event.time` і release mapping, генерує лист, зберігає `template_key`, `template_version`, `template_checksum` та snapshot сформованих `recipient`, `subject`, `body` у зашифрованому полі notification/outbox. У тій самій DB-транзакції фіксуються `processed_events`, notification і outbox; ACK — після commit. Redelivery знаходить ту саму notification за бізнес-ключем і не перебудовує лист. SMTP retry бере збережений snapshot, а не поточну версію шаблону чи поточні дані CRM. Snapshot має контрольований строк зберігання й доступ, бо може містити персональні дані. Якщо політика не дозволяє snapshot, еквівалентна гарантія вимагає зберегти immutable template version і повний immutable набор параметрів рендерингу.
>
> Старі повідомлення в RabbitMQ, доставлені після релізу, вибирають версію за початковим `event.time`, не за часом повторної доставки. Усі версії лишаються доступними протягом максимального message TTL + DLQ/manual replay window + SMTP retry/retention window. Після першого commit template version і snapshot зафіксовані для кожного повтору.
>
> ## Кроки міграції
>
> | Крок / версія коду | DDL / перенесення даних | Читання / запис | Поведінка повідомлень у черзі | Відкат | Умова переходу до наступного кроку / contract |
> |---|---|---|---|---|---|
> | **0. V0 (поточна)** | Шаблони лише в коді; БД не змінюється | V0 читає вбудовані шаблони; створює notification/outbox за чинною логікою | Consumer обробляє event із поточною версією; RabbitMQ delivery at-least-once, дублікати за `(source,event.id)` | Звичайний попередній image | Підготовлені та перевірені mapping event type → `template_key`, locale fallback і список вбудованих шаблонів |
> | **1. Expand DDL, V0 сумісний** | Під advisory lock створити `notification_template` і `notification_template_release`; додати nullable поля `template_key`, `template_version`, `template_checksum`, `render_snapshot` до notification/outbox. Seed-ити точні чинні шаблони як immutable version `1`, checksum обчислити канонічно | V0 не звертається до нових таблиць і продовжує працювати; нові поля nullable, тож старий код сумісний | Старі queued events обробляються V0 без зміни семантики; нові таблиці не впливають на consumer | Безпечний rollback V0: additive schema лишається, downgrade не виконується | Міграція пройшла; перевірені рядки й checksum у seed; V0 працює зі схемою розширення |
> | **2. V1 dual-read / snapshot writer** | Без руйнівного DDL; індекс на release lookup та унікальність `(template_key, version)` | Для нових подій V1 вибирає version за `event.time`; якщо таблиця/версія відсутня, використовує embedded fallback і створює alert. У commit фіксує template metadata і encrypted render snapshot разом з outbox | Queued events до/після релізу можна обробити; selector бере release, чинний на початковий event time. Redelivery після commit не створює нового повідомлення. SMTP retry повторно надсилає той самий snapshot | Повернення V0 безпечно: він ігнорує додані поля/таблиці. Не відкочувати DDL | Усі нові notifications мають version/checksum/snapshot; відсутні fallback cases або вони пояснені; перевірено retry після зміни поточного template |
> | **3. Backfill та dual verification** | Backfill лише для старих notification/outbox, які вже мають однозначний template і дані рендерингу. Невідновлювані записи позначити `legacy_unversioned`, не вигадувати snapshot. Перевірити FK/indexes/row counts | V1 продовжує запис у таблицю; читає template version із БД. Інструмент звіряє результат рендерингу, але не змінює вже створені повідомлення | Старі черги можуть бути redelivered; `event.time` вибирає стару version. Для вже commit-нутих подій підставляється збережений metadata/snapshot; не перегенеровувати з актуального шаблону | V0/V1 rollback лишається можливим через embedded fallback; зворотний backfill не потрібен | Backfill reconciliation без unexplained rows; черга, retry outbox і DLQ містять тільки payload-и, що сумісні з V1; `legacy_unversioned` має окреме ручне рішення |
> | **4. V2 DB-authoritative** | Схема не руйнується; за потреби додати `NOT NULL` лише для нових rows після перевірки backfill, не для історичних винятків | V2 читає тільки versioned DB template для нових notifications; записує metadata та snapshot. Embedded шаблон лишається disabled fallback під тимчасовим feature flag для аварійного повернення | Events, що надійшли після deploy, і старі events обробляються за event-time release rule; retry завжди відтворює закомічений snapshot. Невідома версія — quarantine/DLQ та alert, без silent fallback на latest | Rollback на V1 безпечний, бо V1 уміє прочитати DB та має fallback; V0 rollback дозволити лише до завершення контрактного вікна та якщо нові поля nullable | V2 успішно працює у staging, потім production протягом погодженого спостережного вікна; немає нових embedded fallback, DLQ через template lookup або snapshot mismatch |
> | **5. Contract старого коду** | Видалити embedded template assets/fallback у наступному release; не видаляти таблиці/версії. Пізніше можна прибрати лише доведено непотрібні legacy поля окремою міграцією | Код читає таблицю й збережений snapshot; єдиний source для нових листів — versioned templates | Зберігати старі template versions щонайменше до спливу максимального TTL/DLQ replay + retry/retention та завершення всіх in-flight deliveries. Manual DLQ replay використовує первісну template version/snapshot | Після видалення embedded fallback повернення на V0 не гарантується; для rollback використовувати останню сумісну V1/V2 image. Contract можна відкотити лише forward-fix-ом, не простим downgrade | Власник підтвердив, що попередні images більше не потрібні для rollback, старі event/DLQ строки спливли, усі активні outbox мають template metadata/snapshot, backup і restore перевірені |
>
> **Expand/contract правило:** релізи 1–4 мають бути сумісними з попередньою схемою й містити лише additive зміни. Видалення коду/legacy полів відкладене на окремий contract-реліз після rollback window. DB migration wrapper бере advisory lock. `event.time` є ключем вибору версії для ще не оброблених старих повідомлень; уже створена notification має незмінну прив'язку й snapshot. Для repeat `resend` з новим `deliveryCycle` використовувати вихідний snapshot, якщо бізнес не запросив явне створення нового повідомлення/нового template version.
>
> ## Runbook розгортання
>
> ### Спільні передумови
>
> - PR merged у `main`; CI gates зелені: lint, unit, integration, OpenAPI/AsyncAPI contract-check, image scan. Для production додатково зафіксовані staging status `success` і точний image digest.
> - Deploy і міграції серіалізовані: `notifications-deploy` concurrency та PostgreSQL advisory lock. Переконатися, що немає активного deploy/міграції іншого оператора.
> - VM доступна; перевірені TLS endpoint, DNS, SSH host key та потрібний deploy environment approval. Staging/prod secrets ізольовані, SSH key не передається в командний рядок.
> - Перевірити наявність поточного `current.digest`, `current.sha` і зовнішнього PostgreSQL backup. До production additive migration перевірити останній backup завершений і storage доступне; у staging — наявність тестових даних/restore за потребою.
> - Записати початкові метрики: API 5xx, `/ready`, RabbitMQ ready/unacked/queue depth, consumer lag, outbox pending/oldest age, SMTP retry/failure, PDF retry, активні durable timers та розмір таблиць.
> - Переконатися, що новий digest існує в GHCR і має commit SHA, який відповідає успішній staging перевірці. `latest` не використовувати.
>
> ### Runbook: staging
>
> | Крок | Дія | Перевірка / критерій переходу |
> |---|---|---|
> | S1 | Отримати candidate commit SHA і image digest із CI summary; перевірити scan та quality status | Артефакт/summary містить SHA, digest і успішні gates; digest валідний `sha256:<64 hex>` |
> | S2 | Зберегти стан staging: поточний SHA/digest, queue depth, outbox age, timers; перевірити відновлюваність staging DB | Deployment журнал має початковий стан; попередній digest присутній |
> | S3 | Викликати `ops/deploy.sh staging notifications <commit-sha> ghcr.io/<org>/kavohub-notifications@sha256:<digest>` | Скрипт атомарно зберіг current digest у `previous.digest`, записав attempt, завантажив exact digest; міграція отримала advisory lock і завершилася |
> | S4 | Перевірити `GET /health` та `/ready` через локальний health endpoint і staging reverse proxy | `/health`=200; `/ready`=200 перед маршрутизацією. SMTP/Odoo degraded допустимі, якщо core checks ready |
> | S5 | Запустити `ops/smoke-test.sh notifications "$STAGING_BASE_URL"` | API smoke успішний; template lookup/version/checksum перевірені; synthetic event дає один notification/outbox; duplicate event не створює другого; resend/retry відтворює той самий snapshot |
> | S6 | Перевірити RabbitMQ consumer, unacked/lag; outbox pending/age; retry/DLQ; існуючі 15-хв резервні та 24-год shipment timers | Consumer під'єднаний; unacked після стабілізації повернулися до baseline; backlog не росте; timer dueAt не скинувся |
> | S7 | Завершити deployment record і commit status `kavohub/staging-deploy-smoke` | У журналі є SHA, digest, actor, час, результат, міграція, smoke, попередній digest. Тільки `success` дозволяє production promotion |
> | S8 | Якщо будь-який gate/smoke критично падає — `ops/deploy.sh staging notifications --previous` | Попередній digest відновився; `/health`, `/ready`, smoke проходять; staging status позначається failure для candidate SHA; DDL не downgrade-иться |
>
> ### Runbook: production
>
> | Крок | Дія | Перевірка / критерій переходу |
> |---|---|---|
> | P1 | Вручну подати production promotion для SHA, що пройшов staging; candidate job бере найновіший status за `created_at` і відновлює digest | Найновіший status для `kavohub/staging-deploy-smoke` має success і містить валідний digest; image pull за digest успішний |
> | P2 | Оператор переглядає staging report, зміни шаблонів/міграцій, backup, queue/outbox/timer baseline і погоджує production Environment | Required reviewer/ручне погодження виконане відповідно до обмежень GitHub plan; якщо GitHub environment protection недоступний, діє погоджений альтернативний контроль |
> | P3 | Перевірити maintenance window/бізнес-навантаження, відсутність паралельного deploy, `previous.digest`, GHCR digest, SSH/DNS/TLS і зовнішній backup | Є придатний rollback digest; backup свіжий/перевірений; production secrets і зовнішні endpoints правильні |
> | P4 | Запустити deploy за точним image digest; скрипт зберігає поточний digest в `previous.digest` до зміни, створює deployment record і запускає migration wrapper під advisory lock | Expand міграція успішна, backward-compatible; за lock timeout/DDL failure deploy припиняється до заміни контейнерів |
> | P5 | Recreate: прибрати API з upstream, дочекатися HTTP drain; зупинити worker SIGTERM/drain; запустити API і worker на новому digest | In-flight unacked повертаються в RabbitMQ; DB commit/ACK послідовність збережена; outbox/timer state зберігся |
> | P6 | Почекати readiness та виконати `GET /health`, `GET /ready`, потім production `ops/smoke-test.sh` | `/health`=200, `/ready`=200 у визначене вікно; smoke проходить; API повертається в upstream лише після ready |
> | P7 | Перевірити queue/unacked/lag, outbox age, SMTP/PDF retry, template version/checksum, 15-хв reserve deadline і 24-год invoice shipment deadline | Немає різкого зростання lag/error rate; повтори використовують збережений snapshot і версію; таймери продовжують від початкового `event.time` |
> | P8 | Позначити реліз успішним, зафіксувати `current.sha`, `current.digest`, завершити JSONL deployment record і повідомлення про реліз | Журнал містить середовище, модуль, SHA, digest, actor, start/end/duration, попередній digest, migration id, smoke result, queue/outbox snapshots і result |
> | P9 | Якщо `/ready`=503 понад поріг, smoke падає, міграція/контракт несумісні або consumer/outbox має критичну помилку — виконати автоматичний `ops/deploy.sh production notifications --previous`; якщо auto rollback неуспішний — зупинити pipeline і перейти на ручне втручання | Попередній digest піднявся; `/health`, `/ready`, smoke проходять; traffic повертається. DB downgrade не запускається; additive expand schema лишається |
> | P10 | Ручний rollback, якщо автоматичний не спрацював: закрити/не відкривати ingress, зберегти логи й статус черг; перевірити `previous.digest`, виконати rollback з VM через адміністратора; повторити health/readiness/smoke | Якщо previous digest недоступний, використовувати тільки digest із підписаного/збереженого deployment record; не `latest`. Записати виконавця, причину, результати й час відновлення |
>
> ### Smoke-запити
>
> Приклади для runbook; `BASE_URL` — адреса відповідного середовища. `/health` має бути доступний health checker-у, а `/ready` — reverse proxy/оператору; не відкривати діагностику назовні без потреби.
>
> ```bash
> curl --fail --silent --show-error --max-time 2 "$BASE_URL/health"
> curl --fail --silent --show-error --max-time 3 "$BASE_URL/ready"
> # API smoke: автентифікований read-only endpoint; не запускати реальне resend у production.
> curl --fail --silent --show-error --max-time 5 \
>   -H "Authorization: Bearer $SMOKE_TOKEN" \
>   -H "X-Correlation-Id: $SMOKE_CORRELATION_ID" \
>   "$BASE_URL/api/v1/notifications?page=1&pageSize=1"
> ```
>
> Production smoke не створює реального листа, не викликає платіж і не змінює дані клієнта. Перевірка фактичної доставки SMTP виконується synthetic/internal recipient-ом тільки якщо це погоджено і не створює клієнтського повідомлення.
>
> ### Deployment record
>
> Для кожної спроби і rollback додавати окремий запис JSONL на VM і CI summary:
>
> ```json
> {
>   "environment": "production",
>   "module": "notifications",
>   "commitSha": "<40-char-git-sha>",
>   "imageDigest": "sha256:<64-hex>",
>   "previousDigest": "sha256:<64-hex>",
>   "actor": "<github-actor>",
>   "startedAt": "<RFC3339-UTC>",
>   "finishedAt": "<RFC3339-UTC>",
>   "result": "success|failed|rolled_back",
>   "migration": "<migration-id-or-none>",
>   "smoke": "passed|failed",
>   "rollback": false
> }
> ```
>
> Не записувати access token, SSH key, DSN/password, тіло листа, email одержувача чи персональні дані. Для невдалої спроби запис зберігає error category і correlation/run URL, але не секрети.
>
> ## Рецензія: міграція та runbook
>
> - Історичний event відбирає template release за `event.time`; після першої commit-нутої обробки retries використовують незмінний version/checksum та render snapshot. Це закриває випадок зміни шаблону між первинною спробою й повтором.
> - Дублікати RabbitMQ не створюють другий notification/outbox; але початкове `event.time` і template release rule мають бути частиною перевірок контракту. Версії не можна чистити, поки старі події можуть бути replay-нуті з DLQ.
> - Render snapshot містить потенційно чутливий вміст; потрібні шифрування, обмежений доступ і retention. Якщо зберігати лише checksum без шаблону/параметрів, повторне відтворення неможливе — тому артефакти шаблону та параметрів мають лишатися доступними.
> - Backfill не повинен вигадувати історичний вміст для старих повідомлень; неоднозначні рядки лишаються явно `legacy_unversioned` з ручним правилом.
> - Runbook чітко відрізняє rollback image від downgrade БД. Безпечний auto rollback передбачає backward-compatible expand; contract — окремий реліз після rollback window.
> - Smoke на staging перевіряє duplicate event та повтор листа без реального дублювання; production smoke є read-only. Моніторинг RabbitMQ/outbox потрібен до і після recreate, бо `/ready` сам по собі не показує відкладені листи.
> - **Припущення:** retention RabbitMQ/DLQ, строк ручного requeue, outbox lease timeout, backup freshness threshold і дозволене production maintenance window ще слід зафіксувати конкретними значеннями.
>
> **Висновок рецензента:** план придатний для реалізації, якщо унікальні ключі, immutable template versions і транзакція `processed_events + notification + outbox` задані у схемі; event-time selection тестується на відкладеній доставці; restore/rollback випробувані на staging. Не починати contract cleanup, доки не підтверджено вичерпання старих повідомлень, retry і rollback window.
> '''
> p.write_text(s,encoding='utf-8')
> '@ | python -
> rg -n "Expand/contract|Runbook розгортання|notification_template_release|Smoke-запити|Висновок рецензента" result\yehoian-valentyn\lab-04-production-adr-deployment-yehoian.md````
> - Ran ````$p='result\yehoian-valentyn\lab-04-production-adr-deployment-yehoian.md'
> $body=@'
>
> # Expand/contract: `notification_template` із незмінними версіями
>
> ## Модель даних і правила відтворення
>
> `notification_template` зберігає окремий запис для кожної версії: `(template_key, version)` — унікальний ключ; поля: `locale`, `subject`, `body`, `format`, `checksum`, `created_at`, `status`. Опубліковану версію не редагують: зміна створює нову версію. `notification_template_release` визначає активну версію за `template_key` і `effective_from` (UTC).
>
> Під час першої транзакційної обробки події сервіс обирає версію за початковим `event.time` і release mapping, генерує лист, зберігає `template_key`, `template_version`, `template_checksum` і snapshot `recipient`, `subject`, `body` у зашифрованому notification/outbox. У тій самій DB-транзакції фіксуються `processed_events`, notification і outbox; ACK виконується після commit. Redelivery знаходить ту саму notification за бізнес-ключем, а SMTP retry використовує збережений snapshot — без повторного рендерингу з актуальної версії шаблону чи поточних даних CRM.
>
> Старі повідомлення RabbitMQ, доставлені після релізу, обирають версію за первісним `event.time`, не за часом повторної доставки. Усі версії лишаються доступними щонайменше протягом максимального message TTL + DLQ/manual replay window + SMTP retry/retention window. Snapshot може містити персональні дані, тому потрібні шифрування, обмежений доступ і строк зберігання. Якщо зберігати лише checksum, без шаблону та параметрів рендерингу, повторне відтворення не гарантоване.
>
> ## Кроки міграції
>
> | Крок / версія коду | DDL / перенесення даних | Читання / запис | Поведінка повідомлень у черзі | Можливість відкату | Умова переходу до contract |
> |---|---|---|---|---|---|
> | **0. V0 (поточна)** | Шаблони лише в коді; схема без змін | V0 читає embedded templates; створює notification/outbox чинним способом | Consumer at-least-once; дублікати за `(source,event.id)` | Попередній image за digest | Підготовлено mapping event type → template key, locale fallback і перелік поточних шаблонів |
> | **1. Expand DDL, V0 сумісний** | Під advisory lock створити `notification_template` і `notification_template_release`; додати nullable `template_key`, `template_version`, `template_checksum`, `render_snapshot` до notification/outbox. Seed-ити точний вміст поточних шаблонів як immutable version `1` і зберегти checksum | V0 не звертається до нових таблиць і продовжує працювати; поля nullable | Старі queued events обробляються V0 без зміни семантики | Безпечний rollback до V0; additive schema лишається, downgrade не виконується | DDL і seed завершилися; перевірено кількість рядків/checksum; V0 працює зі схемою |
> | **2. V1 dual-read / snapshot writer** | Лише сумісні індекси та унікальність `(template_key, version)` | Для нових notifications V1 обирає версію за `event.time`; за відсутності запису використовує embedded fallback і створює alert. У транзакції фіксує template metadata та encrypted render snapshot | Відкладена подія вибирає version за event-time; redelivery після commit не створює другого outbox. SMTP retry надсилає той самий snapshot | V0 rollback безпечний, оскільки старий код ігнорує додані поля; DDL не відкочується | Нові записи мають version/checksum/snapshot; retry після зміни активного шаблону відтворює той самий вміст |
> | **3. Backfill і dual verification** | Backfill лише для історичних notification/outbox із однозначно відомими template та параметрами. Неоднозначні позначити `legacy_unversioned`, не вигадувати snapshot | V1 читає версії з БД; звірка не змінює вже сформовані повідомлення | Стара подія, яку вперше обробляють після релізу, використовує event-time mapping. Уже commit-нута — збережені metadata/snapshot. Не рендерити її з latest | V0/V1 rollback можливий, поки embedded fallback лишається | Reconciliation без unexplained rows; `legacy_unversioned` має ручне правило; черги/DLQ сумісні з V1 |
> | **4. V2 DB-authoritative** | Схема лишається additive; `NOT NULL` дозволений лише для нових записів після перевірки винятків | V2 читає DB templates для нових листів і зберігає immutable version/snapshot. Embedded fallback лишається вимкненим feature flag на rollback window | Невідома version → quarantine/DLQ + alert, без мовчазного fallback на latest. Retry використовує persisted snapshot | Rollback на V1 безпечний. V0 — лише якщо його сумісність і nullable fields підтверджені | V2 відпрацювала узгоджене спостережне вікно; нема нових fallback, template lookup DLQ чи checksum mismatch |
> | **5. Contract старого коду** | Окремим релізом видалити embedded assets/fallback; таблиці та версії не видаляти. Видалення legacy fields — окрема пізніша міграція | Єдиним джерелом для нових листів стають versioned DB templates; кожен outbox зберігає version і snapshot | Старі template versions зберігаються до завершення queue TTL, DLQ/manual replay, SMTP retry/retention та rollback windows | Повернення до V0 після видалення fallback не гарантується; rollback тільки на сумісну V1/V2. Contract відновлюється forward-fix, не простим downgrade | Підтверджено, що старі images не потрібні; черги/outbox/DLQ та активні timers вичерпані або versioned; backup і restore перевірені |
>
> **Expand/contract правило:** кроки 1–4 — тільки additive й backward-compatible. Contract — окремий реліз після rollback window. Для ще не обробленого старого event версію визначає `event.time`; після першого commit notification має незмінну version і render snapshot. Повторний `resend` збільшує `deliveryCycle`, але використовує вихідний snapshot, якщо бізнес-процес явно не створює нове повідомлення.
>
> # Runbook розгортання
>
> ## Спільні передумови
>
> - CI gates зелені: lint, unit/integration, OpenAPI/AsyncAPI contract-check, image scan. Для production SHA має успішний staging deploy/smoke status та прив'язаний digest.
> - Немає паралельного deploy; `notifications-deploy` concurrency та PostgreSQL advisory lock доступні.
> - VM доступна; перевірені TLS endpoint, DNS, SSH host key, deploy access і потрібне погодження production Environment. Staging/prod secrets розділені.
> - Записані поточні `current.sha`, `current.digest`, попередній digest, стан backup, API 5xx/readiness, RabbitMQ queue/unacked/consumer lag, outbox pending/age, SMTP/PDF retry та активні durable timers.
> - Для production перевірено актуальний зовнішній PostgreSQL backup і доступ до нього. Candidate image існує у GHCR; deploy лише за digest, тег `latest` не застосовується.
>
> ## Runbook: staging
>
> | Крок | Дія | Перевірка / умова переходу |
> |---|---|---|
> | S1 | Взяти commit SHA і digest із CI summary; перевірити quality і scan | SHA відповідає merge commit; digest має формат `sha256:<64 hex>` |
> | S2 | Зафіксувати початковий digest, queue/outbox/timer baseline та стан тестового DB backup | Попередній digest доступний; початкові значення є в release record |
> | S3 | Викликати `ops/deploy.sh staging notifications <commit-sha> ghcr.io/<org>/kavohub-notifications@sha256:<digest>` | VM атомарно зберегла поточний digest у `previous.digest`; deploy record створений; expand migration отримала advisory lock і завершилася |
> | S4 | Перевірити `GET /health` і `GET /ready` | Обидва 200; SMTP/Odoo degraded допустимі за умови готових БД, міграцій та RabbitMQ |
> | S5 | Запустити `ops/smoke-test.sh notifications "$STAGING_BASE_URL"` | API smoke; version/checksum шаблону; synthetic event створює один notification/outbox; дубль event не створює другого; retry відтворює snapshot |
> | S6 | Перевірити RabbitMQ consumer/unacked/lag, outbox age, retry/DLQ та таймери | Consumer під'єднався; backlog не зростає; 15-хв reserve timer і 24-год shipment timer не скинулися |
> | S7 | Записати результат у deployment journal і commit status `kavohub/staging-deploy-smoke` | Запис містить SHA, digest, actor, час, migration, smoke, попередній digest і результат; тільки success допускає promotion |
> | S8 | При критичному fail виконати `ops/deploy.sh staging notifications --previous` | Попередній digest відновлено; health/ready/smoke проходять; status candidate SHA — failure; DDL не downgrade-иться |
>
> ## Runbook: production
>
> | Крок | Дія | Перевірка / умова переходу |
> |---|---|---|
> | P1 | Подати ручний promotion із SHA, що пройшов staging; candidate job сортує statuses за `created_at` і відновлює digest | Найновіший `kavohub/staging-deploy-smoke` для цього SHA — success; digest валідний і pullable |
> | P2 | Переглянути staging report, шаблонні зміни, міграцію, backup і queue/outbox/timer baseline; пройти ручне погодження | Environment approval виконаний; якщо GitHub plan/visibility не підтримує його, використано затверджений альтернативний контроль |
> | P3 | Перевірити відсутність паралельного deploy, `previous.digest`, SSH/DNS/TLS, production secrets і backup | Previous digest доступний; зовнішній backup завершений і storage доступне |
> | P4 | Запустити deploy за точним `image@sha256:...`; скрипт записує поточний digest у `previous.digest` перед заміною та створює deployment record | Expand migration успішна під advisory lock і backward-compatible; при lock timeout чи DDL error заміну контейнерів зупинити |
> | P5 | Recreate: прибрати API з upstream, drain HTTP, зупинити worker через SIGTERM, запустити API й worker на новому digest | Завершені транзакції commit+ACK; незавершені unacked повернуті в RabbitMQ; outbox/timer state лишився в PostgreSQL |
> | P6 | Дочекатися ready; виконати `/health`, `/ready` і production smoke | `/health`=200, `/ready`=200 у межах readiness window; smoke pass; трафік повертається лише після ready |
> | P7 | Перевірити consumer lag, unacked, outbox age, SMTP/PDF retries, template version/checksum і таймери | Немає різкого зростання помилок/lag; повтор листа використовує збережений snapshot; 15 хв і 24 год рахуються від початкових подій |
> | P8 | Завершити rollout та deployment journal | Є SHA, digest, environment, actor, start/end/duration, previous digest, migration, smoke, queue/outbox snapshot і результат |
> | P9 | Якщо `/ready`=503 довше за поріг, smoke падає або consumer/outbox критично деградує — автоматичний `ops/deploy.sh production notifications --previous` | Попередній digest піднявся; health/ready/smoke проходять; additive schema лишається, DB downgrade не запускається |
> | P10 | Якщо автоматичний rollback невдалий: лишити ingress закритим, зберегти логи/status, адміністратору вручну перевірити `previous.digest` і виконати rollback, потім повторити smoke | Якщо файл недоступний — брати digest лише з перевіреного deployment record, ніколи не `latest`; зафіксувати виконавця, причину й час відновлення |
>
> ## Smoke-запити
>
> `BASE_URL` — URL середовища. `/health` потрібен liveness monitor-у; `/ready` — reverse proxy та оператору. Не відкривати діагностику зовні без потреби.
>
> ```bash
> curl --fail --silent --show-error --max-time 2 "$BASE_URL/health"
> curl --fail --silent --show-error --max-time 3 "$BASE_URL/ready"
> # Лише read-only endpoint; production smoke не створює resend і не надсилає клієнтський лист.
> curl --fail --silent --show-error --max-time 5 \
>   -H "Authorization: Bearer $SMOKE_TOKEN" \
>   -H "X-Correlation-Id: $SMOKE_CORRELATION_ID" \
>   "$BASE_URL/api/v1/notifications?page=1&pageSize=1"
> ```
>
> ## Deployment record
>
> Кожна deploy і rollback спроба додає окремий JSONL record на VM та CI summary. Приклад полів:
>
> ```json
> {
>   "environment": "production",
>   "module": "notifications",
>   "commitSha": "<40-char-git-sha>",
>   "imageDigest": "sha256:<64-hex>",
>   "previousDigest": "sha256:<64-hex>",
>   "actor": "<github-actor>",
>   "startedAt": "<RFC3339-UTC>",
>   "finishedAt": "<RFC3339-UTC>",
>   "result": "success|failed|rolled_back",
>   "migration": "<migration-id-or-none>",
>   "smoke": "passed|failed",
>   "rollback": false
> }
> ```
>
> Не журналювати access token, SSH key, DSN/password, email одержувача, тіло листа чи інші персональні дані. Error зберігається категорією та з посиланням на workflow run.
>
> ## Рецензія: міграція та runbook
>
> - Event-time selection та persisted version/checksum/snapshot роблять повтор листа відтворюваним і після зміни активного шаблону; треба зберігати потрібні template versions до кінця queue/DLQ/retry/rollback вікна.
> - Backfill не вигадує дані для неоднозначних історичних повідомлень; `legacy_unversioned` потребує явного ручного правила.
> - Render snapshot може містити персональні дані: потрібні шифрування, обмежений доступ і retention; одного checksum недостатньо для рендерингу.
> - Runbook відділяє rollback image від DB downgrade. Безпечний автоматичний rollback залежить від backward-compatible expand; contract виконується окремо після rollback window.
> - Staging smoke перевіряє дубль event і snapshot replay; production smoke лишається read-only. Потрібні метрики consumer/outbox окремо від `/ready`.
> - **Припущення:** message TTL/DLQ replay, outbox lease timeout, backup freshness threshold і production maintenance window ще треба визначити числами.
>
> **Висновок рецензента:** план придатний, якщо схема реалізує унікальні `(template_key, version)`, транзакційне збереження `processed_events + notification + outbox`, незмінні опубліковані версії та персистентний render snapshot. Contract cleanup не починати, доки старі messages, retries і rollback window не завершені.
> '@
> Add-Content -Path $p -Value $body -Encoding utf8
> Get-Item $p | Select-Object FullName,Length````
> - Ran ``@'
> from pathlib import Path
> p=Path(r'result/yehoian-valentyn/lab-04-production-adr-deployment-yehoian.md')
> s=p.read_text(encoding='utf-8-sig')
> s=s.replace('''| Таймер підтвердження резерву (15 хв у ЛР3) | Аналогічно зберігається durable deadline/version. Restart не має створити другий timeout alert; дедуплікація за `orderId + version`. |''','''| Очікування `inventory.stock.reserved` для підтвердження замовлення (15 хв) | ЛР3 фіксує deadline від `event.time` у `orders.order.confirmed`. Він зберігається як durable deadline/version; `reservation_failed` скасовує його. Після 15 хв без резерву клієнтського підтвердження немає, IT alert дедуплікується за `orderId + version`; restart не скидає таймер. |''')
> s=s.replace('''| Таймер shipment до рахунка (24 год) | Deadline зберігається як durable `dueAt` (від `event.time`), а не як in-memory timer. Після restart новий worker відновлює незавершені очікування; не починає 24 години заново. Якщо shipment надійшов до дедлайну — застосовує зв'язаний рахунок; після дедлайну стан переходить у `suppressed` згідно з ЛР3. |''','''| Очікування shipment перед листом із рахунком (24 год) | Це інший таймер: для `billing.invoice.issued`, що надійшла раніше за `inventory.shipment.dispatched`. `dueAt` зберігається довговічно; після shipment flow продовжується, після 24 год без shipment — `suppressed`. |''')
> s=s.replace('''До кожного deploy прикладу прикріплюється попередній SHA-тег і повний digest; відкат виконується за digest, а тег лишається індексом у deployment journal.''','''До кожного deploy у journal записуються попередній SHA-тег і повний digest; відкат виконується за digest, а тег лишається індексом у deployment journal.''')
> p.write_text(s,encoding='utf-8')
> '@ | python -
> rg -n "Таймер підтвердження|Таймер shipment до рахунка|Очікування `inventory.stock.reserved`|Очікування shipment перед листом|Expand/contract:|Runbook розгортання|Сценарій A|Сценарій B" result\yehoian-valentyn\lab-04-production-adr-deployment-yehoian.md``
> - Ran `Get-Content result\yehoian-valentyn\lab-04-production-adr-deployment-yehoian.md | Select-Object -Skip 879 -First 7; rg -n "previous.tag|попередній SHA-тег" result\yehoian-valentyn\lab-04-production-adr-deployment-yehoian.md`
> - Ran ``@'
> from pathlib import Path
> p=Path(r'result/yehoian-valentyn/lab-04-production-adr-deployment-yehoian.md')
> s=p.read_text(encoding='utf-8-sig')
> s=s.replace('''Seed-ити точний вміст поточних шаблонів як immutable version `1` і зберегти checksum''','''Seed-ити точний вміст поточних шаблонів як immutable version `1`, створити початковий release mapping з `effective_from` раніше найстарішої події, яку ще можуть доставити/replay-нути, і зберегти checksum''')
> s=s.replace('''"previousDigest": "sha256:<64-hex>",
>   "actor"''','''"previousDigest": "sha256:<64-hex>",
>   "previousCommitSha": "<previous-40-char-git-sha>",
>   "actor"''')
> s=s.replace('''| P9 | Якщо `/ready`=503 довше за поріг, smoke падає або consumer/outbox критично деградує — автоматичний `ops/deploy.sh production notifications --previous` | Попередній digest піднявся; health/ready/smoke проходять; additive schema лишається, DB downgrade не запускається |''','''| P9 | Якщо `/ready`=503 довше за поріг, smoke падає або consumer/outbox критично деградує — автоматичний `ops/deploy.sh production notifications --previous` повертає image за digest, який відповідає попередньому SHA-тегу в deployment journal | Попередній digest піднявся; health/ready/smoke проходять; additive schema лишається, DB downgrade не запускається |''')
> p.write_text(s,encoding='utf-8')
> '@ | python -
> rg -n "початковий release mapping|previousCommitSha|попередньому SHA-тегу" result\yehoian-valentyn\lab-04-production-adr-deployment-yehoian.md``
>
> </details>
</details>

Додав до [документа ЛР4](./corporate-software-systems-lessons/result/yehoian-valentyn/lab-04-production-adr-deployment-yehoian.md):

- Покрокову expand/contract міграцію з версіонованими шаблонами, вибором версії за `event.time` і збереженим snapshot листа для повторної доставки. Позначив вимоги до сумісності, backfill, rollback і строку зберігання старих версій.
- Окремі runbook-и staging і production: передумови, кроки, health/readiness та smoke-запити, перевірки черги й outbox, rollback за попереднім digest і deployment record.
- Припущення та рецензію: зокрема про retention черги/DLQ, snapshot із персональними даними та умови, за яких безпечно починати contract-крок.

> Виправ:\
> 1\. Сценарій B: production-міграція виконується вперше саме на цьому кроці (окрема БД), відкат образу її не скасовує.\
> 2\. Крок 1 міграції: джерело межі effective_from (TTL черги + DLQ replay + SMTP retry), число позначити припущенням.\
> 3\. legacy_unversioned: визначити відповідального за ручне правило.\
> 4\. Retention snapshot: відкрите питання з відповідальним.\
> 5\. Runbook: випадок першого deploy, коли previous.digest порожній.

<details><summary>2 previous messages</summary>

> Внесу ці уточнення в міграційний план і runbook. Межу `effective_from` порахую з явно позначених припущень про RabbitMQ TTL, DLQ replay, SMTP retry та 24-годинне очікування shipment; для першого production deploy окремо опишу випадок без попереднього digest.
>
> <details><summary>Ran 4 commands</summary>
>
> - Ran `rg -n "Сценарій B|00:20–00:22|початковий release mapping|legacy_unversioned|Retention|P3|P4|P9|previous.digest|Крок 1" result\yehoian-valentyn\lab-04-production-adr-deployment-yehoian.md`
> - Ran ``@'
> from pathlib import Path
> p=Path(r'result/yehoian-valentyn/lab-04-production-adr-deployment-yehoian.md')
> s=p.read_text(encoding='utf-8-sig')
> s=s.replace('''| 00:20–00:22 | Deploy записує поточний digest у `previous.digest`, бере advisory lock і застосовує ту саму expand migration (або підтверджує, що вона вже застосована); recreate зупиняє API/worker та запускає новий image за digest | Expand schema успішна, старий код досі сумісний. `previous.digest` містить digest попередньої версії | API drain-иться; worker припиняє отримувати нові delivery. Завершені транзакції commit+ACK; in-flight, не ACK-нуті delivery повертаються у RabbitMQ. Outbox і retry schedule лишаються в БД |''','''| 00:20–00:22 | Окрема production БД ще не має цієї схеми: саме на цьому кроці deploy вперше бере advisory lock і виконує expand migration. Перед заміною контейнерів зберігає поточний production digest у `previous.digest`, потім recreate запускає новий image | Міграція застосована до production вперше; staging має окрему БД і не змінює цей факт. Additive schema сумісна зі старим кодом. Відкат образу її не скасовує | API drain-иться; worker припиняє нові delivery. Commit-нуті транзакції ACK-нуті; решта повертаються в RabbitMQ. Outbox/retry schedule лишаються в production БД |''')
> s=s.replace('''Seed-ити точний вміст поточних шаблонів як immutable version `1`, створити початковий release mapping з `effective_from` раніше найстарішої події, яку ще можуть доставити/replay-нути, і зберегти checksum''','''Seed-ити точний вміст поточних шаблонів як immutable version `1`, створити початковий release mapping із `effective_from = T_migration - 39 days` (межа обчислена з queue TTL + DLQ replay + shipment wait + SMTP retry; числові горизонти — припущення нижче), і зберегти checksum''')
> s=s.replace('''Reconciliation без unexplained rows; `legacy_unversioned` має ручне правило; черги/DLQ сумісні з V1''','''Reconciliation без unexplained rows; ручне правило для `legacy_unversioned` затвердив Notifications product owner, виконав оператор; черги/DLQ сумісні з V1''')
> s=s.replace('''- **Припущення:** message TTL/DLQ replay, outbox lease timeout, backup freshness threshold і production maintenance window ще треба визначити числами.''','''- **Припущення щодо межі event-time mapping:** queue TTL — 7 днів; дозволений DLQ/manual replay window — 30 днів; рахунок може чекати shipment до 24 годин до створення листа; SMTP має 3 спроби загалом із двома інтервалами максимум по 5 хв 30 с і send timeout до 30 с на спробу (разом до 12 хв 30 с). Сума — близько 38 днів 12 хв 30 с, округлено до 39 днів. Отже, початковий release mapping встановлюється на `T_migration - 39 days` UTC. Це консервативне проєктне припущення; його треба замінити реальним RabbitMQ TTL, DLQ policy та максимальною затримкою обробки до deploy. Якщо replay window необмежений, скінченна межа не гарантує вибір старої версії — старі versions треба зберігати безстроково або обмежити replay.
> - **legacy_unversioned:** accountable за ручне правило — Notifications / Reporting product owner (роль ще не призначена); оператор виконує класифікацію тільки після погодження власником бізнес-повідомлення. До рішення запис лишається quarantined і не надсилається клієнту.
> - **Snapshot retention — відкрите питання Q-TPL-RET-01:** строк зберігання snapshot із recipient/subject/body не визначений. Відповідальний за пропозицію та виконання — Notifications service owner; строк має погодити директор/відповідальна за приватність особа. До затвердження не видаляти snapshot активних/retry/DLQ повідомлень; retention для terminal записів не автоматизувати.
> - Інші припущення: outbox lease timeout, backup freshness threshold і production maintenance window треба визначити числами.''')
> s=s.replace('''| S2 | Зафіксувати початковий digest, queue/outbox/timer baseline та стан тестового DB backup | Попередній digest доступний; початкові значення є в release record |''','''| S2 | Зафіксувати початковий digest, queue/outbox/timer baseline та стан тестового DB backup | Якщо staging уперше розгортається і `previous.digest` порожній, позначити `firstDeployment=true`; `--previous` не доступний. За потреби підготувати окремий перевірений bootstrap recovery digest або прийняти ручне відновлення; факт записати в release record |''')
> s=s.replace('''| P3 | Перевірити відсутність паралельного deploy, `previous.digest`, SSH/DNS/TLS, production secrets і backup | Previous digest доступний; зовнішній backup завершений і storage доступне |''','''| P3 | Перевірити відсутність паралельного deploy, `previous.digest`, SSH/DNS/TLS, production secrets і backup | Якщо це перший production deploy і `previous.digest` порожній, явно позначити `firstDeployment=true`; `--previous` не має rollback target. До старту або визначити окремий перевірений bootstrap recovery digest, або зафіксувати, що при невдачі ingress лишається закритим до ручного відновлення. Для наступних deploy previous digest має бути доступний |''')
> s=s.replace('''| P4 | Запустити deploy за точним `image@sha256:...`; скрипт записує поточний digest у `previous.digest` перед заміною та створює deployment record | Expand migration успішна під advisory lock і backward-compatible; при lock timeout чи DDL error заміну контейнерів зупинити |''','''| P4 | Запустити deploy за точним `image@sha256:...`; якщо `current.digest` існує — скрипт зберігає його в `previous.digest`; якщо це first deploy — лишає `previous.digest` порожнім і записує `previousDigest=null`, `firstDeployment=true` | Expand migration успішна під advisory lock і backward-compatible; при lock timeout чи DDL error заміну контейнерів зупинити |''')
> s=s.replace('''| P9 | Якщо `/ready`=503 довше за поріг, smoke падає або consumer/outbox критично деградує — автоматичний `ops/deploy.sh production notifications --previous` повертає image за digest, який відповідає попередньому SHA-тегу в deployment journal | Попередній digest піднявся; health/ready/smoke проходять; additive schema лишається, DB downgrade не запускається |''','''| P9 | Якщо `/ready`=503 довше за поріг, smoke падає або consumer/outbox критично деградує — автоматичний `--previous` повертає image за попереднім digest/SHA-тегом із journal. Якщо `previous.digest` порожній (перший deploy), не викликати `--previous`: закрити ingress і перейти до bootstrap/manual recovery | Для наявного previous: попередній digest піднявся, health/ready/smoke проходять; additive schema лишається. Для first deploy: recovery target вибраний вручну/із bootstrap record або сервіс лишається недоступним; DB downgrade не запускається |''')
> p.write_text(s,encoding='utf-8')
> '@ | python -
> rg -n "T_migration|39 днів|legacy_unversioned|Q-TPL-RET-01|firstDeployment|окрема production БД|previous.digest порожній" result\yehoian-valentyn\lab-04-production-adr-deployment-yehoian.md``
> - Ran `Get-Content result\yehoian-valentyn\lab-04-production-adr-deployment-yehoian.md | Select-Object -Skip 910 -First 8; Get-Content result\yehoian-valentyn\lab-04-production-adr-deployment-yehoian.md | Select-Object -Skip 986 -First 18`
> - Ran ``@'
> from pathlib import Path
> p=Path(r'result/yehoian-valentyn/lab-04-production-adr-deployment-yehoian.md')
> s=p.read_text(encoding='utf-8-sig')
> s=s.replace('''Це окремий failover drill. **Припущення для несуперечності:** дефект readiness залежить від production-only конфігурації/залежності або smoke у staging не відтворив його; staging успішно поставив status `success` для цього SHA. У production після recreate `/ready` постійно дає 503, а `/health` лишається 200. Production smoke зупиняє відкриття трафіку й запускає автоматичний `--previous`.''','''Це окремий failover drill. **Припущення для несуперечності:** попередній production release уже працює, тому його digest може бути збережений для rollback; однак ця expand migration ще не застосовувалася до окремої production БД і вперше виконується саме в цьому deploy. Дефект readiness залежить від production-only конфігурації/залежності або smoke у staging не відтворив його; staging успішно поставив status `success` для цього SHA. У production після recreate `/ready` постійно дає 503, а `/health` лишається 200. Production smoke зупиняє відкриття трафіку й запускає автоматичний `--previous`.''')
> p.write_text(s,encoding='utf-8')
> '@ | python -
> rg -n "Сценарій B|попередній production release|T_migration|legacy_unversioned|Q-TPL-RET-01|firstDeployment" result\yehoian-valentyn\lab-04-production-adr-deployment-yehoian.md``
>
> </details>
</details>

Оновив [документ ЛР4](./corporate-software-systems-lessons/result/yehoian-valentyn/lab-04-production-adr-deployment-yehoian.md).

У сценарії B expand-міграція тепер уперше застосовується до окремої production БД; rollback повертає попередній образ, але залишає сумісну схему. Також:

- Для `effective_from` задано припущення **39 днів**: queue TTL 7 днів + DLQ replay 30 днів + очікування shipment 24 години + до 12 хв 30 с на SMTP retries. Фактичні TTL і replay window треба підтвердити.
- Ручне правило для `legacy_unversioned` затверджує власник Notifications / Reporting, оператор виконує; до рішення запис залишається в quarantine.
- Retention snapshot оформлено як відкрите питання з відповідальним і погоджувачем.
- Runbook описує перший deploy із порожнім `previous.digest`: `--previous` не запускається; потрібен окремий recovery digest або ручне відновлення.

> Далі остання частина:\
> \- Додаткове завдання Notifications / Reporting: сповіщення про кожне розгортання і відкат усіх модулів та щотижневий звіт для Олега Савчука. Канал, адресати, поля (модуль, тег образу, commit SHA, автор, середовище, результат, тривалість, причина відкату), без секретів і вмісту листів.\
> \- Доставка, якщо Notifications або пошта недоступні: незалежний резервний канал (журнал CI/GitHub, GitHub step summary), без залежності від сервісу, про розгортання якого сповіщення.\
> \- Журнал нових рішень, припущення й відкриті питання (ЛР4).\
> \- Самоперевірка за критеріями lab-04.md і 5 контрольних питань з lab-04.md. Спершу питання, без готових відповідей.

<details><summary>2 previous messages</summary>

> Перегляну критерії оцінювання та контрольні питання в `lab-04.md`, щоб самоперевірка й п’ять питань відповідали методичці. Потім додам сповіщення про релізи, незалежний fallback, журнал рішень, припущення та відкриті питання; контрольні питання залишу без відповідей.
>
> <details><summary>Ran 3 commands</summary>
>
> - Ran `rg -n "Критерії оцінювання|Критерії|Контрольні питання|Що здати|бали|Самоперевірка" lab-04.md; Get-Content lab-04.md | Select-Object -Skip 145 -First 130`
> - Ran `Get-Content lab-04.md | Select-Object -Skip 315 -First 60`
> - Ran ````$p='result\yehoian-valentyn\lab-04-production-adr-deployment-yehoian.md'
> $body=@'
>
> # Додаткове завдання: спостереження за релізами всієї системи
>
> ## Подія релізу й адресати
>
> Усі module deployment workflows (CRM, Orders, Inventory, Billing, Notifications / Reporting) мають публікувати спільний санітизований `release-record.json` для кожного deploy і rollback, навіть якщо deployment job завершився невдало. Окремий GitHub Actions workflow `kavohub-release-observer` реагує на завершення цих deployment workflows (`workflow_run: completed`), читає тільки JSON artifact, перевіряє схему й відправляє повідомлення електронною поштою напряму через налаштований SMTP relay. Він **не викликає Notifications API** й не залежить від модуля, про розгортання якого звітує.
>
> - **Основний адресат:** Олег Савчук, ІТ-адміністратор (`IT_RELEASE_RECIPIENT` — адреса як GitHub Environment secret/variable; конкретну адресу не вшивати в репозиторій).
> - **Копія:** автор релізу та відповідальний власник модуля, якщо їхні адреси доступні через корпоративний каталог і це погоджено; інакше в листі вказується їхній GitHub login.
> - **Канал:** email з незалежного observer workflow через SMTP relay. Для rollback надсилати окреме повідомлення з причиною та результатом відкату; для звичайного deploy — результат і тривалість.
> - **Тема:** `[КавоХаб][<environment>] <module> <result> <short-sha>`.
> - **Тіло:** тільки поля release record нижче. Не включати секрети, токени, DSN, адресу клієнта, тіло листа, PDF чи персональні дані бізнес-клієнта.
>
> ## Запис, fallback і щотижневий звіт
>
> 1. Кожен deployment workflow у фінальному кроці `if: always()` формує schema-validated `release-record.json`, додає короткий результат у `$GITHUB_STEP_SUMMARY`, зберігає JSON як artifact і фіксує deployment/commit status із посиланням на run. Запис включає і невдалий rollout з подальшим rollback як `result: rolled_back`, а також окрему спробу rollback.
> 2. Observer workflow отримує завершений deployment run, перевіряє allowlist workflow name, `main` branch і artifact schema; поля вважаються недовіреним текстом і екрануються перед email. Не запускати команди/скрипти з artifact.
> 3. Observer надсилає лист напряму через SMTP, незалежно від доступності Notifications. Якщо SMTP не відповідає, повторює обмежено (до 3 спроб із паузою 5 хв ±10% як припущення), а потім завершується з failed статусом. Повний release record та причина помилки лишаються в GitHub Actions log, artifact, Summary і deployment history; стандартне GitHub повідомлення про failed workflow є резервним сигналом.
> 4. Щопонеділка observer за розкладом формує звіт за попередні 7 днів із GitHub deployment records/release artifacts: кількість deploy/rollback по модулях і середовищах, невдалі релізи, невідома тривалість, найчастіші причини rollback. Звіт надсилається Олегу email; при недоступній пошті summary/log залишається у scheduled run. Час запуску: **понеділок 07:00 UTC — припущення**, узгодити з робочим графіком Олега та потрібним часовим поясом.
> 5. Якщо сам observer workflow не запускається або падає, GitHub deployment history, commit status, JSON artifact і step summary вже створені deployment workflow і не залежать від observer. Адміністратор може переглянути дані без повідомлення через Notifications або SMTP.
>
> **Припущення щодо GitHub:** потрібні retention artifacts і права observer на читання Actions runs/artifacts/deployments. Workflow із `workflow_run` має бути привілейований мінімально: слухати тільки allowlisted deploy workflows із `main`, не запускати вміст artifact, мати read permissions для журналів і окремий SMTP secret. Збереження artifact має бути не коротшим за період формування тижневого звіту; пропущені/видалені записи позначаються як неповнота звіту, а не трактуються як нуль deploy-ів.
>
> ### Контракт `release-record.json`
>
> ```json
> {
>   "schemaVersion": 1,
>   "eventId": "<workflow-run-id>-<deployment-attempt>",
>   "module": "notifications",
>   "imageTag": "<full-commit-sha-tag>",
>   "imageDigest": "sha256:<64-hex>",
>   "commitSha": "<40-char-git-sha>",
>   "author": "<github-login>",
>   "environment": "staging|production",
>   "result": "success|failed|rolled_back",
>   "startedAt": "<RFC3339-UTC>",
>   "finishedAt": "<RFC3339-UTC>",
>   "durationSeconds": 0,
>   "rollbackReason": null,
>   "previousDigest": "sha256:<64-hex-or-null>",
>   "workflowRunUrl": "<github-actions-run-url>"
> }
> ```
>
> `rollbackReason` обов'язковий для `rolled_back` і може бути короткою категорією (`readiness_timeout`, `smoke_failed`, `operator_requested`), без stack trace, secrets або email-ів. При failed deployment без rollback — `result: failed`, а `rollbackReason` може пояснювати коротку категорію збою. Тривалість обчислюється між `startedAt` і `finishedAt`; часові мітки зберігаються в UTC.
>
> ## Журнал проєктних рішень ЛР4
>
> | ID | Рішення | Статус | Підстава / наслідок |
> |---|---|---|---|
> | ADR-0401 | Production — одна хмарна VM із Docker Compose; бюджет рахувати сумарно для staging і production; Keycloak на production VM поки припущення | Прийнято / частково припущено | Простий супровід і незалежність від офісного живлення; залишаються single point of failure та невизначений кошторис |
> | ADR-0402 | Python 3.12 + FastAPI + Uvicorn лишаємо; non-root multi-stage image, digest deploy, JSON stdout | Прийнято для цього проєктного документа | Відповідає placeholder-у стека; фактичний ADR ЛР1 потрібно звірити перед здачею |
> | ADR-0403 | `/health` — liveness, Compose restart check; `/ready` перевіряє критичні DB/schema/RabbitMQ для proxy/smoke; SMTP/Odoo лише degraded | Прийнято | Не перезапускати живий процес через необов'язкову зовнішню залежність |
> | ADR-0404 | `app-net` internal; лише Notifications і worker додатково в egress-net; Postgres/RabbitMQ без egress і без host ports | Прийнято | Мінімізує доступність core data services з зовнішньої мережі |
> | ADR-0405 | Один deploy одночасно плюс PostgreSQL advisory lock; recreate для одного API та одного consumer-а | Прийнято | Серіалізація міграцій і контрольований drain, без ускладнення rolling на одній VM |
> | ADR-0406 | CI збирає один image; staging status прив'язує SHA до digest; production перевіряє найновіший status за `created_at` і deploy-ить digest; production вручну погоджується | Прийнято умовно | GitHub required reviewers/secrets залежать від visibility і плану; відкрите питання Q-CI-01 |
> | ADR-0407 | Rollback зберігає `previous.digest`; автоматично повертається image, БД лишається на backward-compatible expand схемі | Прийнято | Не запускати production downgrade; contract — окремий реліз |
> | ADR-0408 | Versioned `notification_template`, release mapping за event time, immutable version/checksum і persisted render snapshot | Проєктне рішення | Старі queued events і retries відтворюються; snapshots потребують retention/security policy |
> | ADR-0409 | Deploy/rollback усіх модулів звітуються незалежним GitHub observer; email Олегу та weekly report; GitHub run/deployment record і Summary — резерв | Запропоновано | Notifications/email можуть бути недоступні; fallback не залежить від сервісу, що релізиться |
>
> ## Припущення ЛР4 та відкриті питання
>
> | ID | Тип | Питання / припущення | Відповідальний | Статус / дія |
> |---|---|---|---|---|
> | A4-01 | Припущення | FastAPI/Python відповідає стеку ADR ЛР1; у наданій теці сам ADR зі стеком не знайдено | Студент / власник модуля | Звірити перед здачею |
> | A4-02 | Припущення | Хмарні витрати двох VM, storage, backup і traffic вкладаються у 100 USD/міс | Олег + директор | Порахувати за конкретним провайдером |
> | A4-03 | Припущення | Keycloak працює у production ландшафті та має backup/restore realm config | Олег / власник IAM | Підтвердити топологію й відповідального |
> | A4-04 | Припущення | Queue TTL 7 днів, DLQ/manual replay 30 днів, shipment wait 24 год; event-time lookback округлено до 39 днів | RabbitMQ owner + Notifications owner | Перевірити реальну конфігурацію; при необмеженому replay не видаляти потрібні versions |
> | A4-05 | Припущення | SMTP observer retry до 3 спроб і понеділковий звіт о 07:00 UTC | Notifications owner + Олег | Погодити інтервал і часовий пояс |
> | Q4-01 | Відкрите | Які visibility репозиторію та GitHub plan? Чи доступні environments, secrets і required reviewers для production? | Організаційний GitHub admin | Вирішити до deploy |
> | Q4-02 | Відкрите | Хто є призначеним Notifications product/service owner для затвердження template rules і `legacy_unversioned`? | Керівник проєкту / директор | Призначити accountable; оператор не вирішує бізнес-зміст одноосібно |
> | Q4-03 | Відкрите | Який строк retention для encrypted render snapshots і terminal notifications? | Notifications service owner — пропозиція; директор/privacy contact — погодження | Не автоматизувати purge terminal snapshots до рішення; pending/retry/DLQ snapshots зберігати |
> | Q4-04 | Відкрите | Який реальний SMTP provider, idempotency support і owner mailbox `IT_RELEASE_RECIPIENT`? | Олег + Notifications owner | Налаштувати GitHub secret та погодити retries |
> | Q4-05 | Відкрите | Які RPO/RTO, допустима тривалість recreate outage і backup retention/restore SLA? | Директор + Олег | Зафіксувати числа і провести restore drill |
> | Q4-06 | Відкрите | Які точні threshold для queue lag, outbox age, worker lease і readiness/smoke window? | Notifications owner + Олег | Внести значення в production runbook та alert rules |
> | Q4-07 | Відкрите | Який retention GitHub deployment records/artifacts і чи достатній він для weekly report та audit? | GitHub admin | Налаштувати retention policy/backup експортів |
>
> ## Самоперевірка за критеріями `lab-04.md`
>
> | Критерій | Статус | Коментар |
> |---|---|---|
> | Проєкт образу й health/readiness (1,5 бала) | Виконано як проєкт | Multi-stage Dockerfile, non-root, fixed base tag із вимогою digest pin, `.dockerignore`; `/health` і `/ready` розділені; точний image size лишається оцінкою до першого build |
> | Середовища, Compose і конфігурація (1,5 бала) | Частково | Є C4 local/staging/production, production ADR, egress segmentation, env/secrets. Потрібні бюджетний розрахунок двох VM, уточнення Keycloak placement і GitHub plan |
> | Конвеєр CI/CD (2 бали) | Частково | Є path triggers, quality/contract gates, scan, GHCR, digest promotion, staging status check та ручний production workflow. Умова Environment approval/secrets залежить від відкритого Q4-01; workflow і deploy scripts залишаються проєктними чернетками |
> | Реліз, відкат і міграція схеми (1,5 бала) | Виконано як проєкт | Recreate обґрунтовано; rollback image окремо від DB; два rollback сценарії; expand/contract із template version і snapshot. Таймінги є припущеннями, не виміряні |
> | Runbook і «навчання з відкату» (1,5 бала) | Частково | Є staging/prod процедури, smoke, first-deploy порожній previous digest, rollback journal. Потрібно випробувати на staging, уточнити retention/thresholds і recovery часу |
>
> Це самоперевірка відповідності артефактів, не офіційна оцінка. Реальний запуск сервісів/тестів не виконувався в межах проєктного завдання.
>
> ## Контрольні питання — відповісти студенту
>
> 1. Чим відрізняються етапи `build` і `runtime` у Dockerfile Notifications, що потрапляє в runtime image і як ви оцінюєте його розмір?
> 2. Чому `/health` не перевіряє БД, а `/ready` перевіряє БД, міграції та RabbitMQ? Що відбувається, якщо SMTP або Odoo недоступні?
> 3. Чому CI збирає image один раз і просуває його за digest? Як production перевіряє, що саме цей SHA успішно пройшов staging deploy і smoke?
> 4. Пройдіть expand/contract для `notification_template`: як старе queued event вибирає версію шаблону, як retry відтворює лист, і на якому кроці rollback на старий код перестає бути безпечним?
> 5. Що відбувається з RabbitMQ unacked повідомленнями, outbox і таймерами 15 хв / 24 год при recreate та автоматичному rollback?
> '@
> Add-Content -Path $p -Value $body -Encoding utf8
> Get-Item $p | Select-Object FullName,Length````
>
> </details>
</details>

Додав останню частину до [документа ЛР4](./corporate-software-systems-lessons/result/yehoian-valentyn/lab-04-production-adr-deployment-yehoian.md).

У документі є схема сповіщень про deploy/rollback усіх модулів і щотижневого звіту для Олега; вона використовує окремий GitHub Actions observer, а GitHub logs, deployment records та step summary лишаються fallback без залежності від Notifications чи пошти. Також додав журнал рішень, зведені припущення й відкриті питання, самоперевірку за критеріями ЛР4 та п’ять контрольних питань без відповідей.

> **1.** Build ставить залежності й збирає пакет. Runtime містить лише готовий venv, без компіляторів і тестів, від непривілейованого користувача. Розмір \~120-220 МБ (припущення).
>
> **2.** `/health` показує лише, що процес живий, тому БД не перевіряє. `/ready` перевіряє БД, міграції, RabbitMQ. SMTP/Odoo недоступні: `degraded`, події й outbox зберігаються.
>
> **3.** Тег SHA можна перезаписати, тому deploy іде за digest. Production бере найновіший `staging-deploy-smoke` статус для цього SHA, перевіряє `success` і витягає digest.
>
> **4.** Стара подія бере версію за `event.time`. Retry використовує збережений snapshot. Відкат безпечний на кроках 1-4, на кроці 5 (contract) лише forward-fix.
>
> **5.** Unacked повертаються в RabbitMQ, дублі відсіює `processed_events`. Outbox і таймери 15 хв / 24 год лежать у PostgreSQL від початкового `event.time`, restart їх не скидає. Ризик: SMTP-дубль.

<details><summary>2 previous messages</summary>

> Відповіді загалом узгоджені з проєктом. Є одна важлива нюансировка: на contract-кроці відкат залежить від того, що саме видалено — попередня DB-aware версія може лишитися сумісною, тоді як повернення до V0 вже не гарантується. Зафіксую відповіді й це уточнення в документі.
>
> <details><summary>Ran 3 commands</summary>
>
> - Ran ``@'
> from pathlib import Path
> p=Path(r'result/yehoian-valentyn/lab-04-production-adr-deployment-yehoian.md')
> s=p.read_text(encoding='utf-8-sig')
> s=s.replace('''Contract відновлюється forward-fix, не простим downgrade.''','''Після contract безпечність rollback залежить від видаленого елемента: видалення embedded fallback допускає rollback лише на DB-aware V1/V2, але не гарантує V0; видалення колонок, потрібних попередньому коду, потребує forward-fix або окремого recovery plan, а не автоматичного downgrade.''')
> s=s.replace('''Після видалення embedded fallback повернення на V0 не гарантується; для rollback використовувати останню сумісну V1/V2 image. Contract відновлюється forward-fix, не простим downgrade''','''Після видалення embedded fallback rollback на DB-aware V1/V2 може лишатися безпечним; повернення на V0 не гарантується. Якщо окремий contract крок видалив колонки, потрібні попередній версії, простий rollback небезпечний — потрібен forward-fix/recovery plan''')
> s += '''
>
> ## Відповіді на контрольні питання та рецензія
>
> 1. **Build і runtime.** Відповідь правильна: build встановлює locked залежності й пакує застосунок; runtime отримує готовий venv/пакет і працює non-root без компіляторів та тестів. Діапазон 120–220 MB лишається припущенням до вимірювання фактичного image.
> 2. **Health і readiness.** Правильно: `/health` перевіряє процес, `/ready` — критичні DB, міграції та RabbitMQ. SMTP/Odoo не блокують readiness; degraded стан не зупиняє запис подій/outbox. Уточнення: `/health` може повертати помилку, якщо сам HTTP процес не здатний відповісти, але не через dependency outage.
> 3. **Digest і staging status.** Правильно: тег SHA є адресним індексом і може бути перезаписаний залежно від registry policy; digest фіксує вміст образу. Production перевіряє найновіший за `created_at` `staging-deploy-smoke` status для того самого commit SHA, вимагає `success`, отримує digest із запису й deploy-ить `image@sha256:...`.
> 4. **Expand/contract.** Правильно щодо event-time mapping і snapshot: відкладена подія вибирає версію за початковим `event.time`, retries використовують persisted snapshot. Уточнення щодо rollback: кроки 1–4 additive/backward-compatible лише відносно коду, який читає цю схему; крок 5 не автоматично означає, що будь-який rollback неможливий. Після видалення embedded fallback можна повертатися на сумісні DB-aware версії V1/V2, але не гарантується повернення на V0. Якщо contract видаляє DB поля, потрібні попередньому коду, простий rollback небезпечний і потрібен forward-fix/recovery plan.
> 5. **RabbitMQ, outbox і timers.** Відповідь правильна: unacked delivery redeliver-яться, `processed_events` дедуплікує вже commit-нуті події, outbox лишається в PostgreSQL, а 15-хвилинний резервний і 24-годинний shipment deadline не перезапускаються, бо рахуються від первісного `event.time`. SMTP має фізичний duplicate risk, якщо провайдер прийняв лист, але worker не зберіг підтвердження.
>
> **Результат усного самозахисту:** 4 відповіді правильні; відповідь 4 правильна за основною логікою, але потребувала уточнення щодо сумісної DB-aware версії після contract. Офіційну оцінку не виставлено.
> '''
> p.write_text(s,encoding='utf-8')
> '@ | python -
> rg -n "Відповіді на контрольні|Уточнення щодо rollback|DB-aware V1/V2|Результат усного" result\yehoian-valentyn\lab-04-production-adr-deployment-yehoian.md``
> - Ran `rg -n "Після видалення embedded|Після contract безпечність|Contract відновлюється" result\yehoian-valentyn\lab-04-production-adr-deployment-yehoian.md`
> - Ran `@'
> from pathlib import Path
> p=Path(r'result/yehoian-valentyn/lab-04-production-adr-deployment-yehoian.md')
> s=p.read_text(encoding='utf-8-sig')
> s=s.replace('''Повернення до V0 після видалення fallback не гарантується; rollback тільки на сумісну V1/V2. Contract відновлюється forward-fix, не простим downgrade''','''Після видалення embedded fallback rollback на DB-aware V1/V2 може бути безпечним; повернення на V0 не гарантується. Якщо окремий contract крок видаляє DB поля, потрібні старому коду, простий rollback небезпечний — потрібен forward-fix/recovery plan''')
> p.write_text(s,encoding='utf-8')
> '@ | python -
> rg -n "Contract старого коду" result\yehoian-valentyn\lab-04-production-adr-deployment-yehoian.md`
>
> </details>
</details>

Відповіді зафіксував у [документі ЛР4](./corporate-software-systems-lessons/result/yehoian-valentyn/lab-04-production-adr-deployment-yehoian.md) разом із короткою рецензією.

Перші три відповіді та п’ята узгоджені з проєктом. У четвертій уточнив межу відкату: після видалення embedded fallback може бути безпечним відкат на сумісну DB-aware версію V1/V2, але не обов’язково на V0. Якщо окремий contract-крок видалить поля БД, потрібні старому коду, автоматичний відкат небезпечний. Офіційну оцінку не виставляв.
