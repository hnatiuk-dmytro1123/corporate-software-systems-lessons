# Лабораторна робота 4 — Billing

> Проєктний документ ЛР4 для модуля Billing. Артефакти проєктуються на папері: образи не збираються, сервіси не запускаються.

Студент: Голубєв Богдан Володимирович, група М-26. Дата: 2026-11-28. ШІ-асистент: Codex, GPT-6. 
Модуль: Billing.

## Вихідні дані й рішення з попередніх робіт

- Billing — окремий модуль системи «КавоХаб»; він володіє рахунками, платежами, allocation і дебіторською заборгованістю. Odoo лишається системою бухгалтерських проведень (README, §§2.3–2.5; ЛР2).
- Billing публікує та споживає події через RabbitMQ (`kavohub.events`), зберігає inbox/outbox і має адаптер до Odoo. Billing має переживати тимчасову недоступність Odoo через довговічну чергу повторів, а не втрачати локальну операцію (ЛР3).
- Середовище local використовує Docker Compose з профілями; ноутбук має 16 ГБ RAM, мінімальна конфігурація — 8 ГБ. Staging — одна VM з Docker і SSH-доступом (ЛР4, §5).
- Для production прийнято проєктувати одну хмарну VM у ЄС із 4 vCPU / 8 ГБ RAM; $30–50/міс — попередня оцінка студента лише для планування, не підтверджена комерційною пропозицією провайдера.
- У компанії немає окремої команди DevOps. Олег Савчук працює два дні на тиждень, нічних чергувань немає; автоматизація розгортання й швидкого відкату є важливою експлуатаційною вимогою (ЛР4, §5.1).

## Середовища й розгортання

### ADR-04-01 — Середовище production

| Поле | Значення |
|---|---|
| Статус | Прийнято як проєктне рішення ЛР4; конкретного провайдера й тариф ще не обрано |
| Контекст | Менеджери працюють із телефонів з різних місць; офісний сервер має обмежене вільне місце, живлення та один інтернет-канал. Доставка того ж дня робить тривалий простій дорогим; у листопаді–грудні навантаження зростає. Окремого DevOps немає, а бюджет на хмару — до 100 USD/міс за обґрунтованої потреби (ЛР4, §5.1). |
| Рішення | Розміщувати production системи «КавоХаб» на одній хмарній VM у ЄС, орієнтир — 4 vCPU / 8 ГБ RAM та $30–50/міс за саму VM. Запускати сервіси Docker Compose. Застосунок, PostgreSQL, RabbitMQ і Keycloak на цій VM є початковою одновузловою схемою. Odoo залишається в хмарі партнера та доступна Billing через HTTPS/API. |
| Розгортання | Використовувати ту саму базову Compose-модель та імена сервісів, що й на staging, але окрему production-конфігурацію. GitHub Actions запускає `deploy.sh` через SSH; production ідентифікує образ повним OCI digest, проходить міграцію, перевірку `/ready` і smoke-перевірки. При невдалій перевірці сценарій повертає попередній digest. SHA-тег — лише зручне посилання для пошуку, не deploy reference. Production не збирає образ на сервері й не використовує `latest`. |
| Розглянуті альтернативи | **Офісний сервер:** немає щомісячної плати за VM, але живлення, один провайдер і доступ до офісної мережі створюють ризик недоступності для віддалених менеджерів. **Хмарний PaaS/керовані БД:** можуть зменшити ручне обслуговування, але вимагають окремого порівняння вартості й сумісності з бюджетом до $100/міс. **Гібрид:** додає мережеві та експлуатаційні залежності для команди без DevOps. |
| Наслідки й обмеження | Compose та одна VM простіші для підтримки й наближені до staging, але вся production-система має спільну точку відмови. Це не HA-рішення: відмова VM зупиняє модулі, локальну БД і брокер. Потрібні зовнішні резервні копії, перевірка відновлення, обмеження доступу, моніторинг диска/пам’яті та runbook. Кошторис має додатково врахувати резервні копії, сховище, мережеві послуги й податки. |
| Відкат і дані | Відкат образу не скасовує видані рахунки й проведення в Odoo. Міграції мають бути сумісними зі старою версією коду; незворотні зміни схеми — лише після expand/contract. Odoo-синхронізація повторюється з довговічної черги та перед повторним записом виконує reconciliation. |
| Відкриті питання | Обрати провайдера/регіон і підтвердити повну місячну вартість; погодити RPO/RTO та політику/місце резервних копій; визначити домен і TLS; встановити реальні ліміти CPU/RAM/диска; перевірити приватність репозиторію та можливості GitHub Free для production secrets/approval; підтвердити, чи все production-середовище (а не лише Billing) працюватиме на цій VM. |

### C4 Deployment — local

```mermaid
flowchart TB
  subgraph LOCAL["Довіра: ноутбук розробника / local"]
    DEV["Розробник"]
    subgraph COMPOSE_LOCAL["Docker Compose · профілі core, mocks, auth, app"]
      RP_L["Reverse proxy / локальний вхід\nHTTPS або localhost"]
      KC_L["Keycloak\nOIDC · 8080"]
      subgraph APP_L["Контейнери застосунку · внутрішня мережа"]
        CRM_L["CRM"]
        ORD_L["Orders"]
        INV_L["Inventory"]
        BIL_L["Billing\nHTTP 8104 · health/ready"]
        NTF_L["Notifications / Reporting"]
      end
      PG_L[("PostgreSQL 17+\n5432 · схема billing окремо")]
      MQ_L[("RabbitMQ\nAMQP 5672 · kavohub.events")]
      ODOO_M["Odoo mock\n8069"]
      PAY_M["Payment provider mock\nWireMock"]
      MAIL_M["Mailpit\nSMTP 1025 · UI 8025"]
    end
    DEV --> RP_L
    RP_L --> BIL_L
    BIL_L --> PG_L
    BIL_L <--> MQ_L
    BIL_L -. "HTTPS/API через mock" .-> ODOO_M
    BIL_L -. "webhook mock" .-> PAY_M
    KC_L -. "OIDC" .-> BIL_L
    CRM_L <--> MQ_L
    ORD_L <--> MQ_L
    INV_L <--> MQ_L
    NTF_L <--> MQ_L
  end
```

**Примітки local.** Порти наведені за README §2.8. `billing` використовує окрему схему або окрему БД і окремого користувача; доступ до схем інших модулів заборонено. Контейнер міграцій буде описано на етапі 2. Odoo й платіжний провайдер показані як локальні заглушки; назви й точний склад профілів треба звірити зі спільним Compose-проєктом.

### C4 Deployment — staging

```mermaid
flowchart TB
  subgraph STAGING["Межа довіри: staging у хмарі / тестове середовище"]
    QA["Команда / бізнес-користувачі"]
    GHA_S["GitHub Actions\nдеплой після CI"]
    subgraph VM_S["Одна staging VM · Docker Engine · Docker Compose"]
      FW_S["Firewall\nHTTPS ingress · SSH лише адміністратор/CI"]
      RP_S["Reverse proxy\nTLS termination"]
      KC_S["Keycloak\nOIDC"]
      subgraph APP_S["Мережа застосунків · не публічна"]
        CRM_S["CRM"]
        ORD_S["Orders"]
        INV_S["Inventory"]
        BIL_S["Billing\nвнутрішній 8104"]
        NTF_S["Notifications / Reporting"]
      end
      PG_S[("PostgreSQL 17+\nсхеми модулів ізольовані")]
      MQ_S[("RabbitMQ\nkavohub.events")]
      MOCK_S["Тестові інтеграційні endpoints\nза потреби"]
      FW_S --> RP_S
      RP_S --> CRM_S
      RP_S --> ORD_S
      RP_S --> INV_S
      RP_S --> BIL_S
      RP_S --> NTF_S
      BIL_S --> PG_S
      BIL_S <--> MQ_S
      BIL_S -. "mock або погоджений тестовий endpoint" .-> MOCK_S
      KC_S -. "OIDC" .-> BIL_S
      CRM_S <--> MQ_S
      ORD_S <--> MQ_S
      INV_S <--> MQ_S
      NTF_S <--> MQ_S
    end
    ODOO_P["Odoo партнера\nокремий зовнішній сервіс"]
    QA --> FW_S
    GHA_S -- "SSH: deploy.sh · SHA образу" --> FW_S
    BIL_S -. "HTTPS/API; лише якщо тестовий доступ погоджено" .-> ODOO_P
  end
```

**Примітки staging.** Відомий факт — одна VM з Docker і SSH-ключем. Діаграма припускає інтеграційне середовище з усіма модулями, PostgreSQL, RabbitMQ та Keycloak; це треба погодити зі спільною командою. Staging і production мають різні адреси, дані, секрети й ізольовані мережі. Напрямок інтеграції з Odoo лишається умовним до підтвердження тестового доступу партнером.

### C4 Deployment — production

