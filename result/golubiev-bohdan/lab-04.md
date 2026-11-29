# Опиши етапи лабораторної 04

> є корективи:
> Digest і тег: у M5 і M6 розгортається образ за digest, а Compose у M4 приймає `BILLING_TAG` (тег SHA) - тег змінний&#x20;
> Для Billing (Д2) не вказано час релізу, очікуваний простій при recreate (десятки секунд) і що бачить клієнт у цей час
> також думаю зазначити як отримується токен: сервісний обліковий запис у Keycloak, де зберігається секрет, який у нього мінімальний доступ.&#x20;
> внеси ці корективи та приймаємо чернетку

<details><summary>2 previous messages</summary>

> Внесу три правки в документ: зроблю `BILLING_IMAGE_REF` digest-based для staging/production, додам вікно релізу й очікуваний вплив recreate на клієнта, а також опишу видачу Keycloak-токена сервісному акаунту Billing із мінімальними правами.
>
> <details><summary>Edited a file, ran 7 commands</summary>
>
> - Ran `rg -n "BILLING_TAG|tag SHA|digest|recreate|прост|вікно|Keycloak|ODOO_API_KEY|Критерії невдалого|токен|manual|Production" 'corporate-software-systems-lessons/result/golubiev-bohdan/lab-04-billing-golubiev.md'`
> - Ran `Get-Content -LiteralPath 'corporate-software-systems-lessons/result/golubiev-bohdan/lab-04-billing-golubiev.md' | Select-Object -Skip 27 -First 8; Get-Content -LiteralPath 'corporate-software-systems-lessons/result/golubiev-bohdan/lab-04-billing-golubiev.md' | Select-Object -Skip 282 -First 135; Get-Content -LiteralPath 'corporate-software-systems-lessons/result/golubiev-bohdan/lab-04-billing-golubiev.md' | Select-Object -Skip 465 -First 80`
> - Wrote `./corporate-software-systems-lessons/result/golubiev-bohdan/lab-04-billing-golubiev.md` (+20 -8)
> - Ran `Get-Content -LiteralPath 'corporate-software-systems-lessons/result/golubiev-bohdan/lab-04-billing-golubiev.md' | Select-Object -Skip 247 -First 27; Get-Content -LiteralPath 'corporate-software-systems-lessons/result/golubiev-bohdan/lab-04-billing-golubiev.md' | Select-Object -Skip 300 -First 30`
> - Ran `Get-Content -LiteralPath 'corporate-software-systems-lessons/result/golubiev-bohdan/lab-04-billing-golubiev.md' | Select-Object -Skip 284 -First 30; Get-Content -LiteralPath 'corporate-software-systems-lessons/result/golubiev-bohdan/lab-04-billing-golubiev.md' | Select-Object -Skip 329 -First 72`
> - Wrote `./corporate-software-systems-lessons/result/golubiev-bohdan/lab-04-billing-golubiev.md` (+3 -1)
> - Wrote `./corporate-software-systems-lessons/result/golubiev-bohdan/lab-04-billing-golubiev.md` (+6 -0)
> - Ran `rg -n "BILLING_TAG|tag SHA|SHA tag|SHA коміту|tag.*digest|image_sha|Semver|production deploy|### М6|#### Порядок нормального|Поточний етап|Статус|ADR-04-02|DEC-04-03|GHCR image" 'corporate-software-systems-lessons/result/golubiev-bohdan/lab-04-billing-golubiev.md'`
> - Ran `Get-Content -LiteralPath 'corporate-software-systems-lessons/result/golubiev-bohdan/lab-04-billing-golubiev.md' | Select-Object -Skip 338 -First 82; Get-Content -LiteralPath 'corporate-software-systems-lessons/result/golubiev-bohdan/lab-04-billing-golubiev.md' | Select-Object -Skip 489 -First 20; Get-Content -LiteralPath 'corporate-software-systems-lessons/result/golubiev-bohdan/lab-04-billing-golubiev.md' | Select-Object -Skip 540 -First 18`
> - Wrote `./corporate-software-systems-lessons/result/golubiev-bohdan/lab-04-billing-golubiev.md` (+3 -1)
> - Wrote `./corporate-software-systems-lessons/result/golubiev-bohdan/lab-04-billing-golubiev.md` (+2 -2)
> - Wrote `./corporate-software-systems-lessons/result/golubiev-bohdan/lab-04-billing-golubiev.md` (+10 -1)
> - Wrote `./corporate-software-systems-lessons/result/golubiev-bohdan/lab-04-billing-golubiev.md` (+2 -2)
> - Wrote `./corporate-software-systems-lessons/result/golubiev-bohdan/lab-04-billing-golubiev.md` (+3 -3)
> - Ran `rg -n "BILLING_TAG|by tag|попередній тег|тег SHA|sha tag|tag SHA|immutable digest|immutable|digest|час релізу|20–40|1–2 хвилини|KEYCLOAK_TOKEN|BILLING_ORDERS|Поточний етап|Наступний етап|Прийнято" 'corporate-software-systems-lessons/result/golubiev-bohdan/lab-04-billing-golubiev.md'`
>
> </details>