```mermaid
flowchart TB
  subgraph INTERNET["Недовірена мережа / Internet"]
    USERS["Менеджери й бухгалтери\nбраузер / телефон"]
    GHA_P["GitHub Actions\nworkflow deploy · образ за SHA"]
  end
  subgraph CLOUD["Межа довіри: хмарний VPC / регіон ЄС"]
    FW_P["Firewall / security group\n443 публічний; SSH обмежений"]
    subgraph VM_P["Одна production VM · Docker Engine · Docker Compose"]
      RP_P["Reverse proxy\nTLS termination · HTTPS"]
      KC_P["Keycloak\nOIDC · внутрішній сервіс"]
      subgraph APP_P["Приватна Compose-мережа застосунків"]
        CRM_P["CRM"]
        ORD_P["Orders"]
        INV_P["Inventory"]
        BIL_P["Billing\nвнутрішній 8104"]
        NTF_P["Notifications / Reporting"]
      end
      PG_P[("PostgreSQL 17+\nсхеми ізольовані, окремий svc-billing")]
      MQ_P[("RabbitMQ\nkavohub.events · приватний")]
      BK_P["Зашифровані резервні копії\nпоза VM / окреме сховище"]
      FW_P --> RP_P
      RP_P --> CRM_P
      RP_P --> ORD_P
      RP_P --> INV_P
      RP_P --> BIL_P
      RP_P --> NTF_P
      BIL_P --> PG_P
      BIL_P <--> MQ_P
      KC_P -. "OIDC" .-> BIL_P
      CRM_P <--> MQ_P
      ORD_P <--> MQ_P
      INV_P <--> MQ_P
      NTF_P <--> MQ_P
      PG_P -. "backup job" .-> BK_P
    end
    ODOO_C["Odoo Community\nхмара партнера"]
    RP_P -. "HTTPS тільки від Billing adapter" .-> ODOO_C
  end
  USERS --> FW_P
  GHA_P -- "SSH-ключ · deploy.sh · pull образу з GHCR" --> FW_P
```

**Примітки production.** Публічним є лише HTTPS-вхід. PostgreSQL, RabbitMQ і порти модулів не публікуються в Internet; адміністративний SSH обмежується довіреними джерелами/ключами. На VM показано весь модульний ландшафт як робоче припущення, оскільки Billing залежить від сусідніх сервісів і спільного брокера. Odoo розташована поза мережею КавоХаб у партнера. Резервне сховище має бути поза VM, щоб відмова хоста не знищила одночасно робочі дані й копію.

### Рішення й припущення етапу 1

1. **Обрано:** production на окремій хмарній VM у ЄС, відмінній від staging; одна Compose-модель і той самий шлях деплою через SSH.
2. **Не заявляємо HA:** це одновузловий варіант із цільовим зменшенням простою через автоматизацію й відновлення. Потрібно буде погодити прийнятний RPO/RTO.
3. **Ціна — оцінка:** $30–50/міс стосується попередньої оцінки VM. Повну вартість із диском, зовнішніми резервними копіями, трафіком і податками слід перевірити для конкретного провайдера.
4. **Потрібне підтвердження:** GitHub Free і приватність репозиторію впливають на можливість налаштувати production secrets та обов’язкове ручне схвалення через GitHub Environments. Workflow не повинен покладатися на недоступний для поточного плану захист.
5. **Наступний крок на момент погодження етапу 1:** перейти до образу Billing, `/health` і `/ready`, 12-factor конфігурації та Compose-сервісу/міграцій; артефакти наведені в розділі «Етап 2» нижче.

## Журнал проєктних рішень

| ID | Рішення | Підстава | Статус |
|---|---|---|---|
| ADR-04-01 | Одновузловий production у хмарі ЄС; Docker Compose; деплой через GitHub Actions → SSH → `deploy.sh` | Віддалений доступ користувачів, обмеження офісної інфраструктури, мала операційна команда; бюджет до $100/міс | Прийнято як проєктна основа; provider, backup і RPO/RTO відкриті |

## Відкриті питання

- Який провайдер і точний регіон ЄС дадуть потрібну доступність та повну вартість у межах бюджету?
- Які RPO/RTO бізнес вважає прийнятними для рахунків, платежів, PostgreSQL і черги RabbitMQ?
- Де зберігатимуться зашифровані копії та хто перевірятиме відновлення?
- Чи буде GitHub-репозиторій приватним на Free plan, і який механізм production approval/secrets доступний для цього плану?
- Чи запускаємо Keycloak, PostgreSQL, RabbitMQ і всі модулі на одній VM production, чи деякі з них мають окреме розміщення?
- Чи надасть партнер окремий staging endpoint/облікові дані для Odoo?

## Етап 2. Образ, health/ready, конфігурація й Compose

### Робоче припущення про стек

У наданому результаті ЛР1 не зафіксований ADR зі стеком, а ЛР2–ЛР3 не встановлюють мову реалізації. Щоб підготувати конкретні артефакти, нижче використано **попереднє припущення: Python 3.12, FastAPI, SQLAlchemy 2, Alembic, psycopg 3 і клієнт RabbitMQ**. Це пропозиція для ЛР4, а не твердження, що стек уже обрано в ЛР1. Перед реалізацією слід або підтвердити її окремим ADR, або замінити команди та образ на стек із наявного ADR.

Усі фрагменти — проєктні приклади, їх не запускаємо в межах ЛР4. Фіксована версія базового образу нижче доповнюється перевіреним digest у репозиторії; `<approved-digest>` — заповнювач.

### М1 — образ Billing

```dockerfile
# Етап build: залежності встановлюються окремо від коду, щоб краще кешувати шар.
FROM python:3.12-slim-bookworm@sha256:<approved-digest> AS build
ENV PIP_DISABLE_PIP_VERSION_CHECK=1 \
    PIP_NO_CACHE_DIR=1 \
    PYTHONDONTWRITEBYTECODE=1
WORKDIR /build
COPY requirements.lock ./
RUN python -m venv /opt/venv \
 && /opt/venv/bin/pip install --requirement requirements.lock
COPY app ./app
COPY migrations ./migrations
COPY alembic.ini ./
RUN /opt/venv/bin/python -m compileall -q app

# Етап runtime: без SDK/компілятора; той самий базовий образ, окремий непривілейований користувач.
FROM python:3.12-slim-bookworm@sha256:<approved-digest> AS runtime
ENV PATH="/opt/venv/bin:$PATH" \
    PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PORT=8104
RUN groupadd --system app \
 && useradd --system --gid app --home-dir /app --create-home app
WORKDIR /app
COPY --from=build --chown=app:app /opt/venv /opt/venv
COPY --from=build --chown=app:app /build/app ./app
COPY --from=build --chown=app:app /build/migrations ./migrations
COPY --from=build --chown=app:app /build/alembic.ini ./alembic.ini
USER app
EXPOSE 8104
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8104"]
```

| Складова | Навіщо |
|---|---|
| `build` stage і `requirements.lock` | Встановлюють зафіксовані залежності; зміни application-коду не мають інвалідовувати шар залежностей. У разі залежностей, що потребують компіляції, компілятор лишається лише в build-stage. |
| Той самий Python base image з digest | Фіксує runtime та усуває дрейф тегу між етапами. Digest оновлюється контрольовано разом із security review. |
| `runtime` stage | Містить інтерпретатор, venv і код застосунку, без вихідних build-інструментів. |
| Окремий користувач `app` | Процес не має root-доступу всередині контейнера. |
| `EXPOSE 8104` і `CMD` | Документують порт модуля за README §2.8 та запускають API; робочі процеси RabbitMQ можуть бути окремими процесами/сервісами за майбутнім архітектурним рішенням. |
| Змінні Python/Pip | Не зберігають кеш pip у шарах, не створюють `.pyc` і спрямовують логи в stdout/stderr. |

**`.dockerignore`** — не додає до build context git-історію, локальні залежності, середовища, результати тестів і секрети:

```dockerignore
.git/
.github/
.venv/
venv/
__pycache__/
*.py[cod]
.pytest_cache/
.mypy_cache/
.ruff_cache/
htmlcov/
coverage.xml
tests/
secrets/
.env
.env.*
!.env.example
*.pem
*.key
```

**Очікуваний розмір:** орієнтовно 150–250 MB розгорнутого образу (приблизно 60–120 MB для передачі в реєстр) для FastAPI із драйвером БД та клієнтом RabbitMQ; це груба оцінка, а не вимір. Розмір зменшується slim-основою, multi-stage збіркою, відсутністю компіляторів і кешів, а також невключенням тестів/`.venv`/`.git`. Остаточну оцінку слід перерахувати після вибору точних залежностей.

### М2 — `/health` і `/ready`

`/health` — liveness: відповідає, якщо процес API працює. `/ready` — чи можна зараз направляти запити та обробляти події Billing. Перевірки мають бути bounded і без побічних ефектів.

| Перевірка | `/health` | `/ready` | Тайм-аут / відповідь | Обґрунтування |
|---|---:|---:|---|---|
| Процес HTTP/API | Так | Так | `/health`: 200, ціль <500 мс | Не перевіряє залежності, щоб збій БД не виглядав як аварія процесу. |
| PostgreSQL: короткий `SELECT 1` | Ні | Так | до 500 мс; недоступність → 503 | БД потрібна для ідемпотентності, inbox/outbox та атомарних змін рахунків і оплат. |
| Схема БД відповідає коду | Ні | Так | локальне читання версії міграції, без запуску DDL; невідповідність → 503 | Міграцію виконує окремий одноразовий контейнер до оновлення Billing. |
| RabbitMQ connection/channel готові | Ні | Так | до 500 мс за локальним станом з’єднання/короткою перевіркою; немає з’єднання → 503 | Billing має споживати та публікувати події. Повідомлення залишаються durable; `/ready` повертається до 200 після відновлення з’єднання. |
| Odoo API | Ні | Ні | Не викликається під час healthcheck | Odoo — зовнішня залежність; синхронізація зберігається як довговічна задача і повторюється після відновлення. Її збій не блокує роботу Billing. |
| Платіжний провайдер/webhook | Ні | Ні | Не перевіряється активним запитом | Зовнішній майбутній стик; локальна обробка збережених платежів не повинна залежати від доступності провайдера. |