</details>

**Поточний етап: 3 — прийнято з корективами.** Оновив [файл ЛР4](./corporate-software-systems-lessons/result/golubiev-bohdan/lab-04-billing-golubiev.md):

- У Compose для staging і production тепер передається `BILLING_IMAGE_REF` із повним digest. SHA- і semver-теги залишені лише як змінні aliases — їх не використовуємо для розгортання.
- Запропонував планове вікно: вівторок або четвер, 16:00–18:00 за Києвом, після cutoff відвантажень і за доступності Олега. Очікувана перерва API під час recreate — 20–40 секунд; описано також, що клієнт може побачити 502/503 або timeout, і що при невдалому запуску простій може зрости до 1–2 хвилин.
- Описав Keycloak service account для Billing → Orders: окремий client credentials secret у файлі-секреті, audience `orders-api` і лише право читання billing snapshot. Назву дозволу та її перевірку ще потрібно погодити з командою Orders.

**Наступний етап: 4 — міграція expand/contract і runbook.** Docker Compose не запускав: документ містить проєктні чернетки лабораторної.

> Дій як професйний DevOps, запропонуй **міграцію expand/contract і runbook** (М7, М8, С4)

<details><summary>2 previous messages</summary>

> **Поточний етап: 4 — expand/contract міграція, runbook і доступи/секрети.** Звірю точні поля нумерації рахунків із ЛР2, щоб план міграції зберігав безперервність номерів і не змінював уже видані рахунки.
>
> <details><summary>Edited a file, ran 8 commands</summary>
>
> - Ran `rg -n "invoice_number|billing_invoice_number|sequence|invoice.*number|BillingInvoiceNumber|UNIQUE.*shipment|odoo_sync|schema|ALTER|міграц|Нумерац|BIL-R1|issued" 'corporate-software-systems-lessons/result/golubiev-bohdan/lab-02-billing-golubiev.md' 'corporate-software-systems-lessons/result/golubiev-bohdan/lab-03-billing-golubiev.md' | Select-Object -First 120; Get-Content -LiteralPath 'corporate-software-systems-lessons/lab-04.md' | Select-Object -Skip 155 -First 28; rg -n "### 2\.8|Keycloak|PostgreSQL 17|8104|SSH|secret|секрет|deploy" 'corporate-software-systems-lessons/README.md' 'corporate-software-systems-lessons/lab-04.md' | Select-Object -First 80`
> - Ran `Get-Content -LiteralPath 'corporate-software-systems-lessons/result/golubiev-bohdan/lab-02-billing-golubiev.md' | Select-Object -Skip 282 -First 32; rg -n "КХ/2026|INV-|billing_number|invoice_number_counter|next_value|за рік|нумерац" 'corporate-software-systems-lessons/result/golubiev-bohdan/lab-02-billing-golubiev.md' | Select-Object -First 30; Get-Content -LiteralPath 'corporate-software-systems-lessons/result/golubiev-bohdan/lab-04-billing-golubiev.md' | Select-Object -Skip 538 -First 34`
> - Wrote `./corporate-software-systems-lessons/result/golubiev-bohdan/lab-04-billing-golubiev.md` (+5 -2)
> - Wrote `./corporate-software-systems-lessons/result/golubiev-bohdan/lab-04-billing-golubiev.md` (+85 -0)
> - Ran `rg -n "receivables/aging|Поточний етап|Наступний етап|## Етап 4|### М7|### М8|### С4|BILLING_INVOICE_NUMBER_FORMAT|BILLING_TAG|INV-YYYY|R0|R1|platform|cutoff|Billing → Orders" 'corporate-software-systems-lessons/result/golubiev-bohdan/lab-04-billing-golubiev.md'; Get-Content -LiteralPath 'corporate-software-systems-lessons/result/golubiev-bohdan/lab-04-billing-golubiev.md' | Select-Object -Skip 563 -First 110`
> - Ran `rg -n "receivables/aging|deploy-smoke|Stage 4|current/next|розділ 10|М8" 'corporate-software-systems-lessons/result/golubiev-bohdan/lab-04-billing-golubiev.md' | Select-Object -Last 20; Get-Content -LiteralPath 'corporate-software-systems-lessons/result/golubiev-bohdan/lab-04-billing-golubiev.md' | Select-Object -Skip 590 -First 63`
> - Ran `rg -n "authorized GET|authorized.*GET|smoke" 'corporate-software-systems-lessons/result/golubiev-bohdan/lab-04-billing-golubiev.md'`
> - Ran `Get-Content -LiteralPath 'corporate-software-systems-lessons/result/golubiev-bohdan/lab-04-billing-golubiev.md' | Select-Object -Skip 590 -First 5; Get-Content -LiteralPath 'corporate-software-systems-lessons/result/golubiev-bohdan/lab-04-billing-golubiev.md' | Select-Object -Skip 506 -First 8; Get-Content -LiteralPath 'corporate-software-systems-lessons/result/golubiev-bohdan/lab-04-billing-golubiev.md' | Select-Object -Skip 619 -First 6`
> - Wrote `./corporate-software-systems-lessons/result/golubiev-bohdan/lab-04-billing-golubiev.md` (+1 -1)
> - Wrote `./corporate-software-systems-lessons/result/golubiev-bohdan/lab-04-billing-golubiev.md` (+1 -1)
> - Wrote `./corporate-software-systems-lessons/result/golubiev-bohdan/lab-04-billing-golubiev.md` (+1 -1)
> - Wrote `./corporate-software-systems-lessons/result/golubiev-bohdan/lab-04-billing-golubiev.md` (+3 -1)
> - Ran `rg -n "receivables/aging|deploy-smoke|BILLING_TAG|billing_number_format_version|20–40|1–2 хвилини|deploy.sh --previous|Далі в документі|Наступний етап|Поточний етап|plaintext|plain" 'corporate-software-systems-lessons/result/golubiev-bohdan/lab-04-billing-golubiev.md'; Get-Content -LiteralPath 'corporate-software-systems-lessons/result/golubiev-bohdan/lab-04-billing-golubiev.md' | Select-Object -Skip 614 -First 27`
> - Wrote `./corporate-software-systems-lessons/result/golubiev-bohdan/lab-04-billing-golubiev.md` (+4 -4)
> - Ran `rg -n "авторизований GET|receivables/aging|deploy-smoke|BILLING_TAG|tag.*digest|Compose.*тег|Секрети.*plain|Pоточний етап|Наступний етап|Додані М5" 'corporate-software-systems-lessons/result/golubiev-bohdan/lab-04-billing-golubiev.md'`
> - Wrote `./corporate-software-systems-lessons/result/golubiev-bohdan/lab-04-billing-golubiev.md` (+1 -0)
> - Wrote `./corporate-software-systems-lessons/result/golubiev-bohdan/lab-04-billing-golubiev.md` (+2 -2)
>
> </details>