Для `/ready` загальний бюджет перевірки — до 1,5 с; перевищення повертає 503, не зависаючи. Compose healthcheck опитує лише `/health`. `/ready` сам по собі не впливає на маршрутизацію: звичайні Nginx/Caddy у цій схемі не виконують активний readiness probe. Під час розгортання його окремо опитує `deploy.sh` до 60 секунд; тайм-аут або 503 означає невдалий реліз і запускає rollback. Після розгортання smoke-перевірка також запитує `/ready`. Liveness не повинен спричиняти перезапуск лише через тимчасовий збій Odoo, БД або брокера.

### М3 — 12-factor конфігурація

| Змінна | Призначення | Приклад local | Staging/production | Секрет? |
|---|---|---|---|---|
| `APP_ENV` | Назва середовища | `local` | Встановлює deployment config | Ні |
| `SERVICE_NAME` | Ім’я сервісу в логах/метриках | `billing` | Фіксоване `billing` | Ні |
| `HOST` | Bind-адреса API у контейнері | `0.0.0.0` | `0.0.0.0` | Ні |
| `PORT` | Порт HTTP | `8104` | `8104` | Ні |
| `DATABASE_URL_FILE` | Шлях до secret-файлу з PostgreSQL URL; окрема схема/роль Billing | `/run/secrets/billing_database_url` | Compose secret монтує захищений файл хоста лише в потрібний сервіс; різні креденшали для середовищ | Шлях — ні; вміст файлу — так |
| `RABBITMQ_URL_FILE` | Шлях до secret-файлу з AMQP URL | `/run/secrets/billing_rabbitmq_url` | Compose secret; management UI не відкривається назовні | Шлях — ні; вміст файлу — так |
| `ODOO_URL` | HTTPS endpoint партнера | `http://odoo:8069` (mock) | URL staging/prod від партнера | Ні |
| `ODOO_API_KEY_FILE` | Шлях до файлу API-ключа адаптера Odoo | `/run/secrets/billing_odoo_api_key` | Compose secret; ротація через заміну файлу та контрольований restart | Шлях — ні; вміст файлу — так |
| `KEYCLOAK_ISSUER` | Очікуваний OIDC issuer/realm | `http://keycloak:8080/realms/kavohub` | HTTPS issuer відповідного середовища | Ні |
| `KEYCLOAK_AUDIENCE` | Очікувана аудиторія вхідного JWT користувача/сервісу | `kavohub-billing` | Налаштовується для середовища | Ні |
| `KEYCLOAK_TOKEN_URL` | Token endpoint realm для Billing service-account flow до Orders | `http://keycloak:8080/realms/kavohub/protocol/openid-connect/token` | HTTPS endpoint відповідного Keycloak | Ні |
| `BILLING_ORDERS_CLIENT_ID` | Client ID сервісного клієнта Billing → Orders | `billing-orders-svc` | Окремий confidential client/service account у realm | Ні |
| `BILLING_ORDERS_CLIENT_SECRET_FILE` | Шлях до секрету client credentials | `/run/secrets/billing_orders_client_secret` | Compose secret, доступний лише контейнеру Billing | Шлях — ні; вміст — так |
| `BILLING_ORDERS_SCOPE` | Мінімальна роль/permission для читання snapshot | `orders.billing-snapshot.read` | Надає лише виклик дозволеного Orders endpoint | Ні |
| `BILLING_INVOICE_NUMBER_FORMAT` | Формат номерів для нових issued рахунків | `legacy` до cutover | `inv_v2` після контрольованого cutover; після першого нового номера не перемикати назад | Ні |
| `LOG_LEVEL` | Рівень структурованих логів | `DEBUG` | `INFO` за замовчуванням | Ні |
| `DB_POOL_SIZE` | Верхня межа пулу підключень | `5` | Налаштовується за ресурсами VM і загальним бюджетом PostgreSQL | Ні |
| `ODOO_CONNECT_TIMEOUT_SECONDS` | Connect timeout адаптера | `2` | Початкове значення `2`; змінне для середовища | Ні |
| `ODOO_CREATE_READ_TIMEOUT_SECONDS` | Read timeout створення рахунку в Odoo | `15` | Початкове значення `15`; timeout веде до reconciliation, не до сліпого повтору | Ні |
| `ODOO_POST_READ_TIMEOUT_SECONDS` | Read timeout проведення рахунку в Odoo | `20` | Початкове значення `20`; timeout веде до reconciliation | Ні |

Приклади — шляхи без реальних секретів. Застосунок має підтримувати `_FILE`-змінні: читати значення з файлу при запуску та не логувати його. Це дає змогу передавати пароль/ключ як Compose secret, а не як змінну середовища. Секрети не потрапляють у Git, Dockerfile, build args, образ або логи. На staging/production файли лежать на хості з обмеженими правами; резервний доступ документується в runbook етапу 4. Docker Compose монтує secrets у `/run/secrets/<secret_name>` і надає їх лише сервісам, яким вони потрібні ([Docker Compose secrets](https://docs.docker.com/compose/how-tos/use-secrets/)).

Для спільного Compose `.env.example` задає шляхи `BILLING_*_FILE`, а Compose монтує секрети й передає шлях під змінною `*_FILE`. Це уникає конфлікту між кількома сервісами в одному кореневому `.env` і не розкриває значення секрету у змінних контейнера.

#### Service account Billing → Orders у Keycloak

Для виклику `GET /internal/orders/{orderId}/billing-snapshot` Billing отримує access token за OAuth2 Client Credentials від окремого confidential client `billing-orders-svc` у realm `kavohub`. У Keycloak вмикається service account; йому призначається лише роль/permission `orders.billing-snapshot.read`, а токен має audience `orders-api`. Команда Orders має підтвердити назву й перевірку цієї ролі та маршруту; обліковому запису не надаються права зміни/створення замовлень, доступ до інших API або realm administration.

Client secret зберігається окремим файлом-хостовим секретом, локально — у виключеному з Git каталозі `secrets/`, на staging/production — у файлі з обмеженим доступом на сервері та монтується лише в Billing як `/run/secrets/billing_orders_client_secret`. У GitHub Actions цей секрет не передається: токен запитує сам Billing у Keycloak через TLS. Клієнт кешує access token у пам’яті до моменту незадовго до `exp`, не записує його в БД/логи; після 401 оновлює його один раз. Секрет Odoo, SSH-ключі та Keycloak client secret — окремі креденшали з незалежною ротацією.

```dotenv
# .env.example — тільки локальні приклади, без справжніх секретів
APP_ENV=local
SERVICE_NAME=billing
HOST=0.0.0.0
PORT=8104
BILLING_IMAGE_REF=kavohub-billing:local # тільки для local override; staging/production задають ghcr.io/...@sha256:<digest>
BILLING_DATABASE_URL_FILE=./secrets/billing_database_url.txt
BILLING_RABBITMQ_URL_FILE=./secrets/billing_rabbitmq_url.txt
ODOO_URL=http://odoo:8069
BILLING_ODOO_API_KEY_FILE=./secrets/billing_odoo_api_key.txt
KEYCLOAK_ISSUER=http://keycloak:8080/realms/kavohub
KEYCLOAK_AUDIENCE=kavohub-billing
KEYCLOAK_TOKEN_URL=http://keycloak:8080/realms/kavohub/protocol/openid-connect/token
BILLING_ORDERS_CLIENT_ID=billing-orders-svc
BILLING_ORDERS_CLIENT_SECRET_FILE=./secrets/billing_orders_client_secret.txt
BILLING_ORDERS_SCOPE=orders.billing-snapshot.read
BILLING_INVOICE_NUMBER_FORMAT=legacy
LOG_LEVEL=DEBUG
DB_POOL_SIZE=5
ODOO_CONNECT_TIMEOUT_SECONDS=2
ODOO_CREATE_READ_TIMEOUT_SECONDS=15
ODOO_POST_READ_TIMEOUT_SECONDS=20
```

### М4 — Compose-фрагмент Billing

Це production-safe фрагмент сервісів модуля для спільного Compose. `postgres`, `rabbitmq`, `keycloak`, `reverse-proxy` та Odoo mock визначаються/під’єднуються окремо на системному рівні. `BILLING_IMAGE_REF` для staging і production обов’язково містить повний digest (`ghcr.io/<org>/kavohub-billing@sha256:…`), а не тег SHA. SHA-тег може слугувати lookup alias, але не є джерелом deploy; у GitHub release manifest і `/opt/kavohub/billing.env` зберігається точний digest. Локальна збірка задається окремим `compose.local.yaml` override з `build` та локальним image name.

```yaml
services:
  billing-migrate:
    image: ${BILLING_IMAGE_REF:?set BILLING_IMAGE_REF to an image digest}
    command: ["alembic", "upgrade", "head"]
    env_file: [.env]
    environment:
      SERVICE_NAME: billing-migrate
      DATABASE_URL_FILE: /run/secrets/billing_database_url
    secrets: [billing_database_url]
    depends_on:
      postgres:
        condition: service_healthy
    networks: [backend]
    restart: "no"
    profiles: [app]

  billing:
    image: ${BILLING_IMAGE_REF:?set BILLING_IMAGE_REF to an image digest}
    env_file: [.env]
    environment:
      APP_ENV: ${APP_ENV:-local}
      SERVICE_NAME: billing
      HOST: 0.0.0.0
      PORT: "8104"
      DATABASE_URL_FILE: /run/secrets/billing_database_url
      RABBITMQ_URL_FILE: /run/secrets/billing_rabbitmq_url
      ODOO_URL: ${ODOO_URL}
      ODOO_API_KEY_FILE: /run/secrets/billing_odoo_api_key
      KEYCLOAK_TOKEN_URL: ${KEYCLOAK_TOKEN_URL}
      KEYCLOAK_ISSUER: ${KEYCLOAK_ISSUER}
      KEYCLOAK_AUDIENCE: ${KEYCLOAK_AUDIENCE:-kavohub-billing}
      BILLING_ORDERS_CLIENT_ID: ${BILLING_ORDERS_CLIENT_ID}
      BILLING_ORDERS_CLIENT_SECRET_FILE: /run/secrets/billing_orders_client_secret
      BILLING_ORDERS_SCOPE: ${BILLING_ORDERS_SCOPE}
      BILLING_INVOICE_NUMBER_FORMAT: ${BILLING_INVOICE_NUMBER_FORMAT:-legacy}
      LOG_LEVEL: ${LOG_LEVEL:-INFO}
    expose: ["8104"]
    depends_on:
      billing-migrate:
        condition: service_completed_successfully
      rabbitmq:
        condition: service_healthy
    healthcheck:
      test:
        - CMD
        - python
        - -c
        - "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8104/health', timeout=1)"
      interval: 10s
      timeout: 2s
      retries: 3
      start_period: 20s
    restart: unless-stopped
    read_only: true
    tmpfs: [/tmp]
    secrets: [billing_database_url, billing_rabbitmq_url, billing_odoo_api_key, billing_orders_client_secret]
    cap_drop: [ALL]
    security_opt: [no-new-privileges:true]
    networks: [backend]
    profiles: [app]

secrets:
  billing_database_url:
    file: ${BILLING_DATABASE_URL_FILE}
  billing_rabbitmq_url:
    file: ${BILLING_RABBITMQ_URL_FILE}
  billing_odoo_api_key:
    file: ${BILLING_ODOO_API_KEY_FILE}
  billing_orders_client_secret:
    file: ${BILLING_ORDERS_CLIENT_SECRET_FILE}

networks:
  backend:
    name: kavohub-backend
```

**Пояснення фрагмента:** міграція — окремий одноразовий контейнер; ненульовий код зупиняє rollout при помилці. Billing стартує після успішної міграції та готовності RabbitMQ. Compose чекає `service_healthy` для залежностей і `service_completed_successfully` для migration job ([порядок запуску Docker Compose](https://docs.docker.com/compose/how-tos/startup-order)). Порт 8104 не публікується напряму на хост; reverse proxy спрямовує трафік до внутрішнього сервісу. `read_only`, `tmpfs`, `cap_drop` і `no-new-privileges` зменшують права контейнера; логи йдуть у stdout/stderr. У local override можна дозволити `ports: ["8104:8104"]` лише для доступу з ноутбука. Спільна БД використовує окрему роль `billing_svc` і схему `billing`; паролі не задаються константами.

Локальний override додає `build: ../services/billing` і `image: kavohub-billing:local` до `billing` та `billing-migrate`. Staging/production overrides не містять `build`; deployment script передає Compose повний `BILLING_IMAGE_REF=ghcr.io/<org>/kavohub-billing@sha256:<digest>`. Так не виникає ситуації, коли YAML ніби очікує digest, а CI фактично передає змінний тег.

Compose healthcheck вище навмисно перевіряє тільки `/health` і визначає liveness контейнера. `/ready` викликає deployment script з хоста під час rollout та smoke test після нього; reverse proxy не вважається readiness-aware. Якщо з’являться кілька реплік або балансувальник, readiness треба буде інтегрувати з механізмом, який реально вилучає неготову репліку з маршрутизації.

**Узгодження із системним Compose:** запропоновані ім’я сервісу `billing`, мережа `kavohub-backend`, внутрішній порт `8104`, профіль `app`, роль БД `billing_svc`, схема `billing` і залежності `postgres`/`rabbitmq`. Це пропозиція до погодження з іншими командами, не вже підтверджена домовленість.

### Підсумок етапу 2

- Підготовлено та прийнято як проєктну чернетку артефакти М1–М4 із поясненням складових; readiness перевіряється окремим deploy gate.
- Стек Python/FastAPI лишається явним робочим припущенням, оскільки ADR стека в наданому результаті ЛР1 не знайдено.
- Далі в документі наведено етап 3: CI/CD, права/секрети, незмінний артефакт за SHA, просування до staging, production-дію та rollback.

## Етап 3. CI/CD, стратегія релізу й відкат

### М5 — Конвеєр CI/CD Billing

#### Тригери й потік артефакту

- **Pull request:** запускати перевірки при зміні `services/billing/**`, `contracts/**`, `ops/**`, `Makefile`, `.github/workflows/billing-*.yml` або Dockerfile/lock-файлу Billing. Секрети й права на публікацію образу в PR не надавати.
- **Push у `main`:** повторити обов’язкові перевірки; лише після успіху побудувати production image, просканувати й опублікувати його в GHCR.
- **Після публікації:** автоматично розгорнути цей образ у staging і виконати smoke-перевірки.
- **Production:** ручна кнопка `workflow_dispatch` на `main` приймає `image_sha` та бажаний runtime config (`BILLING_INVOICE_NUMBER_FORMAT`). Workflow перевіряє SHA/digest і успішний staging deployment, після чого по SSH викликає `deploy.sh`; для config-only cutover `image_sha` може збігатися з поточним образом і digest не змінюється. GitHub запускає `workflow_dispatch` з Actions UI для workflow, наявного в default branch; користувачеві потрібен write-доступ до репозиторію ([документація GitHub](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/manually-run-a-workflow)).
- **Concurrency:** окрема група `billing-production` із `cancel-in-progress: false`; другий production deploy чекає завершення першого, щоб не перервати міграцію чи відкат.

#### Схема

```mermaid
flowchart LR
  PR["Pull request\nтільки зміни Billing / contracts"] --> V["Lint + unit tests\ncontract checks"]
  V --> BPR["Build check + image scan\nбез push і production secrets"]
  BPR -->|"усі gates зелені"| M["Merge у main"]
  M --> CI["Lint + tests + contract checks"]
  CI --> BUILD["Build image один раз\nSHA tag як alias + content digest"]
  BUILD --> SCAN["Scan image\nCRITICAL/HIGH gate"]
  SCAN --> PUB["Push GHCR\nimage за digest"]
  PUB --> STG["Deploy staging\nexpand migration → start"]
  STG --> STGCHK["/health + deploy-script /ready\nread-only smoke"]
  STGCHK -->|"pass"| APPROVE["Production кнопка\nworkflow_dispatch: image_sha + config"]
  STGCHK -->|"fail"| RBS["Auto rollback staging\nworkflow fail; prod заблокований"]
  APPROVE --> PRODCHK["Перевірити SHA і успішний staging"]
  PRODCHK --> PROD["Deploy production\nтой самий digest"]
  PROD --> PCHK["/ready + smoke"]
  PCHK -->|"pass"| DONE["Release record\nSHA, digest, хто, час"]
  PCHK -->|"fail"| RBP["Auto rollback production\nprevious digest + safe config"]
```

#### Етапи, гейти й артефакти

| Етап | Тригер | Перевірка / дія | Гейт | Артефакт | Орієнтовний час |
|---|---|---|---|---|---:|
| Lint + unit tests | PR і `main`, за відповідними paths | `make -C services/billing lint test` | Будь-яка помилка чи flaky test — повторний запуск лише після розбору причини; merge заблокований | Логи та звіт тестів | 2–4 хв |
| Contract checks | PR і `main` | OpenAPI/AsyncAPI lint; `make -C services/billing contract-check`; backward compatibility проти базової гілки | Невалідний контракт або непогоджена breaking change | Звіт контрактів | 1–2 хв |
| Integration checks | PR і `main` | Billing з PostgreSQL/RabbitMQ та Odoo mock; inbox/outbox/idempotency; тестові дані лише в CI | Збій залежності або сценарію | Звіт інтеграційних тестів | 3–6 хв |
| Build + scan | Push у `main` після зелених gates; PR може виконати build check без push | Docker build з lock-файлом; scan образу; зафіксувати SBOM/digest | CRITICAL/HIGH вразливість із доступним виправленням блокує публікацію; виняток — лише з терміном/власником у журналі ризиків | OCI image, scan report, SBOM, source SHA | 3–5 хв |
| Publish | Лише `main` після scan | Push `ghcr.io/<org>/kavohub-billing:<sha>` як зручний alias; отримати та записати content digest | Публікація помилкова або digest не зафіксовано | GHCR image, точний digest і release manifest | 1–2 хв |
| Deploy staging | Після publish | SSH → backup/check → expand migration → restart Billing → `/ready` до 60 с → read-only smoke | Будь-яка помилка; автоматичний rollback staging | Staging deployment record і smoke report | 3–6 хв |
| Deploy/promote production | Ручний `workflow_dispatch`, SHA і runtime config після staging success | Перевірити SHA/digest, staging run і actor; workflow викликає `deploy.sh` по SSH. Для cutover дозволений той самий SHA/digest, змінюється лише config. | Невідповідність SHA, міграція, `/ready` або smoke failure → workflow запускає rollback digest + runtime config | Production release log, image digest і nonsecret config snapshot | 4–7 хв без очікування людини |

Отже, типовий цикл від merge до staging займає приблизно **10–17 хвилин**, а production deployment після ручного запуску — ще **4–7 хвилин**. Очікування людини на кнопку окремо не оцінюється.

**Правило ідентичності артефакту:** тег `:<sha>` і semver-тег — змінні aliases, їх не передавати Compose як production image. Publish job зберігає `source_sha`, `image_digest` і `image_ref=ghcr.io/<org>/kavohub-billing@sha256:<digest>` у release manifest. `workflow_dispatch` приймає `image_sha`; workflow знаходить digest і перевіряє staging result. Разом із digest він передає до `deploy.sh` дозволений nonsecret runtime config і зберігає release state `(digest, config)`. У deploy можуть бути однакові current/previous digest, якщо попередній реліз був config-only cutover. Deployment відхиляє reference без `@sha256:`.

#### Права та секрети

- PR job: `contents: read`; без `packages: write`, SSH-ключів і production secrets. Не використовувати `pull_request_target` для неперевіреного коду.
- Publish job: мінімальні permissions `contents: read`, `packages: write`; короткоживучий `GITHUB_TOKEN` для GHCR, без PAT із широким `repo` scope. GitHub документує ці permissions і рекомендує `GITHUB_TOKEN` для публікації package із workflow-репозиторію ([permissions](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax), [GHCR з Actions](https://docs.github.com/en/packages/managing-github-packages-using-github-actions-workflows/publishing-and-installing-a-package-with-github-actions)).
- Deploy job: SSH deploy key для відповідного середовища та закріплений `known_hosts`; не вимикати перевірку SSH host key. Ключ не має бути доступний CI/test jobs. На сервері образ з приватного GHCR читається окремим pull credential з мінімальним `read:packages`, без права публікації/видалення; ротація та зберігання — у runbook. GHCR підтримує PAT classic із `read:packages` для читання приватного контейнера ([документація GHCR](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry)).
- Усі сторонні Actions зафіксувати повним commit SHA, а не рухомим тегом; versions сканера теж фіксувати. Вихідні логи не друкують секрети.
- **План GitHub:** у приватному репозиторії GitHub Free Environments і environment secrets недоступні; required reviewers для Free доступні лише публічним репозиторіям. Тому не вважати `environment: production` обов’язковим approval gate для приватного Free repo. Для такої конфігурації кнопка `workflow_dispatch` обмежується write-доступом до репозиторію та явним allowlist deployer у workflow; repo-level Action secrets є доступними workflow на main, тож контроль write-доступу критичний. Якщо потрібне платформно enforced approval і environment-scoped secrets для приватного repo — організація має перейти на Team/Enterprise або використати окремий deploy controller. Не робити репозиторій публічним лише заради approval ([обмеження Environments](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments)).

### М6 — Стратегія релізу й відкату

**Обрано recreate з коротким перезапуском Billing.** На одній VM і одному Compose сервісі rolling update не дає виграшу, а blue-green вимагатиме паралельних ресурсів, перемикання маршруту та контролю двох одночасних RabbitMQ consumers. Для поточного масштабу це додає складність і ризик повторної обробки. Під час recreate HTTP API може коротко перерватися; довговічний брокер та outbox зберігають асинхронні роботи.

**Шлях production deployment:** Олег запускає `Deploy Billing production` або `Rollback Billing production` у GitHub Actions. Workflow перевіряє права/стан release, SSH-під’єднання виконує тільки для виклику `deploy.sh` і передає йому digest/config. Олег не робить production `docker compose pull/up` вручну в SSH-сесії; SSH лишається для діагностики за runbook.

#### Час релізу й вплив на клієнта

- Планове вікно: **вівторок або четвер, 16:00–18:00 за Europe/Kyiv**, після фактичного завершення денного cutoff для відвантажень і за наявності Олега. Час ще треба погодити з бізнесом/складом, бо точний cutoff у вихідних даних не заданий. Не планувати реліз у п’ятницю, вихідні чи вночі; у піковий сезон листопада–грудня — freeze звичайних змін, лише виправлення критичних дефектів за окремим погодженням.
- Для успішного recreate очікувана API-перерва — **приблизно 20–40 секунд** на зупинку старого та старт нового контейнера; це проєктна оцінка, яку слід виміряти на staging. У цей час клієнтський браузер/app може отримати HTTP 502/503 або timeout; створення/видача рахунку та allocation тимчасово недоступні. Користувач побачить помилку з повтором, а команда-споживач повторить запит із тим самим `Idempotency-Key`, якщо результат попереднього запиту невідомий.
- Оскільки звичайний reverse proxy не перевіряє `/ready`, після старту нового контейнера він може направляти до нього трафік до того, як deploy script завершить readiness gate. Для невдалого релізу це може подовжити помилкові відповіді до 60-секундного readiness timeout, після чого ще потрібні зупинка нової версії й повернення попередньої. Плановий worst case — орієнтовно **1–2 хвилини** часткової/повної недоступності; точне значення підтверджується staging прогоном.
- RabbitMQ не перериває зберігання подій. Під час recreate відвантаження/інтеграційні події лишаються в durable queue; заявки Billing тимчасово не обслуговуються. Деплой не стирає чергу й не виконує бізнес-операції повторно.

#### Порядок нормального rollout

1. Production workflow зберігає поточний release state як `previous`: повний image digest + несекретні runtime flags. Після config-only cutover current і previous можуть мати однаковий digest, але різне значення `BILLING_INVOICE_NUMBER_FORMAT`. Перевірити вільне місце, PostgreSQL/RabbitMQ та backup згідно з політикою.
2. Pull образу за digest; запустити одноразовий `billing-migrate` лише для **expand/backward-compatible** змін. Помилка міграції зупиняє rollout, старий контейнер лишається працювати.
3. GitHub Actions викликає `deploy.sh` по SSH з target digest і runtime config. Скрипт на сервері пересоздає Billing; Compose healthcheck підтверджує `/health`, `deploy.sh` окремо опитує `/ready` до 60 с. Для config-only cutover script застосовує новий config із тим самим digest.
4. Виконати read-only smoke: `/health`, `/ready`, TLS ingress і внутрішній стан з’єднання з брокером/outbox. Staging може додатково виконати GET зі спеціальним тестовим користувачем; production smoke не створює рахунок, платіж чи бухгалтерське проведення.
5. Лише після успіху позначити `(digest, runtime config)` як `current`, а попередній стан — `previous`; записати результат. Semver alias можна додати як release metadata, але Compose надалі використовує повний digest reference.

#### Критерії невдалого релізу

- міграційний контейнер повернув ненульовий код або schema check не відповідає коду;
- `/health` не повертає 200 після `start_period` і трьох повторів;
- `/ready` не повертає 200 протягом 60 секунд;
- read-only smoke отримав 5xx/неочікувану схему або не підтвердив доступ до критичної локальної залежності;
- запущений образ має інший digest, ніж перевірений/просунутий із staging.

Тимчасова недоступність Odoo сама по собі **не** є критерієм rollback: Billing має зберігати задачу, показувати `odooSyncStatus=pending` і повторювати синхронізацію з reconciliation. Але втрата durable Odoo job, дубль проведення або зміна вже виданого рахунку є інцидентом: призупинити автоматичні повтори, зафіксувати стан і залучити оператора.

#### Автоматичний і ручний відкат

- **Автоматичний:** міграція не пройшла — не замінювати старий контейнер; readiness/smoke після заміни не пройшли — GitHub Actions обирає попередній release state і викликає `deploy.sh` з previous digest та rollback-config. Якщо в БД уже є хоча б один issued `INV-…`, rollback-config примусово лишає `BILLING_INVOICE_NUMBER_FORMAT=inv_v2`. Після повернення попереднього сумісного стану перевірити `/health` і `/ready`, зафіксувати причину; production job failed і не створює semver release.
- **Ручний:** окрема кнопка `Rollback Billing production` у GitHub Actions; workflow перевіряє previous digest/config та викликає `deploy.sh --previous`. Він вибирає лише попередній digest; workflow окремо передає попередній runtime config із guard для `inv_v2`. Після cutover digest може збігатися з current digest. Оператор перевіряє `/ready`, smoke та журнал.
- **Не виконувати автоматично:** `alembic downgrade`, відновлення повної БД зі snapshot поверх новіших операцій, повторну видачу рахунків або повторний `action_post` в Odoo. Релізний rollback — це повернення коду; нові коректні дані й бізнес-факти зберігаються.
- Expand/contract — обов’язкова передумова безпечного rollback. У production ніколи не запускати contract-крок в тому самому rollout, де старий код ще є rollback-ціллю.

#### Повідомлення й Odoo під час заміни

- RabbitMQ queue та persistent messages не видаляються. Не підтверджені до commit delivery повертаються брокером у чергу після зупинки consumer; Billing підтверджує повідомлення лише після commit бізнес-зміни та inbox/outbox. Redelivery безпечна через `eventId`, inbox і `UNIQUE(shipment_id)`.
- Outbox лишається в PostgreSQL. Після запуску старої чи нової сумісної версії publisher продовжує збережені записи з тим самим event ID; дубль доставки обробник/споживач дедуплікує.
- Odoo sync job зберігається в локальному `odoo_sync`. Після rollback адаптер спершу виконує пошук/reconciliation за `x_billing_invoice_id`; неоднозначний результат переходить у `manual_review`, не створюється ще один запис і не повторюється `action_post` наосліп.

> **Примітка до `deploy.sh`:** `--previous` лише вибирає/повертає попередній image digest; не відкочує міграцію й сам по собі не змінює runtime config. Повний production rollback оркеструє GitHub Actions: відновлює previous digest та безсекретний config snapshot і викликає `deploy.sh`. Після першого issued `INV-…` workflow примусово залишає `inv_v2`. Cutover змінює тільки config, тому previous digest може дорівнювати поточному. Expand-сумісність БД лишається необхідною.

### М9 — «Навчання з відкату» на папері

**Сценарій:** у новому образі `sha=abc123…` помилково `/ready` завжди повертає 503, хоча процес і `/health` справні. Сценарій моделює поведінку staging-гейта; production promotion після цього не дозволяється. У production діє та сама перевірка й rollback.

| Час від merge | Подія | Реакція конвеєра / стан |
|---:|---|---|
| 00:00 | Злиття PR у `main` | Запускаються перевірки Billing за path-фільтром. |
| 00:00–04:00 | Lint, unit та contract checks проходять | PR gates зелені; для SHA дозволено побудову production-кандидата. |
| 04:00–08:00 | Build, scan, publish у GHCR | Образ отримує `abc123…` і digest; scan не знаходить блокуючих вразливостей. |
| 08:00–10:00 | Deploy staging: pull digest, expand migration, recreate | `/health` стає 200; контейнер живий, але readiness ще не підтверджена. Staging-користувачі можуть бачити коротку API-перерву близько 20–40 с. |
| 10:00–11:00 | `deploy.sh` опитує `/ready` до 60 секунд; весь час отримує 503 | Оскільки proxy не виконує активну readiness-перевірку, поки новий контейнер запущений користувачі можуть отримувати 503/502 або timeout. Gate завершується помилкою; staging workflow не запускає production job. |
| 11:00–13:00 | Автоматичний staging rollback | Сервіс повертається на попередній digest; `/health`, `/ready` і smoke старої версії успішні. |
| ≈13:00 | Фіксація невдалого релізу | SHA `abc123…`, digest, автор, причину, результат rollback і тривалість записано; production кнопка для цього кандидата недоступна за правилом «тільки staging-success SHA». |

**Оцінка:** приблизно **13 хвилин від merge до відновленого staging** за вказаними тривалостями. Якщо той самий дефект пройшов до production через помилковий пропуск staging-гейта, production `deploy.sh` виявить його за максимум 60 секунд readiness polling і поверне попередній digest орієнтовно за 1–2 хвилини після цього. Рахунки, платежі й outbox не відновлюються зі старого backup і не втрачаються через rollback образу.

### Рішення етапу 3

| ID | Рішення | Підстава | Статус |
|---|---|---|---|
| ADR-04-02 | Recreate Billing на одній VM у погодженому вікні; очікувана перерва 20–40 с; expand/contract; rollback лише digest коду, без downgrade БД | Одновузлова Compose-схема, мала команда експлуатації, durable RabbitMQ та inbox/outbox; blue-green для поточного deployment зайво ускладнює експлуатацію | Прийнято як проєктну стратегію; час вікна потребує погодження cutoff відвантажень |
| DEC-04-03 | `workflow_dispatch` production лише для SHA, що вже пройшов staging; Compose приймає image reference лише за digest; build один раз | Відтворюваність і запобігання повторній збірці/переміщенню іншого образу під змінним тегом | Прийнято; для приватного GitHub Free лишається обмеження на platform-enforced approval |

### Підсумок етапу 3

- Додані М5 (Mermaid і таблиця pipeline), М6 (recreate, критерії failure, auto/manual rollback і поведінка черг), М9 (паперова хронологія).
- GHCR deploy credential потребує окремого секрету на сервері з правом лише читання; production deploy secrets не надаються PR jobs.
- Для приватного репозиторію на GitHub Free обов’язкове схвалення production через Environments не є доступним; це обмеження зазначене як відкрите рішення, не приховане за назвою кнопки.
- **Наступний етап: 4 — конкретна expand/contract міграція Billing і runbook розгортання/відкату.**

## Етап 4. Міграція expand/contract, runbook і доступи

### М7 — Зміна номера рахунку на `INV-РРРР-NNNNNN`

#### Вихідний стан і правила міграції

ЛР2 задає `invoice_number_counter(year, next_value)` і в `invoice` — `billing_number`, `year`, `sequence_no`, унікальність `billing_number` та `(year, sequence_no)`. Номер видається атомарно на `issue`; номер Billing окремий від `odooJournalNumber`. Фізичний тип/довжина `billing_number` у проєктній схемі не зафіксовані, тому перед DDL це перевіряється за фактичною схемою; новий шаблон потребує щонайменше 15 символів, але колонку не можна звузити нижче найбільшого наявного номера.

Правила:

- вже видані рахунки й сформовані PDF не переписувати; старі номери лишаються як історичні;
- новий формат застосовується тільки до рахунків, які видаються після cutover; чернетки номера не мають;
- `РРРР` — чотиризначний рік, а новий формат перевіряється як `^INV-[0-9]{4}-[0-9]{6}$`;
- у межах року використовується той самий `sequence_no` і `invoice_number_counter`; новий номер дорівнює `INV-<year>-<sequence_no padded to 6 digits>`;
- для кожного року allocator блокує один рядок counter у транзакції, збільшує `next_value` лише разом з успішним issue; `UNIQUE(year, sequence_no)` і `UNIQUE(billing_number)` залишаються;
- рік береться з `issue_date` у часовій зоні Europe/Kyiv. При `next_value > 999999` система блокує видачу й створює операційне попередження; номер не обрізається й не переходить на сім цифр автоматично;
- повтор issue з тим самим Idempotency-Key повертає початковий результат. Скасований до issue draft не споживає номер; виданий рахунок/номер не перевидається.

#### Послідовність релізів

| Крок | Схема / версія коду | Дія | Сумісність і rollback |
|---|---|---|---|
| 0. Поточний стан | V005, код R0 | Лише облік фактичного стану: формати історичних номерів, максимум `sequence_no` та `next_value` по кожному року, дублікати, розмір колонки, наявні CHECK/trigger. | Нічого не змінюється. Якщо counter менший за `max(sequence_no)+1`, виправити окремою транзакцією до релізу та зафіксувати аудит. |
| 1. Expand | V006: nullable `invoice.billing_number_format_version SMALLINT`; колонка `billing_number` достатньої довжини для обох форматів; CHECK дозволяє legacy і `INV-YYYY-NNNNNN`, унікальності збережені | `ADD COLUMN` nullable без default; якщо треба — розширити довжину без звуження. Додати union CHECK як `NOT VALID`, потім перевірити дані й `VALIDATE CONSTRAINT`. До backfill дозволити legacy number із version NULL або 1, новий number — лише з version 2, відсутній номер — із NULL version. Історичні рядки/номери не переписувати. | Старий R0 не знає нової колонки, але ігнорує її; нова nullable колонка та розширений CHECK сумісні. Міграція лише додає/послаблює обмеження; downgrade не робити. |
| 2. Compatibility release | R1: читання обох форматів, підтримка `billing_number_format_version`, новий writer за feature config, але `BILLING_INVOICE_NUMBER_FORMAT=legacy` | Розгорнути R1 окремо, залишивши legacy видачу. Smoke/метрики/читання старих рахунків; перевірити послідовність allocator і формування API/PDF. | R1 працює зі старими й розширеними схемами та читає старі/нові номери. До cutover rollback до R0 допустимий; V006 не відкочувати. |
| 3. Cutover | Той самий V006/R1 digest; конфіг змінюється на `BILLING_INVOICE_NUMBER_FORMAT=inv_v2` | Спершу на staging виконати config-only cutover і тестові видачі лише тестових рахунків там; перевірити формат/лічильник. Production workflow розгортає ту саму версію й digest, змінюючи лише config. Жоден номер під час перемикання не резервується. Зафіксувати read-only `next_value`; перший звичайний production issue має транзакційно взяти саме цей наступний номер і комітити `INV-YYYY-NNNNNN`, sequence/version 2 та outbox разом. Нумерація без пропусків: номер не споживається невдалою транзакцією, не звільняється й не використовується повторно. | До першого production `INV-…` rollback може повернути legacy config. Після першого такого номера не повертати writer до legacy й не відкотитися на R0. Уже виданий номер/рахунок незмінний. Якщо є дефект — лише сумісний R1+ digest з `inv_v2` або тимчасово зупинити issue. |
| 4. Backfill / перевірка | V006, R1+ | Невеликими транзакційними batch заповнити `billing_number_format_version=1` для виданих legacy-рахунків, не торкаючись `billing_number`; нові мають version 2. Перевірити regex/рік/sequence/унікальність та відповідність counter. | Backfill ідемпотентний (`WHERE ... IS NULL`), може продовжитися після збою. Rollback коду сумісного R1 безпечний; дані номерів не змінюються. |
| 5. Contract, пізніший реліз | V007 після завершення вікна rollback | Після підтвердження, що R0 більше не запускається: вимагати `format_version` для всіх пронумерованих рахунків; перевірити/валідувати CHECK; прибрати тимчасовий legacy-writer flag/перехідну логіку. Зберегти читання/відображення legacy номерів і старі DB rows без змін. | Rollback — лише на сумісний R1+, який знає `format_version`; R0 більше не є дозволеною rollback-ціллю. Contract не запускається в одному rollout із cutover. |

Для заявленої безперервності треба зберегти лічильник, не створювати окрему PostgreSQL sequence, яка споживає номер поза бізнес-транзакцією. Запис номера, зміна draft → issued, лічильник, idempotency result і `billing.invoice.issued` у outbox комітяться атомарно. При rollback БД не відновлюється зі старого snapshot, бо це могло б стерти валідні рахунки/оплати після backup.

#### Odoo та незмінність

Зміна стосується лише `billing_number` Billing. `odooJournalNumber` лишається окремим номером, що видає Odoo. Для вже виданих рахунків не змінювати PDF, `billing_number`, `ref` в Odoo й опубліковані події. Не запускати масовий replay усього `odoo_sync` через зміну формату. Новий рахунок передається адаптером зі своїм новим номером у `ref`, але ідемпотентний ключ Odoo — `x_billing_invoice_id` (fallback за погодженою моделлю ЛР3). Після timeout адаптер спершу шукає цей ключ, звіряє клієнта/суму/стан і не створює дубль та не виконує `action_post` наосліп.

### М8 — Runbook релізу Billing

Runbook розрахований на Олега або уповноваженого адміністратора; адреси й облікові записи середовищ заповнити після вибору домену/провайдера. Використовувати лише перевірений image digest із release manifest.

#### Передумови й Go/No-Go

1. Запланувати реліз у вікні з M6: вівторок/четвер 16:00–18:00 Europe/Kyiv після cutoff відвантажень, за доступності Олега. Рутинні релізи не планувати на вихідні/ніч і заморозити в пік листопада–грудня, крім критичних змін із окремим погодженням.
2. Повідомити бухгалтера/бізнес-власника про цільове вікно й очікувану API-перерву 20–40 секунд. Пояснити, що клієнти можуть побачити 502/503/timeout і мають повторити команду з тим самим Idempotency-Key, коли результат першого запиту невідомий.
3. Відкрити GitHub Actions і перевірити: SHA в `main`, усі CI gates зелені, staging deployment цього SHA успішний, image digest з manifest збігається. Production deploy або rollback запускається кнопкою `workflow_dispatch` на default branch; workflow викликає `deploy.sh` по SSH. Приватний GitHub Free не має required-reviewer gate для Environment.
4. До запуску workflow перевірити через інфраструктурний моніторинг/погоджену діагностику доступність PostgreSQL, RabbitMQ, Keycloak, дисковий простір і GHCR pull; release manifest має містити повний `@sha256:` digest. Перевірити резервну копію/restore point та записати її ID. SSH-сесія призначена для діагностики; production deploy не виконується ручними командами Compose.
5. Переглянути черги RabbitMQ, кількість unpublished outbox, inbox/DLQ та `odoo_sync` (`pending`, `manual_review`). Високий/зростаючий backlog або невідомий стан Odoo-sync — No-Go до розбору. Черги не очищати.
6. Для релізу нумерації підтвердити V006 і R1 compatibility release, `BILLING_INVOICE_NUMBER_FORMAT` для відповідного кроку, `next_value > max(sequence_no)` для року видачі, відсутність дублів та форматних аномалій. Cutover і contract — різні релізи.

#### Розгортання

1. **Підготувати запис:** зафіксувати час/автора, GitHub run, source SHA, image digest, поточний і попередній стан релізу (digest + несекретна runtime-конфігурація), тип міграції (`expand`, `compat`, `cutover` або `contract`) та backup ID у журналі. Для конфігураційного cutover digest може залишатися тим самим.
2. **Запустити production workflow:** у GitHub Actions натиснути `Deploy Billing production`, передати SHA з успішного staging та потрібний runtime config. Для cutover повторно використовується digest сумісного R1 release; змінюється лише `BILLING_INVOICE_NUMBER_FORMAT` на `inv_v2`. Workflow по SSH викликає `deploy.sh`, який отримує точний image digest із release manifest. Не запускати ручні `docker compose pull/up` по SSH, не передавати рухомий тег і не додавати `--build`.
3. **Expand/contract migration:** якщо workflow релізу містить V006/V007, `deploy.sh` виконує погоджену migration-команду, перевіряє exit code і DB revision, перш ніж продовжити заміну сервісу. При помилці зупинитися: не замінювати Billing і не виконувати downgrade. Для application-only/config-only cutover перевірити поточну revision і не запускати destructive migration.
4. **Recreate та readiness:** `deploy.sh` оновлює Compose за digest/config, відтворює Billing; Compose health `/health` має повернути 200, а deploy workflow опитує `/ready` до 60 секунд. У разі помилки workflow переходить до узгодженого rollback.
5. **Smoke без фінансових записів:** production smoke перевіряє `/health`, `/ready`, HTTPS/TLS ingress, broker connection і відсутність нового error spike. Перевірити service-account token acquisition через безпечний status/log/metric без друку токена. Не створювати production invoice/payment і не проводити Odoo-документ для smoke; не створювати окрему роль для фінансових endpoint лише заради smoke.
6. **Cutover і перевірка першого реального рахунку:** підтвердити `inv_v2`, не створювати тестовий рахунок і не споживати номер для перевірки. Зберегти read-only очікуваний `next_value` до cutover. Після першого звичайного production issue звірити його номер з `INV-YYYY-NNNNNN`, очікуваним роком і наступним sequence рівно на одиницю; перевірити унікальність і `billing_number_format_version`. Виданий рахунок незмінний. За аномалії зупинити подальше виставлення, зберегти докази й повідомити бухгалтера/власника процесу.
7. **Завершення:** після перевірок записати поточний стан `(digest, runtime config)`, попередній стан, результат/тривалість і лінк на workflow run. Cutover змінює лише конфіг, тому previous digest може збігатися з current digest; до першого `INV-…` rollback може повернути попередню конфігурацію, після першого виданого `INV-…` будь-який rollback лишає `inv_v2`. Секретні значення в журналі/env history не копіювати. Для збою зберегти логи/кореляційні ID та задокументувати причину.

#### Відкат і критерії зупинки

- **Expand migration failed до заміни контейнера:** старий код продовжує працювати; V006 — additive, лишити її, зібрати DB revision і помилку. No downgrade.
- **Після recreate `/health`, `/ready` або smoke не пройшли:** натиснути `Rollback Billing production` у GitHub Actions. Workflow відновлює попередню пару «digest + несекретна runtime config»; `deploy.sh --previous` лише вибирає попередній digest, а конфіг workflow відновлює окремо. Для кроків після cutover це R1+, ніколи R0. Якщо вже видано хоч один `INV-…`, залишити `inv_v2`; перевірити сумісний код, `/health`, `/ready`, read-only smoke та consumer connection. Після config-only cutover previous digest може бути тим самим, що current.
- **Не відновлювати БД зі snapshot як штатний code rollback.** Snapshot — лише для аварійного DR за окремим рішенням, бо відновлення може втратити вже видані рахунки, платежі й allocations після snapshot.
- **Не робити `alembic downgrade`, не зменшувати counter, не звільняти номер і не replay-ити всі Odoo jobs.** Pending job і outbox лишаються; конкретний неоднозначний Odoo запис звіряють за `x_billing_invoice_id` і передають у `manual_review`.
- **Зупинити реліз і передати власнику:** duplicate/gap/format anomaly у counter, неправильний `billing_number_format_version`, виданий рахунок змінено, Odoo дублює `account.move`, незрозуміла зміна schema або після rollback не відновився `/ready`. Після contract кроку не відкотитися на R0.
- Хто фіксує: запускач release workflow (ім’я GitHub actor автоматично), Олег або черговий адміністратор доповнює журнал результатом перевірок, backup ID, відкатом, часом та інцидентом. Для бізнес-наслідків — повідомити бухгалтера/власника процесу; сам факт відправки повідомлення позначити у журналі.

### С4 — Доступи та секрети за середовищами

Реальні DNS-імена й адреси staging/production ще невідомі. Значення в дужках — шаблони, їх замінити перед здачею/реальним запуском. Інтернет бачить лише HTTPS; PostgreSQL/RabbitMQ/внутрішній порт Billing не публікуються.

| Середовище | Адреси (шаблон) | Хто має доступ | Секрети: де й хто отримує | Ротація/відновлення |
|---|---|---|---|---|
| local | Billing `http://localhost:8104`; Keycloak `http://localhost:8080`; PostgreSQL/RabbitMQ — Compose network, host ports лише за local override | Розробник на власному ноутбуці; тільки тестові дані | `.env` і `secrets/*` локально, обидва excluded з Git; `.env.example` містить лише назви/шляхи. Dev створює local credentials, окремі від staging/prod. | Видалити/створити local credentials заново; не копіювати production backup/ключі на ноутбук. |
| staging | Web `https://billing.staging.<company-domain>`; SSH `deploy@<staging-host>` (одна VM; FQDN/IP ще не видані) | Олег/уповноважений адмін; тестувальники й бізнес-користувачі через HTTPS; GitHub Actions deploy key | На VM: `/opt/kavohub/secrets/` для DB URL, RabbitMQ URL, Keycloak client secret і Odoo test key; read-only GHCR pull credential з `read:packages`. GitHub repository Actions secrets: staging SSH private key і pinned `known_hosts`. Staging ключі окремі від production. | Keycloak admin/секрет-власник видає новий client secret; партнер видає Odoo test key; змінити файл, перезапустити Billing, отримати token/перевірити Odoo mock, потім відкликати старий. GHCR token замінити на хості; SSH key замінити в GitHub secret та `authorized_keys`. |
| production | Web `https://billing.<company-domain>`; SSH `deploy@<prod-host>` (EU VM, DNS/IP після вибору провайдера) | Менеджери/бухгалтерія — HTTPS через Keycloak RBAC; Олег та окремий перелік deployers — SSH/deploy; GitHub Actions має лише deploy SSH key. DB/RabbitMQ доступні лише приватно. | `/opt/kavohub/secrets/` на VM: окремі production PostgreSQL URL, RabbitMQ URL, Keycloak service account secret, Odoo API key; окремий GHCR pull credential read-only. Файли хоста доступні лише адміністратору/deploy runtime; Compose надає кожен secret лише Billing. GitHub Action secrets: production SSH key і known_hosts (repo-level за Free, доступ обмежити workflow/write roles). Олег отримує аварійний доступ через документований owner-controlled retrieval; не тримати пароль у plaintext на desktop. | Ротацію узгоджує Олег з власником credential: видати/погодити нове значення → оновити окремий secret file/Actions secret → контрольований restart → перевірити DB, broker, Keycloak token, Odoo API → відкликати старий → записати дату/власника. При компрометації — негайно відкликати й виконати incident response; регулярний строк визначає політика компанії. Backup секретів — зашифрований доступ із контрольованим відновленням. |

SSH host key перевіряти через заздалегідь отриманий fingerprint; не вимикати `StrictHostKeyChecking`. SSH дозволяти лише ключами окремого deploy account, обмежити джерела firewall/VPN за можливості. Точний GitHub-runner egress allowlist/схему доступу зафіксувати після вибору мережевого дизайну. Всі адреси, користувачі й fingerprints — із затвердженого infra inventory; цей документ не містить справжніх паролів або приватних ключів.

Олег отримує потрібний секрет через персональний адміністративний SSH-доступ і контрольований `sudo` до відповідного файла в `/opt/kavohub/secrets/`; читання/зміна секрету фіксуються за процедурою доступу. Для аварійного відновлення потрібна зашифрована копія з окремим контрольованим retrieval path у корпоративному password manager/secret vault; продукт і власник vault ще мають бути визначені. Це замінює plaintext-файл на desktop, водночас лишаючи Олегу документований спосіб знайти credentials.

### Підсумок етапу 4

- Додані М7 (покрокова expand/contract для зміни номера), М8 (передумови, deploy, smoke, rollback і журнал), С4 (адреси-шаблони, доступи, секрети, retrieval і rotation).
- M7 зберігає `billing_number` вже виданих рахунків; новий формат вмикається лише після compatibility release і не потребує replay Odoo.
- Відкриті до уточнення перед фінальним захистом: фактичні домени/IP, точний cutoff відвантажень, відповідальний за secret escrow, Keycloak role confirmation команди Orders, та точна схема GHCR/SSH egress.

## Етап 5. Самоперевірка та підготовка до захисту

Самооцінка нижче перевіряє повноту проєктного документа за критеріями ЛР4. Це оцінка готовності артефактів, а не підтвердження працездатності реалізації: за умовами завдання код не збирали й не запускали.

### Перевірка виконання за етапами

| Етап | Що перевірено | Самооцінка | Що лишається |
|---|---|---|---|
| 1. Середовища й deployment | Є C4 Deployment Mermaid для local, staging і production; ADR обґрунтовує хмарну VM з урахуванням офісних обмежень, віддалених менеджерів, бюджету та малого складу ІТ. | **Виконано як проєкт.** Не HA; недоведені припущення в діаграмах позначені. | Обрати провайдера/регіон, уточнити топологію всієї системи, домен/TLS, кошторис, RPO/RTO та backup destination. |
| 2. Образ, health/readiness, конфігурація й Compose | Є багатоетапний Dockerfile, `.dockerignore`, оцінка розміру, таблиця `/health` і `/ready`, конфігураційні змінні та секрети, Compose з окремою migration job і поясненням системних домовленостей. | **Виконано як проєкт; частково залежить від погодження.** Readiness не делеговано nginx/Caddy; її опитує deploy gate. | Підтвердити стек за ADR ЛР1; узгодити S2 (імена сервісів, мережу, порт, DB role/schema) із системним Compose/сусідніми командами; уточнити реальні secret paths. |
| 3. CI/CD, реліз і відкат | Є тригери монорепозиторію, quality/security gates, GHCR, promotion staging→production за digest, GitHub Actions `workflow_dispatch` + `deploy.sh`, правила recreate, критерії failure та хронологія M9. | **Виконано як проєкт.** Правила digest, rollback config і production workflow звірені між розділами. | Перед реальною експлуатацією зафіксувати конкретні action/scanner версії й SHA, узгодити deployer allowlist та перевірити, що обмеження GitHub plan відповідають обраному способу зберігання secrets/approval. |
| 4. Міграція й runbook | Є M7 expand/compat/cutover/backfill/contract; M8 Go/No-Go, release, smoke, rollback, журнал і S4 доступи/секрети. Перша production перевірка `INV-…` не створює тестового рахунку. | **Виконано як проєкт; runbook потребує конкретизації інфраструктури.** Враховано незмінність виданих рахунків і `inv_v2` після першого нового номера. | Заповнити адреси/власників, затвердити шлях доступу до секретів/backup escrow, точний графік і cutoff; погодити формат журналу та оператора на час релізу. |
| 5. Самоперевірка й захист | Проведено перевірку за критеріями, зафіксовано фактичні корективи студента, внесено сім відповідей на контрольні питання та реквізити документа. | **Переважно виконано.** | Додати посилання на діалог або його експорт; перед реальною експлуатацією закрити відкриті інфраструктурні погодження. |

### Самоперевірка за критеріями оцінювання

| Критерій | Результат перевірки | Статус |
|---|---|---|
| Образ і health/readiness (1,5 бала) | Multi-stage, фіксована базова версія з digest placeholder, non-root, відсутність секретів, пояснення й окремі liveness/readiness є. Розмір — оцінка, а стек/залежності ще не підтверджені реалізацією. | **Переважно покрито проєктом; розмір і стек попередні.** |
| Середовища, Compose і конфігурація (1,5 бала) | Три C4, ADR, Compose, конфіг/секрети за середовищами наявні. S2 явно названо пропозицією, а не погодженим системним контрактом. | **Покрито частково до отримання погоджень і реальних інфраструктурних даних.** |
| CI/CD (2 бали) | Є path filters, CI gates, scan/publish тільки з `main`, digest promotion, workflow permissions і SSH/GHCR secret separation; production approval обмеження Free описано. | **Покрито на рівні проєктного рішення; YAML не реалізовувався і не запускався.** |
| Реліз, відкат і міграція (1,5 бала) | Є recreate з вимірюваним readiness timeout, критерії failure, rollback digest + runtime config, expand/contract по кроках та обмеження після першого `INV-…`. | **Покрито; перевірити фактичну сумісність міграцій можна лише після появи схеми/коду.** |
| Runbook і навчання з відкату (1,5 бала) | Є покроковий runbook для оператора та M9 з тривалістю відновлення; продакшн-кроки узгоджені з кнопкою GitHub Actions і `deploy.sh`. | **Покрито як паперовий сценарій; адресу, доступи та фактичну швидкість не перевіряли.** |

### Корективи, внесені студентом у діалозі

1. Уточнено, що reverse proxy не виконує readiness probe автоматично: Compose перевіряє `/health`, а `/ready` опитує deployment workflow/script.
2. Виявлено різницю між рухомим SHA-тегом у Compose та deploy за digest; production artifact у документі ідентифікується `@sha256:`.
3. Для Billing додано вікно релізу, очікувану перерву 20–40 секунд і можливу відповідь клієнту 502/503/timeout з повтором за тим самим Idempotency-Key.
4. Уточнено service account у Keycloak, місце секрету та мінімальний scope; секрет не виводиться в лог.
5. Виправлено семантику `deploy.sh --previous`: він вибирає попередній digest, а повний rollback відновлює digest і runtime config; після першого реального `INV-…` зберігається `inv_v2`. Cutover не споживає номер і перевіряється на першому реальному рахунку.

### Питання для усного захисту — відповіді студента

Відповіді сформульовані студентом:

1. `/health` показує, що процес живий. Збій БД чи черги не має виглядати як аварія процесу й викликати зайвий перезапуск. `/ready` показує, чи може сервіс зараз приймати роботу: без PostgreSQL Billing не може атомарно видати рахунок, а без RabbitMQ — публікувати й споживати події.
2. Образ збирається один раз, тому в production просувається саме те, що перевірено на staging, без повторної збірки. SHA-тег можна перепризначити, і тоді під ним може опинитися інший образ. Digest ідентифікує конкретний вміст образу.
3. Після першого виданого `INV-…` під час cutover rollback на R0 заборонений: у БД уже є номери нового формату, яких старий код не підтримує, а його writer міг би знову видавати номери у старому форматі й порушити послідовність. Тому rollback дозволений лише на R1+, а `inv_v2` має залишатися ввімкненим.
4. `deploy.sh --previous` вибирає попередній image digest. Workflow окремо відновлює несекретну runtime-конфігурацію, а після rollback перевіряє `/health`, `/ready` і smoke.
5. RabbitMQ зберігає черги й persistent-повідомлення; outbox лишається в PostgreSQL, і його обробку продовжить сумісна стара або нова версія. Odoo sync jobs також зберігаються в БД. Після rollback адаптер спершу звіряє запис за `x_billing_invoice_id`, а неоднозначні випадки переводить у `manual_review`.
6. Cutover змінює лише конфігурацію, а образ лишається тим самим, тому `current` і `previous` digest можуть збігатися. Відкат у такому разі все одно змінює runtime-конфігурацію, навіть якщо digest не змінюється.
7. У приватному репозиторії на GitHub Free недоступні Environments, їхні secrets і обов’язкове погодження. У проєкті це враховано запуском `workflow_dispatch` лише з `main`, просуванням тільки SHA, що пройшов staging, обмеженням доступу write-правами й allowlist deployer, окремим production SSH-ключем та розгортанням лише за digest.

**Висновок самоаналізу:** етапи 1–4 мають цілісний набір проєктних артефактів для Billing і враховують внесені корективи. Відповіді на контрольні питання та реквізити внесені; перед здачею лишається додати посилання на діалог або його експорт і врахувати відкриті інфраструктурні погодження. Технічні тести не запускалися, як і вимагає завдання.

**Поточний етап: 5 — самоперевірку та підготовку до захисту виконано; фінальне оформлення очікує посилання на діалог або його експорт.**