</details>

**Поточний етап: 4 — підготував чернетки М7, М8 і С4** у [файлі ЛР4](./corporate-software-systems-lessons/result/golubiev-bohdan/lab-04-billing-golubiev.md).

План міграції зберігає номери вже виданих рахунків і продовжує річний лічильник у форматі `INV-РРРР-NNNNNN`. Він розділяє expand, сумісний реліз, cutover і пізніший contract; після першого нового номера відкат не повертає writer до legacy формату.

Runbook містить передумови, кроки розгортання, smoke-перевірки, критерії відкату й порядок запису результату. Таблиця С4 описує адреси-шаблони, доступи, місце секретів та їх ротацію. Реальні адреси, cutoff відвантажень і місце аварійної копії секретів лишив відкритими, бо цих даних поки немає.

**Наступний етап: 5 — самоперевірка, контрольні питання й оформлення.**

> потрібно внести корективи:
> щодо відкату - M5/M6 і примітка до `deploy.sh`: `--previous` лише повертає попередній digest, M7/M8: відкат повертає «digest + runtime-конфіг» і після першого `INV-…` має лишати `inv_v2` Cutover лише змінює конфіг, тож `previous` може збігатися з поточним digest. &#x20;
> перевірка cutover - M8 крок 6 забороняє тестові рахунки, але перевіряє формат по першому реальному рахунку. Виданий рахунок незмінний, а нумерація без пропусків (M7).
> шлях production-розгортання - M5/M6: кнопка `workflow_dispatch` і `deploy.sh`. M8: ручні `docker compose pull/up` по SSH.

<details><summary>5 previous messages</summary>

> Узгоджу три речі в документі: семантику `deploy.sh --previous`, конфігураційний cutover без зміни образу та єдиний production шлях через кнопку GitHub Actions, яка викликає `deploy.sh` по SSH. Також винесу перевірку першого реального номера в post-release observation, без тестового рахунку й без споживання номера для перевірки.
>
> <details><summary>Edited a file, ran 4 commands</summary>
>
> - Ran `rg -n "--previous|повертає|rollback|docker compose pull|docker compose up|workflow_dispatch|Cutover|cutover|першого.*issue|INV-YYYY|test.*invoice|тестов.*рах|manual rollback|ручний" 'corporate-software-systems-lessons/result/golubiev-bohdan/lab-04-billing-golubiev.md'`
> - Ran `rg -n -e --previous -e rollback -e 'docker compose pull' -e 'docker compose up' -e workflow_dispatch -e Cutover -e cutover -e 'першого.*issue' -e INV-YYYY -e 'тестов.*рах' -e 'manual rollback' 'corporate-software-systems-lessons/result/golubiev-bohdan/lab-04-billing-golubiev.md'`
> - Ran `Get-Content -LiteralPath 'corporate-software-systems-lessons/result/golubiev-bohdan/lab-04-billing-golubiev.md' | Select-Object -Skip 440 -First 95; Get-Content -LiteralPath 'corporate-software-systems-lessons/result/golubiev-bohdan/lab-04-billing-golubiev.md' | Select-Object -Skip 615 -First 28; Get-Content -LiteralPath 'corporate-software-systems-lessons/result/golubiev-bohdan/lab-04-billing-golubiev.md' | Select-Object -Skip 532 -First 10`
> - Wrote `./corporate-software-systems-lessons/result/golubiev-bohdan/lab-04-billing-golubiev.md` (+5 -5)
> - Wrote `./corporate-software-systems-lessons/result/golubiev-bohdan/lab-04-billing-golubiev.md` (+8 -6)
> - Wrote `./corporate-software-systems-lessons/result/golubiev-bohdan/lab-04-billing-golubiev.md` (+1 -1)
> - Ran `Get-Content -LiteralPath 'corporate-software-systems-lessons/result/golubiev-bohdan/lab-04-billing-golubiev.md' | Select-Object -Skip 610 -First 33;`
>
> </details>
>
> Context compaction
>
> Source: automatic
> Status: completed
>
> Вношу ці корективи в M8 і звірю їх із уже узгодженими M5–M7, щоб відкат, cutover і production-шлях описували одну послідовність без суперечностей.
>
> <details><summary>Edited a file, ran 5 commands</summary>
>
> - Ran `Get-Content -LiteralPath 'C:\Users\golub\OneDrive\Документы\ChatGPT\Labs\corporate-software-systems-lessons\result\golubiev-bohdan\lab-04-billing-golubiev.md' | Select-Object -Skip 600 -First 180`
> - Wrote `./corporate-software-systems-lessons/result/golubiev-bohdan/lab-04-billing-golubiev.md` (+10 -10)
> - Ran `rg -n -C 2 -- '--previous|docker compose pull|docker compose up|workflow_dispatch|INV-YYYY|first.*INV|першого реального|Поточний етап|Наступний етап' 'C:\Users\golub\OneDrive\Документы\ChatGPT\Labs\corporate-software-systems-lessons\result\golubiev-bohdan\lab-04-billing-golubiev.md'`
> - Ran `Get-Content -LiteralPath 'C:\Users\golub\OneDrive\Документы\ChatGPT\Labs\corporate-software-systems-lessons\result\golubiev-bohdan\lab-04-billing-golubiev.md' | Select-Object -Skip 520 -First 95`
> - Wrote `./corporate-software-systems-lessons/result/golubiev-bohdan/lab-04-billing-golubiev.md` (+1 -1)
> - Ran `git diff --check -- 'corporate-software-systems-lessons/result/golubiev-bohdan/lab-04-billing-golubiev.md'; git diff -- 'corporate-software-systems-lessons/result/golubiev-bohdan/lab-04-billing-golubiev.md'`
> - Ran `git status --short; rg -n 'Cutover і перевірка першого реального|deploy.sh --previous|3\. Cutover|manual.*docker compose|production deploy не виконується' 'C:\Users\golub\OneDrive\Документы\ChatGPT\Labs\corporate-software-systems-lessons\result\golubiev-bohdan\lab-04-billing-golubiev.md'`
>
> </details>

</details>

Вніс корективи до [lab-04-billing-golubiev.md](./corporate-software-systems-lessons/result/golubiev-bohdan/lab-04-billing-golubiev.md).

- **M5/M6 і примітка до `deploy.sh`:** `--previous` вибирає лише попередній digest. GitHub Actions відновлює повний стан «digest + runtime-конфіг». Після першого виданого `INV-…` rollback зберігає `inv_v2`; після config-only cutover digest може збігатися з попереднім.
- **M7/M8 cutover:** production перемикає лише конфіг на тому самому сумісному digest. У production не створюється тестовий рахунок: формат, рік і наступний номер перевіряються на першому реальному рахунку. Номер не пропускається й не використовується повторно; виданий рахунок незмінний.
- **Production-розгортання:** у M5/M6/M8 узгоджено шлях через кнопку `workflow_dispatch` у GitHub Actions, яка викликає `deploy.sh` по SSH. Ручні `docker compose pull/up` на production заборонені; SSH лишається для діагностики.

**Поточний етап: 4 — M7, M8 і С4. Наступний: 5 — самоперевірка, захист і оформлення.**

> Проведи самоаналіз з самоперевіркою за виконаною роботою по єтапам лаб роботи

<details><summary>4 previous messages</summary>

> Перевірю документ проти етапів лабораторної та звірю внутрішню узгодженість: що вже виконано, що лишається чернеткою або залежить від невідомих даних, і чи відображені останні корективи однаково в усіх розділах.
>
> <details><summary>Explored a file, ran 6 commands</summary>
>
> - Ran `Get-Content -LiteralPath 'C:\Users\golub\OneDrive\Документы\ChatGPT\Labs\corporate-software-systems-lessons\result\golubiev-bohdan\lab-04-billing-golubiev.md' -TotalCount 120; rg -n '^#{1,4} |Поточний етап|Наступний етап|M[1-9]|М[1-9]|ADR-|DEC-|TODO|TBD|<company|<prod|<staging|потребує|лиш|відкрит|чернетк|Прийнят|не вказ|не визнач' 'C:\Users\golub\OneDrive\Документы\ChatGPT\Labs\corporate-software-systems-lessons\result\golubiev-bohdan\lab-04-billing-golubiev.md'`
> - Ran `rg --files 'C:\Users\golub\OneDrive\Документы\ChatGPT\Labs' | rg 'lab-04\.md$|lab-04-billing-golubiev\.md$'`
>
> <details><summary>Explored a file</summary>
>
> - Read `./corporate-software-systems-lessons/lab-04.md`
>
> </details>
>
> - Ran `$p='C:\Users\golub\OneDrive\Документы\ChatGPT\Labs\corporate-software-systems-lessons\lab-04.md'; Get-Content -LiteralPath $p | Select-Object -Skip 125 -First 125; Get-Content -LiteralPath 'C:\Users\golub\OneDrive\Документы\ChatGPT\Labs\corporate-software-systems-lessons\result\golubiev-bohdan\lab-04-billing-golubiev.md' | Select-Object -Skip 185 -First 470`
> - Ran `rg -n '^### (М|M|С)[0-9]|^### C4|^## (Журнал|Само|Відповіді|Припущ|Відкрит|Підсумок)|^## Етап|^### Підсумок|^\| (local|staging|production)' 'C:\Users\golub\OneDrive\Документы\ChatGPT\Labs\corporate-software-systems-lessons\result\golubiev-bohdan\lab-04-billing-golubiev.md'`
> - Ran `Get-Content -LiteralPath 'C:\Users\golub\OneDrive\Документы\ChatGPT\Labs\corporate-software-systems-lessons\result\golubiev-bohdan\lab-04-billing-golubiev.md' | Select-Object -Skip 155 -First 40; Get-Content -LiteralPath 'C:\Users\golub\OneDrive\Документы\ChatGPT\Labs\corporate-software-systems-lessons\result\golubiev-bohdan\lab-04-billing-golubiev.md' | Select-Object -Skip 330 -First 110; Get-Content -LiteralPath 'C:\Users\golub\OneDrive\Документы\ChatGPT\Labs\corporate-software-systems-lessons\result\golubiev-bohdan\lab-04-billing-golubiev.md' | Select-Object -Skip 430 -First 20; Get-Content -LiteralPath 'C:\Users\golub\OneDrive\Документы\ChatGPT\Labs\corporate-software-systems-lessons\result\golubiev-bohdan\lab-04-billing-golubiev.md' | Select-Object -Skip 565 -First 20`
> - Ran `rg -n -C 3 '^#{1,4} .*3\.5|^#{1,4} .*6\.2|6\.2|3\.5|Що має бути в документ|самоперевірка|ШІ-асистент' 'C:\Users\golub\OneDrive\Документы\ChatGPT\Labs\corporate-software-systems-lessons\README.md' 'C:\Users\golub\OneDrive\Документы\ChatGPT\Labs\corporate-software-systems-lessons' -g 'README.md'`
>
> </details>
>
> Звірка показала, що артефакти етапів 1–4 уже описані, але позначка прогресу в шапці ще застаріла, а обов’язкові складові етапу 5 — самоперевірка, п’ять відповідей на контрольні питання та відомості про діалог — не оформлені. Оновлю статус і додам самооцінку з відкритими пунктами; контрольні відповіді залишу як питання для вашого формулювання, щоб не підміняти вашу частину захисту.
>
> <details><summary>Edited a file, ran a command</summary>
>
> - Wrote `./corporate-software-systems-lessons/result/golubiev-bohdan/lab-04-billing-golubiev.md` (+59 -4)
> - Ran `$p='C:\Users\golub\OneDrive\Документы\ChatGPT\Labs\corporate-software-systems-lessons\result\golubiev-bohdan\lab-04-billing-golubiev.md'; $lines=Get-Content -LiteralPath $p; $trail=@(); for($i=0;$i -lt $lines.Count;$i++){if($lines[$i] -match '[ \t]+$'){$trail += ($i+1)}}; if($trail.Count){'Trailing whitespace lines: '+($trail -join ', ')}else{'Whitespace check: clean'}; rg -n '^## Етап 5|^### Перевірка виконання|^### Самоперевірка|^### Корективи|^### Питання|^### Перед здачею|Поточний етап|Наступний крок|Висновок самоаналізу' $p; git status --short`
>
> </details>

</details>

Провів самоаналіз за п’ятьма етапами лабораторної й додав його до [lab-04-billing-golubiev.md](./corporate-software-systems-lessons/result/golubiev-bohdan/lab-04-billing-golubiev.md).

Висновок: **етапи 1–4 опрацьовані як проєктні артефакти** — середовища й ADR, Docker/health/config/Compose, CI/CD і відкат, expand/contract та runbook. У самооцінці також зафіксував межі: стек і частина інфраструктури ще припущення, Compose домовленості потребують погодження, розгортання й тести не виконувалися — цього умови лабораторної не вимагають.

**Етап 5 триває.** Перед здачею потрібно додати щонайменше п’ять власних відповідей на контрольні питання, дату й відомості про асистента, а також посилання на діалог або його експорт. У документі я залишив ці відповіді вам для формулювання власними словами.

> Відповіді на питання:
>
> 1. `/health` показує що процес живий, збій БД чи черги не має виглядати як аварія процесу і викликати зайвий перезапуск. `/ready` каже чи можна зараз приймати роботу, а Billing без PostgreSQL не може видати рахунок атомарно, а без RabbitMQ - публікувати й споживати події.
> 2. Образ збирається один раз, тому в production потрапляє саме те, що перевірено на staging, без повторної збірки. Тег SHA змінний: його можна перепризначити, і запустився б інший образ. Digest незмінний і гарантує відповідність.
> 3. Після першого виданого `INV-…` на cutover кроці, тоді в БД є номери нового формату, а R0 їх не розпізнає, і його writer міг би видати номер у старому форматі, порушивши безперервність. Тому відкат можливий лише на R1+, а `inv_v2` лишається.
> 4. `deploy.sh --previous` повертає контейнер на попередній digest. Workflow окремо має відновити несекретну runtime конфігурацію, перевірити `/health`, `/ready` і smoke
> 5. RabbitMQ зберігає черги й persistent-повідомлення, Outbox лишається в PostgreSQL, його продовжить нова або стара сумісна версія. Odoo sync-джоби теж лежать у БД, а після rollback адаптер спершу звіряє запис за `x_billing_invoice_id`, а неоднозначні випадки йдуть у `manual_review`
> 6. Cutover змінює лише конфіг а образ той самий, тому `current` і `previous` digest збігаються, і відкат за одним digest нічого не змінює.
> 7. У приватному репозиторії GitHub Free Environments, їхні секрети й обов'язкове погодження недоступні. Документ компенсує це так: кнопка `workflow_dispatch` лише з `main`, лише для SHA, що пройшов staging, доступ за write-правами й allowlist deployer, окремий SSH-ключ production і розгортання лише за digest.
>
> Студент: Голубєв Богдан Володимирович, група М-26. Дата: 28.112026.\
> ШІ-асистент: Codex, GPT-6.

<details><summary>2 previous messages</summary>

> Додаю ваші відповіді й реквізити до розділу етапу 5, трохи уніфікую терміни з документом. Дату оформлю як `2026-11-28`; єдиним незакритим пунктом залишиться посилання на діалог або його експорт.
>
> <details><summary>Edited a file, ran a command</summary>
>
> - Wrote `./corporate-software-systems-lessons/result/golubiev-bohdan/lab-04-billing-golubiev.md` (+15 -13)
> - Ran `rg -n -C 1 'Самоперевірка й захист|Відповіді студента|Поточний етап|Діалог:' 'C:\Users\golub\OneDrive\Документы\ChatGPT\Labs\corporate-software-systems-lessons\result\golubiev-bohdan\lab-04-billing-golubiev.md'`
> - Wrote `./corporate-software-systems-lessons/result/golubiev-bohdan/lab-04-billing-golubiev.md` (+1 -1)
>
> </details>

</details>

Додав до [lab-04-billing-golubiev.md](./corporate-software-systems-lessons/result/golubiev-bohdan/lab-04-billing-golubiev.md) усі сім відповідей, реквізити студента й асистента та дату у форматі `2026-11-28`.

Оновив самооцінку: **етап 5 переважно виконано**. Перед здачею лишилося додати посилання на діалог або його експорт; інфраструктурні погодження зазначені як відкриті питання проєкту.
