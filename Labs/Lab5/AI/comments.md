# TableFlow: Аналітичні коментарі та звіт аудиту архітектури (Lab5)

**Автор аналізу:** AI Assistant  
**Проєкт:** TableFlow — система управління посадкою гостей, замовленнями та взаємодією залу і кухні  
**Лабораторна робота 5:** «Архітектура (UML Component Diagram)»  
**Дата аудиту:** 02.12.2026 (Ітерація 1 — повна верифікація за [`Labs/Lab5/task.md`](../task.md), наскрізне трасування `Lab1`–`Lab4`, пошук серйозних порушень, розбіжностей та альтернативних рішень)

---

## 1. Оригінальний промпт, умови перевірки та контекст

### 1.1. Запит автора

> _«проверь, все ли выполнены требования в Labs/Lab5 (задания возможно найти в Labs/Lab5/task.md). DEFENSE пишется отдельно и не публикуется в гитхаб. Также схемы рисуются в самом конце, если всё сделанно правильно. Найди серьезные нарушения и расхождения. Детально всё опиши и обоснуй. Предложи альтернативные варианты решения. добавь всё в AI/»_

### 1.2. Контекст і правила перевірки (`DoD §1`)

- **Джерело вимог:** [`Labs/Lab5/task.md`](../task.md) (рядки 1–13) та [`Labs/Lab5/README.md`](../README.md).
- **`DEFENSE.md`:** готується автором окремо поза GitHub — його відсутність у репозиторії є штатною.
- **Діаграма та рендер у `Labs/Lab5/models/`:** створюються **в самому кінці**, лише після усунення всіх критичних і серйозних порушень у [`Labs/Lab5/spec.md`](../spec.md).
- **Роль AI (`DoD §1`, [`task.md#L13`](../task.md#L13)):** AI виконує аудит, трасування, пошук прогалин і пропонує альтернативні варіанти та уточнювальні питання; файли [`spec.md`](../spec.md) і `DEFENSE.md` автор редагує власноруч.
- **Артефакти попередніх робіт для наскрізного трасування ([`task.md#L8`](../task.md#L8)):**
  - **Дані (`Lab1`):** ER-модель [`base_model.mmd`](../../Lab1/models/base_model.mmd) та [`spec.md`](../../Lab1/spec.md);
  - **Вимоги (`Lab2`):** [`spec.md`](../../Lab2/spec.md), [`requirements.md`](../../Lab2/requirements.md) (`REQ1–REQ27`, `US1.1–US4.5`, `NFR §6.1–§6.5`), Use Case діаграми та Gherkin-сценарії ([`orders_operations.feature`](../../Lab2/features/orders_operations.feature), [`pay_system.feature`](../../Lab2/features/pay_system.feature), [`communication.feature`](../../Lab2/features/communication.feature));
  - **Взаємодія (`Lab3`):** Sequence-діаграми та [`spec.md`](../../Lab3/spec.md) (Сценарії 1–7);
  - **Процес (`Lab4`):** Activity-діаграма [`uc1_1_table_reservation_activity.mmd`](../../Lab4/models/uc1_1_table_reservation_activity.mmd) та [`spec.md`](../../Lab4/spec.md).

---

## 2. Зведена перевірка виконання вимог `Labs/Lab5/task.md`

### 2.1. Що вже виконано коректно (сильні сторони чернетки `spec.md`)

- **Точне збереження моделі даних `Lab1`:** у [`spec.md`](../spec.md#L26) та [`spec.md`](../spec.md#L85) враховано всі 7 таблиць базової ER-моделі (`USERS`, `ROLES`, `TABLE`, `RESERVATION`, `ORDER`, `MENU_ITEM`, `MENU_ORDER`), включно зі зв'язком `RESERVATION — ORDER` (Pre-order через `OrderService -> IReservationRepo`).
- **Узгодженість із технологічним стеком `Lab2` (NFR §6.5):** обрано `FastAPI`, `PostgreSQL`, `Redis`, `OAuth 2.0 / JWT`, `Apple Pay / Google Pay`, `NotificationService (Push/SMS)`.
- **Наслідування рішень `Lab4`:** збережено транзакції `SERIALIZABLE` для бронювань, обмежений таймаут `5 с` та постановку невдалих сповіщень у чергу `retry` у Redis без скасування бронювання.
- **Покрито базові шари з [`task.md#L6`](../task.md#L6):** у `spec.md` виділено UI, API/Backend, 4 сервіси бізнес-логіки, Data Access (ORM), БД та 3 зовнішні інтеграції, а також задано первинний перелік `provided / required` інтерфейсів і залежностей.

### 2.2. Матриця відповідності вимогам [`Labs/Lab5/task.md`](../task.md)

| Вимога з `Labs/Lab5/task.md` | Статус | Детальна оцінка / Що блокує оцінку «відмінно» |
| :--- | :--- | :--- |
| **1. `spec.md`: модулі (`UI`, `API`, сервіси, `Data Access`, БД) + зовнішні інтеграції** ([`task.md#L6`](../task.md#L6)) | **Потребує серйозних правок** | 1) `PostgreSQL` і `Redis` помилково злито в один компонент у §4.<br>2) 4 різні клієнтські застосунки (`Client/Guest App`, `Admin Panel`, `Waiter Tablet/POS`, `Kitchen KDS`) зведено всередину `ClientApp`, забуто гостьовий режим `GUEST` (`REQ11`).<br>3) Відсутній споживач черги `retry` і таймер нагадувань `REQ8` (черга без воркера — «чорна діра»).<br>4) Порушено шаруватість (`FastAPI Backend` напряму звертається до `IUserRepo` в обхід сервісів). |
| **2. Чітка межа системи (`System Boundary`)** ([`task.md#L3`](../task.md#L3), [`#L8`](../task.md#L8), [`#L11`](../task.md#L11)) | **Не виконано (критично)** | У [`spec.md#L11`](../spec.md#L11) стоїть незаповнений `<!-- TODO -->`. Не розмежовано внутрішній контур `TableFlow` і зовнішнє середовище (включно з уточненням статусу `OAuth` та `POS`). |
| **3. Обраний декларативний синтаксис (`PlantUML component / Mermaid`)** ([`task.md#L3`](../task.md#L3)) | **Не виконано / помилка (критично)** | Не зазначено інструмент (`PlantUML component` чи `Mermaid`), а у [`spec.md#L9`](../spec.md#L9) допущено **фактичну помилку**: написано *«Вже використовувався цей тип діаграми у минулих лабах»* (у `Lab1`–`Lab4` не було Component Diagram). |
| **4. `Provided / Required` інтерфейси визначені коректно** ([`task.md#L3`](../task.md#L3), [`#L8`](../task.md#L8), [`#L11`](../task.md#L11)) | **Потребує серйозних правок** | 1) Невірна назва `INotificationClient` як `provided`-інтерфейсу зовнішнього сервісу.<br>2) Вендорна прив'язка імен (`IPostgreSQL`, `IRedis*`) і змішування `publish`/`subscribe` в одному `IRedisEvents`.<br>3) Пропущені критичні `required`-інтерфейси у `PaymentService`, `KitchenService`, `ReservationService`, `OrderService` та `FastAPI Backend`. |
| **5. Залежності коректні та без семантичних помилок UML** ([`task.md#L3`](../task.md#L3), [`#L11`](../task.md#L11)) | **Містить UML-помилку (критично)** | У [`spec.md#L82`](../spec.md#L82) написано `OrderService / KitchenService -> Redis -> FastAPI Backend` — підміна **архітектурної залежності** на **потік даних** (на діаграмі утворює хибний цикл залежностей!). |
| **6. Аудит: трасування кожного компонента/залежності до `Lab1`–`Lab4` + Топ-3 розбіжності** ([`task.md#L8`](../task.md#L8), [`#L11`](../task.md#L11)) | **Виконано в `AI/` (вимагає правок у `spec.md`)** | Повну матрицю трасування та Топ-3 розбіжності сформовано в Розділах 4–5 цього звіту. Виявлено суттєві розриви трасування (див. Порушення №3–№5). |
| **7. Компонентна модель + рендер у `models/`** ([`task.md#L3`](../task.md#L3), [`#L7`](../task.md#L7)) | **Наступний етап (заблоковано)** | Створюється в самому кінці після закриття Порушень №1–№6 у `spec.md`. |
| **8. `DEFENSE.md`** ([`task.md#L9`](../task.md#L9)) | **Поза GitHub (штатно)** | Готується автором окремо. |

> **Загальний вердикт:** **Специфікація [`Labs/Lab5/spec.md`](../spec.md) ще НЕ готова до побудови UML Component Diagram.** У тексті є **4 критичні** та **3 серйозні** порушення, а також копіпаст із `Lab4` у [`Labs/Lab5/README.md`](../README.md).

---

## 3. Детальний розбір серйозних порушень, розбіжностей та альтернативні варіанти вирішення

### Порушення №1 (Критичне, пряме порушення `task.md#L3, L8`): Порожня `System Boundary` (`<!-- TODO -->`), не вказаний синтаксис і фактична помилка в §1 (`spec.md`, рядки 8–11)

- **Де:** [`Labs/Lab5/spec.md`](../spec.md#L8-L11).
- **У чому полягає порушення та обґрунтування:**
  1. **Відсутня межа системи:** рядок 11 містить `**System Boundary:** <!-- TODO -->`, хоча [`task.md#L8`](../task.md#L8) прямо вимагає: _«межа системи чітка»_. Без явного визначення межі `TableFlow System` неможливо коректно відокремити внутрішні компоненти від зовнішніх акторів і провайдерів на діаграмі.
  2. **Фактична помилка (рядок 9):** написано _«Обраний формат діаграми: UML Component Diagram. Вже використовувався цей тип діаграми у минулих лабах»_. Це **не відповідає дійсності**: у `Lab1` була `ER Diagram`, у `Lab2` — `Use Case Diagram`, у `Lab3` — `Sequence Diagram`, у `Lab4` — `Activity Diagram`. `UML Component Diagram` застосовується **вперше** (у минулих лабах використовувався інструмент `Mermaid`, а не цей тип діаграми).
  3. **Не обрано декларативний синтаксис із [`task.md#L3`](../task.md#L3):** не зафіксовано вибір між `PlantUML component` та `Mermaid`. Важливий інженерний нюанс: `PlantUML component` нативно підтримує стандарт UML 2.5 («кулька-гніздо» `()-` / `-(`, рамки `System Boundary`, стереотипи), тоді як `Mermaid` не має нативної UML Component-нотації (емулюється через `flowchart` / `subgraph` і вузли `<<interface>>`), але нативно рендериться GitHub.
- **Альтернативні варіанти вирішення:**
  - **Варіант 1A (Рекомендований для максимальної точності UML 2.5 — `PlantUML component`):**
    - Зафіксувати в §1: *«Обраний формат: UML Component Diagram у декларативному синтаксисі PlantUML (`component`), оскільки він нативно підтримує стандартні provided/required-інтерфейси (`lollipop/socket`), чітку рамку `System Boundary` та стереотипи компонентів»* (після створення `.puml` обов'язково додати рендер `.svg`/`.png` у `models/`).
    - Заповнити **`System Boundary`**:
      - **Усередині системи TableFlow:** клієнтські застосунки (UI), `FastAPI Backend`, сервіси бізнес-логіки (+ фоновий воркер), `Data Access (ORM)`, а також керовані сховища `PostgreSQL 16` і `Redis 7`.
      - **Поза межами системи TableFlow:** людські актори (`Client`, `Guest`, `Admin`, `Waiter`, `Chef`) та зовнішні інтеграції (`OAuth 2.0 Identity Provider`, `Payment Gateway` — Apple Pay / Google Pay / еквайринг, `NotificationService` — Push/SMS шлюз).
  - **Варіант 1B (Єдиний стек із `Lab1`–`Lab4` — `Mermaid`):**
    - Зафіксувати в §1: *«Обраний формат: UML Component Diagram у декларативному синтаксисі Mermaid (`flowchart` із `subgraph` для межі системи та явними вузлами `<<interface>>`), оскільки інструмент Mermaid використовувався в `Lab1`–`Lab4` та нативно рендериться на GitHub»* (виправивши хибне речення в рядку 9).
    - Заповнити **`System Boundary`** аналогічно до Варіанту 1A.

---

### Порушення №2 (Критичне, порушення семантики UML Component Diagram): Зворотна стрілка залежності `Redis -> FastAPI Backend`, злиття `PostgreSQL / Redis` та об'єднання 4 застосунків під `ClientApp` (`spec.md`, §2 та §4)

- **Де:** [`Labs/Lab5/spec.md`](../spec.md#L16-L20), [`L45-L46`](../spec.md#L45-L46), [`L65-L66`](../spec.md#L65-L66), [`L82`](../spec.md#L82).
- **У чому полягає порушення та обґрунтування:**
  1. **Помилка напряму залежності (підміна dependency на data flow, рядок 82):**
     У розділі `Основні залежності` написано: `OrderService / KitchenService -> Redis -> FastAPI Backend`.
     У UML Component Diagram стрілка залежності (`A ..> B` або `required -> provided`) означає **«компонент A використовує інтерфейс компонента B»**, а **не** траєкторію руху повідомлень! `Redis` нічого не знає про `FastAPI Backend` і не може від нього залежати. Насправді **і** доменні сервіси (видавці — *publishers*), **і** `FastAPI Backend` (підписник — *subscriber* для доставки подій у WebSocket) **залежать від `Redis`**. Буквальний перенос рядка 82 на схему створює **хибний цикл залежностей** `FastAPI Backend -> OrderService -> Redis -> FastAPI Backend`.
  2. **Злиття двох незалежних сховищ в один компонент (`PostgreSQL / Redis`, рядки 65–66):**
     `PostgreSQL 16` (реляційна ACID-СУБД із транзакціями `SERIALIZABLE`) і `Redis 7` (in-memory Pub/Sub брокер, черга `retry`, кеш, сесії) — це **два окремі компоненти** з різними протоколами, різними споживачами й різними сценаріями відмов. Об'єднання їх в один компонент ламає граф залежностей (виглядає так, ніби `Data Access (ORM)` залежить від `Redis`, а `OrderService` звертається до `PostgreSQL` в обхід ORM).
  3. **Некоректне групування 4 клієнтських застосунків під `ClientApp` та втрата режиму `GUEST` (рядки 16–20, 45–46):**
     У [`Lab2/spec.md`](../../Lab2/spec.md#L8-L12) та [`Lab2/requirements.md`](../../Lab2/requirements.md#L161-L195) визначено 4 різні клієнтські платформи:
     - `Client / Guest App` (iOS/Android на React Native + вебсайт — **включно з неавторизованим `GUEST` для Takeaway `REQ11`, якого взагалі немає у `Lab5/spec.md`!**);
     - `Admin Web Panel` (десктоп Windows 10+ / Linux / macOS);
     - `Waiter App` (планшет iOS / стаціонарний POS-термінал у залі);
     - `Kitchen Display System (KDS)` (сенсорні екрани + настінні ТВ-монітори).
     У рядках 16–20 адмін-панель, планшет офіціанта й екран кухні вкладені всередину `ClientApp (iOS, Android, Web)`, що суперечить `Lab2`.
- **Альтернативні варіанти вирішення:**
  - **Варіант 2A (Рекомендований — повна й чиста декомпозиція):**
    - Розділити `PostgreSQL 16` (`provided: ISQLDatabase`) і `Redis 7` (`provided: IEventPublisher`, `IEventSubscriber`, `IRetryQueue`, `ICacheAndSessions`) на **2 окремі компоненти**.
    - Виправити рядок 82 на дві правильні залежності:
      - `OrderService / KitchenService / ReservationService / PaymentService -> Redis (IEventPublisher)`: публікація подій реального часу;
      - `FastAPI Backend -> Redis (IEventSubscriber)`: підписка на події для розсилки через `IWebSocketEvents`.
    - У пакеті `UI / Presentation Layer` показати **4 окремі компоненти**: `Client & Guest App (iOS/Android/Web)`, `Admin Web Panel`, `Waiter App (Tablet/POS)`, `Kitchen Display System (KDS)`.
  - **Варіант 2B (Компактний UI за обов'язкового виправлення БД і стрілок):**
    - Обов'язково розділити `PostgreSQL` і `Redis` та виправити напрями залежностей `-> Redis`.
    - У шарі UI об'єднати клієнтів у **2 компоненти**: `Client & Guest App (Mobile / Web)` та `Staff & Kitchen Apps (Admin Panel, Waiter POS, KDS)`.

---

### Порушення №3 (Критичне — Архітектурна «чорна діра» та розрив трасування з `Lab3` Сценарієм 7 і `Lab4`): Немає споживача черги `IRedisQueue` (`retry`) і тригера нагадувань `REQ8` (`spec.md`, §2–§4)

- **Де:** [`Labs/Lab5/spec.md`](../spec.md#L24-L28), [`L33`](../spec.md#L33), [`L50-L52`](../spec.md#L50-L52), [`L80`](../spec.md#L80).
- **У чому полягає порушення та обґрунтування:**
  1. **Черга без споживача (Black-Hole Queue):** у рядках 52 і 80 `ReservationService` записує невдалі сповіщення у `Redis` (`IRedisQueue`) при таймауті 5 с або збої `NotificationService`. Проте жоден компонент у `Lab5` **не читає `IRedisQueue`** і не виконує повторне надсилання! На архітектурній діаграмі черга лише з продюсером і без консюмера — це критичний дефект проєктування.
  2. **Не покрито `REQ8` / `Lab3` Сценарій 7 (`Завчасне нагадування про бронювання`):** у [`Lab3/spec.md`](../../Lab3/spec.md#L176-L194) Сценарій 7 ініціюється **системним таймером**, який періодично перевіряє `upcomingReservations` і надсилає `sendReminder`. У `Lab5/spec.md` немає жодного планувальника (`Scheduler / Background Worker`), хоча в рядку 33 згадано *«нагадування»*.
- **Альтернативні варіанти вирішення:**
  - **Варіант 3A (Рекомендований — додати `NotificationWorker / Scheduler`):**
    - Додати компонент **`NotificationWorker / Scheduler`** (фоновий обробник):
      - `required`: `IRedisQueue` (вичитування `retry`-задач), `IReservationRepo`, `ITableRepo` (вибірка найближчих бронювань за таймером `REQ8`), `INotificationAPI` (повторна доставка Push/SMS і нагадування через `NotificationService`).
    - Перевага: замикає обидва сценарії (`Lab4` retry + `Lab3` Сценарій 7), не блокує HTTP-воркери FastAPI.
  - **Варіант 3B (Без додаткового компонента):**
    - Явно вказати в §2 і §4, що `ReservationService` містить внутрішній фоновий планувальник (`Scheduler / Retry Consumer`), який одночасно пише й вичитує `IRedisQueue` та за таймером запускає `REQ8`. (Мінус: змішує синхронну бізнес-логіку з фоновою інфраструктурою).

---

### Порушення №4 (Критичне — Прямі розриви трасування з `Lab1`–`Lab3`): Пропущені залежності у 4 сервісах бізнес-логіки та неповна модель оплат (`spec.md`, §3–§4)

- **Де:** [`Labs/Lab5/spec.md`](../spec.md#L33-L35), [`L50-L61`](../spec.md#L50-L61), [`L78-L84`](../spec.md#L78-L84).
- **У чому полягає порушення та обґрунтування (4 конкретні розходження з `Lab1`–`Lab3`):**
  1. **`PaymentService` не покриває `REQ18`, `REQ19`, `REQ20`, `REQ21`:**
     - За [`Lab2/requirements.md#L57`](../../Lab2/requirements.md#L57) (`REQ19`) і [`pay_system.feature#L23-L28`](../../Lab2/features/pay_system.feature#L23-L28), після розрахунку офіціантом у залі система має **перевести стіл у статус `FREE`** (`TABLE`) і синхронізувати карту залу за `p95 ≤ 500 мс` (NFR §6.2). Зараз `PaymentService` має лише `IOrderRepo, IPaymentGateway` — **бракує `ITableRepo` (або `IReservationService`) та `IRedisEvents`**.
     - У §3 (рядок 35) описано тільки успішне `COMPLETED` і **пропущено відхилення/таймаут шлюзу (`REQ18`)** (замовлення лишається відкритим для повторної спроби або іншого способу оплати).
     - У рядку 35 `POS` злито з онлайн-шлюзом `Apple Pay / Google Pay`, хоча за `Lab2` (`spec.md#L10, L16`, `REQ19`–`REQ21`) онлайн-шлюз використовується для безготівкової онлайн-оплати, тоді як оплату готівкою в залі / Takeaway за цифровим кодом (`REQ20`) та списання подарункового сертифіката (`REQ21`) фіксує внутрішній `PaymentService` (а `POS` потребує уточнення: локальний термінал офіціанта / еквайринг).
  2. **`KitchenService` не покриває `REQ24` (сповіщення про готовність через `NotificationService`):**
     - За [`Lab2/requirements.md#L67`](../../Lab2/requirements.md#L67) (`REQ24`) і [`communication.feature#L12-L16`](../../Lab2/features/communication.feature#L12-L16), зміна статусу на «Готово» ініціює сповіщення офіціанту або гостю Takeaway **через `Notification Service`**.
     - Зараз `KitchenService` має лише `IOrderRepo, IMenuRepo, IRedisEvents` без доступу до `NotificationService`, а в §3 (рядок 33) про сповіщення готовності не згадано. Також у §2 не зазначено розрахунок денної статистики кухні (`REQ27`).
  3. **`ReservationService` не може синхронізувати карту залу в реальному часі (`REQ6`, `REQ7`, `Lab3` Сценарій 6):**
     - У [`Lab3/spec.md#L153`](../../Lab3/spec.md#L153) та [`Lab2/requirements.md#L177`](../../Lab2/requirements.md#L177) зміна статусів столів при бронюванні, скасуванні та посадці живої черги синхронізується для всього персоналу за `p95 ≤ 500 мс`. У `Lab5` `ReservationService` має лише `IRedisQueue`, але **не має `IRedisEvents`** (`IEventPublisher`).
  4. **`OrderService` не має `ITableRepo` (`Lab1` зв'язок `ORDER — TABLE` та `REQ23`):**
     - За [`Lab1/base_model.mmd#L16`](../../Lab1/models/base_model.mmd#L16) `ORDER }o--o{ TABLE : "occupies (dine in)"`, а за `REQ23` на кухні відображається номер столу. Без `ITableRepo` `OrderService` не може перевірити статус столу (`OCCUPIED`) і прив'язати до нього `DINE_IN` замовлення.
- **Альтернативні варіанти вирішення:**
  - **Варіант 4A (Рекомендований — повне покриття + єдиний диспетчер сповіщень):**
    - Додати `ITableRepo` до `OrderService` і `PaymentService`; додати `IEventPublisher` (`Redis`) до `ReservationService` і `PaymentService`.
    - Надсилання зовнішніх Push/SMS від `ReservationService` (`REQ4`, `REQ5`, `REQ8`) та `KitchenService` (`REQ24`) уніфікувати через внутрішній **`NotificationDispatcher / NotificationWorker`** (єдина логіка таймауту 5 с та `retry`-черги `IRedisQueue` без дублювання коду).
    - У §3 доповнити `Payment Gateway` обробкою відхилення/таймауту (`REQ18`) і чітко розділити онлайн-еквайринг від внутрішньої фіксації готівки/коду/сертифіката (`REQ19`–`REQ21`).
  - **Варіант 4B (Точкове доповнення 4 сервісів без фасаду сповіщень):**
    - Додати відсутні `required`-інтерфейси безпосередньо в кожен із 4 сервісів (`PaymentService: + ITableRepo, + IEventPublisher`; `ReservationService: + IEventPublisher`; `OrderService: + ITableRepo`; `KitchenService: + INotificationAPI` або публікація в `IRedisQueue`) і доповнити описи в §3.

---

### Порушення №5 (Серйозне — Порушення шаруватості та розходження з `Lab1`–`Lab2` щодо авторизації й NFR): Обхід сервісного шару (`FastAPI -> IUserRepo`), неузгодженість зовнішнього `OAuth` із `Lab2`, забуті `bcrypt`, `GUEST`, `HTTP 429` кеш і `Audit Log` (`spec.md`, §2–§4)

- **Де:** [`Labs/Lab5/spec.md`](../spec.md#L22), [`L37`](../spec.md#L37), [`L47-L49`](../spec.md#L47-L49), [`L75-L76`](../spec.md#L75-L76).
- **У чому полягає порушення та обґрунтування:**
  1. **Порушення шаруватої архітектури (Layering Violation):** `FastAPI Backend` звертається до `Reservation/Order/Payment/Kitchen` через сервісний шар, але для авторизації **пробиває сервісний шар наскрізь** і напряму викликає `Data Access (ORM)` (`IUserRepo`, рядки 49, 76) та зовнішній `OAuth` (`IOAuthProvider`, рядки 49, 75). Через це інтеграції зі зовнішніми API розкидані між двома шарами (`API` та `Services`).
  2. **Розбіжність трасування з `Lab1` та `Lab2`:**
     - У [`Lab2/spec.md#L14-L17`](../../Lab2/spec.md#L14-L17) (`Зовнішні системи`) вказано лише 2 зовнішні системи (`Payment` та `Notification Service`), а `OAuth 2.0 / JWT` + `bcrypt` зафіксовані в [`Lab2/requirements.md#L169`](../../Lab2/requirements.md#L169) (NFR §6.1). Додавання зовнішнього `OAuth 2.0 Identity Provider` у `Lab5` — коректне архітектурне уточнення (і прямо підтримане [`task.md#L3`](../task.md#L3)), але воно **має бути явно зафіксоване в аудиті як розбіжність/уточнення відносно `Lab2`**, а також узгоджене з локальною автентифікацією (`USERS.password_hash` із `Lab1`, `bcrypt` із `Lab2`) та анонімним режимом `GUEST` (`REQ11`, `client_id = NULL`).
  3. **Пропущені NFR-компоненти з `Lab2` (§6.3, §6.5):**
     - `FastAPI Backend` відповідає за «контроль навантаження» (`HTTP 429` при > 500 сесій / 200 RPS) та сесії/кеш меню (`Redis 7 (кешування, сесії, WebSocket)` у [`Lab2/requirements.md#L203`](../../Lab2/requirements.md#L203)), але **не має інтерфейсу до Redis** для rate limiting / кешу / сесій (лише `IRedisEvents`).
     - Не відображено **журнал критичних операцій (`Audit Log`, `Lab2` NFR §6.3):** запис ручних скасувань броні, змін статусів столів і редагувань замовлень за `p95 ≤ 50 мс` із зберіганням 365 днів.
- **Альтернативні варіанти вирішення:**
  - **Варіант 5A (Рекомендований — додати `AuthService` + NFR-інтерфейси):**
    - Виділити **`AuthService`** у шарі бізнес-логіки (`provided: IAuthService`; `required: IUserRepo, IOAuthProvider, ICacheAndSessions`): обробляє як `OAuth 2.0`, так і локальний вхід за `bcrypt`, видає JWT (15 хв) і перевіряє ролі RBAC (`HTTP 403`). `FastAPI Backend` звертається виключно до сервісів + використовує `ICacheAndSessions` (`Redis`) для rate limiting (`HTTP 429`) і кешу меню та дозволяє анонімні маршрути `GUEST` (Takeaway). Коротко зафіксувати `Audit Logger` (модуль/таблиця або структуроване журналювання).
  - **Варіант 5B (Спрощений — зберегти 4 доменні сервіси):**
    - Не вводити `AuthService`, але явно задокументувати в §2 і §4, що `FastAPI Backend` містить крос-зрізні middleware (`Auth/RBAC`, `Rate Limiter HTTP 429`, `Audit Logger`), обґрунтувати прямий виклик `IUserRepo` як легковагий шар автентифікації, дописати підтримку `bcrypt` і `GUEST`, та додати `FastAPI Backend -> Redis (IRedisCache)` для rate limiting і сесій.

---

### Порушення №6 (Серйозне — Помилки контрактів інтерфейсів та суперечність між §3 і §4): Невірне ім'я `INotificationClient`, вендорні інтерфейси та неузгодженість суб'єктів виклику (`spec.md`, §3–§4)

- **Де:** [`Labs/Lab5/spec.md`](../spec.md#L33-L37), [`L62-L70`](../spec.md#L62-L70), [`L78-L85`](../spec.md#L78-L85).
- **У чому полягає порушення та обґрунтування:**
  1. **Помилка ролі в назві інтерфейсу (рядок 68):** `NotificationService (provided: INotificationClient)`. Суфікс `Client` описує **клієнта-споживача**, а не інтерфейс, який *надає* зовнішній сервіс (для інших зовнішніх сервісів використано коректні назви провайдера: `IPaymentGateway`, `IOAuthProvider`).
  2. **Вендорна прив'язка імен та змішування Pub/Sub (`IPostgreSQL`, `IRedisQueue`, `IRedisEvents`):** інтерфейс у UML задає абстрактний контракт, а конкретну реалізацію несе ім'я компонента (`PostgreSQL 16`, `Redis 7`). Крім того, один `IRedisEvents` приховує дві протилежні ролі: публікацію подій (сервіси) і підписку на події (`FastAPI Backend`).
  3. **Внутрішня суперечність між §3 і §4:** у §3 написано _«Backend звертається до NotificationService»_ (рядок 33) і _«Backend викликає оплату»_ (рядок 35), а в §4 ці зовнішні API викликають **`ReservationService`** (рядки 52, 79) та **`PaymentService`** (рядки 58, 83), тоді як `FastAPI Backend` не має цих `required`-інтерфейсів.
  4. **Неявне покриття `ROLES` і `MENU_ORDER`:** у рядку 26 вказано 7 таблиць, у рядку 63 — 5 репозиторіїв (`IUserRepo, ITableRepo, IReservationRepo, IOrderRepo, IMenuRepo`). Варто явно уточнити в дужках, що `IUserRepo` покриває `USERS + ROLES`, а `IOrderRepo` — `ORDER + MENU_ORDER`.
- **Альтернативні варіанти вирішення:**
  - **Варіант 6A (Чистий UML / Dependency Inversion):** перейменувати `INotificationClient` → `INotificationAPI`, `IPostgreSQL` → `ISQLDatabase`, `IRedisQueue` → `IRetryQueue`, `IRedisEvents` → `IEventPublisher` + `IEventSubscriber`; синхронізувати суб'єкти в §3 з §4; дописати відповідність таблиць у `Data Access`.
  - **Варіант 6B (Прагматичний):** обов'язково виправити `INotificationClient` → `INotificationAPI`, розділити `publish`/`subscribe` для Redis і вирівняти §3 з §4, залишивши технологічні назви `IPostgreSQL` / `IRedisQueue` для наочності (з поясненням у `DEFENSE.md`).

---

### Порушення №7 (Організаційне, документаційне та стилістичне): Копіпаст `Lab4` у `Labs/Lab5/README.md`, відсутність розділу посилань і дрібні огріхи (`README.md`, `spec.md`)

- **Де:** [`Labs/Lab5/README.md`](../README.md#L9-L15) та [`Labs/Lab5/spec.md`](../spec.md).
- **У чому полягає порушення:**
  1. У [`Labs/Lab5/README.md#L10-L13`](../README.md#L10-L13) лишився копіпаст із `Lab4`: корінь дерева підписаний **`Lab4`**, `models/` — `# Діаграма обраної нотації`, `spec.md` — `# Специфікація процесу` (має бути `Lab5`, `# Компонентна діаграма (UML Component Diagram)`, `# Специфікація архітектури системи`).
  2. У [`Labs/Lab5/spec.md`](../spec.md) немає розділу **«Посилання на артефакти»** (`Lab1`–`Lab4`), який був у всіх попередніх роботах, і не зафіксовано обраний архітектурний стиль (**шаруватий модульний моноліт** — ідеально підходить під `150–500` сесій і транзакції `SERIALIZABLE`).
  3. Стилістичні та форматні огріхи в `spec.md`: *«Redis для надсилання retry»* (рядок 28 — некоректне формулювання, Redis зберігає чергу `retry` і транслює Pub/Sub події); `5сек` → `5 с` (рядки 33, 80); *«записується в логи»* → *«фіксується в журналі (логах)»* (рядок 33); шаблонний заголовок *«Інші зовнішні сервіси (OAuth)»* → `OAuth 2.0 Identity Provider` (рядок 37); змішані маркери `*` і `-` (рядки 68–70).
- **Альтернативні варіанти вирішення:**
  - **Варіант 7A:** виправити `README.md`, вичитати стиль у `spec.md`, додати стисле речення про модульний моноліт у §1 і розділ «5. Посилання на артефакти».
  - **Варіант 7B:** мінімально виправити `README.md`, огріхи й додати посилання у `spec.md`, а обґрунтування вибору модульного моноліту перенести в `DEFENSE.md`.

---

## 4. Матриця трасування компонентів і залежностей (`Lab5` ↔ `Lab1`–`Lab4`)

> Виконання вимоги [`Labs/Lab5/task.md#L8`](../task.md#L8): _«кожен компонент/залежність трасується до попередніх моделей (дані, вимоги, взаємодія, процес)»_.

### 4.1. Трасування компонентів

| Компонент у `Lab5/spec.md` | `Lab1` (Дані) | `Lab2` (Вимоги / UC / NFR) | `Lab3` (Взаємодія / Sequence) | `Lab4` (Процес / Activity) | Статус трасування |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **UI (`ClientApp`, адмін-панель, офіціант, кухня)** | Актори `USERS` (`ROLES`), `GUEST` (Сценарій 2) | `US1.1–US4.5`, NFR §6.1–§6.4 (4 типи пристроїв), `REQ11` (Guest) | `ClientApp` (Сценарії 1–6) | Доріжка `Client / Admin (ClientApp)` | **Частково:** злито 4 пристрої в `ClientApp`, втрачено `GUEST` |
| **FastAPI Backend (API)** | — (шар входу) | NFR §6.1 (`OAuth/JWT`), §6.3 (`HTTP 403`, `Audit`), §6.5 (`FastAPI`, `HTTP 429`, `WebSocket`) | Точка входу API перед `ReservationService` | NFR-правило `HTTP 429 / timeout` | **Частково:** обхід сервісів до `IUserRepo`, немає `Redis` cache/rate-limit та `Audit` |
| **ReservationService** | `RESERVATION`, `TABLE` | `REQ1–REQ8`, `US1.1–US1.4`, `UC1_1–UC1_8`, NFR `SERIALIZABLE` | `ReservationService` (Сценарії 1–7) | Доріжка `ReservationService` (`SERIALIZABLE`, `fork/join`, `5 с`, `retry`) | **Частково:** бракує `IRedisEvents` (Сценарій 6) і споживача `retry`/таймера `REQ8` (Сценарій 7) |
| **OrderService** | `ORDER`, `MENU_ORDER`, `MENU_ITEM`, `RESERVATION` (Pre-order), **`TABLE`** (`occupies`) | `REQ9–REQ15`, `US2.1–US2.6`, `UC2_1–UC2_6` | Поза фокусом `Lab3` (суміжний домен) | Поза фокусом `Lab4` | **Частково:** бракує `ITableRepo` (`Lab1` зв'язок `ORDER — TABLE`, `REQ23`) |
| **PaymentService** | `ORDER` (`status = COMPLETED`), **`TABLE`** (`status = FREE`) | `REQ16–REQ21`, `US3.1–US3.5`, `UC3_1–UC3_5` | Поза фокусом `Lab3` | Поза фокусом `Lab4` | **Неповно:** бракує `ITableRepo`, `IRedisEvents` (`REQ19`), обробки `REQ18`–`REQ21` |
| **KitchenService** | `ORDER`, `MENU_ITEM`, `MENU_ORDER` | `REQ14`, `REQ15`, `REQ22–REQ27`, `US4.1–US4.5` | Поза фокусом `Lab3` | Поза фокусом `Lab4` | **Частково:** бракує виходу на `NotificationService` (`REQ24`), не згадано `REQ27` |
| **Data Access (ORM)** | Усі 7 таблиць (`USERS`, `ROLES`, `TABLE`, `RESERVATION`, `ORDER`, `MENU_ITEM`, `MENU_ORDER`) | NFR §6.5 (`SERIALIZABLE`, `PostgreSQL 16`) | Звернення до `RESERVATION`, `TABLE` (Сценарії 1–7) | Транзакція `SERIALIZABLE` (`CONFIRMED` + `RESERVED`) | **Добре:** варто уточнити мапування `ROLES` і `MENU_ORDER` |
| **PostgreSQL / Redis** *(потребує розділення)* | 7 таблиць у `PostgreSQL` | NFR §6.5: `PostgreSQL 16` + `Redis 7 (кешування, сесії, WebSocket)` | Сутнісні таблиці `RESERVATION`, `TABLE` | БД + черга `retry` у Redis | **Помилка моделювання:** два сховища злито в один компонент |
| **NotificationService** *(зовнішній)* | Поза базовою ER-моделлю (`Lab2/spec.md` §5) | `Lab2/spec.md` §1 (`Push/SMS`), `REQ4`, `REQ5`, `REQ8`, `REQ24` | `NotificationService` (Сценарії 1, 2, 5, 7) | Доріжка `NotificationService` (`Send Signal`, `confirmationSent`) | **Потребує правок:** `INotificationClient` → `INotificationAPI`, додати `REQ24` |
| **Payment Gateway** *(зовнішній)* | Поза базовою ER-моделлю (`Lab2/spec.md` §5, фіксація в `ORDER.status`) | `Lab2/spec.md` §1 (`Apple Pay / Google Pay`), `REQ16–REQ18`, NFR `TLS 1.3 / PCI DSS` | Поза фокусом `Lab3` | Поза фокусом `Lab4` | **Частково:** не описано відмову `REQ18` і не розмежовано `POS`/готівку |
| **OAuth** *(зовнішній)* | `USERS` (`password_hash`), `ROLES` | NFR §6.1 (`OAuth 2.0 / JWT`, `bcrypt`); **у `Lab2/spec.md` §1 не винесено як зовнішню систему** | Авторизовані `Client`/`Admin` | Авторизований `Client`/`Admin` | **Уточнення/розбіжність:** зафіксувати як розширення `Lab2` §1 + додати локальний `bcrypt` |

### 4.2. Трасування залежностей (`spec.md`, рядки 74–85)

| Залежність у `Lab5/spec.md` | Трасування (`Lab1`–`Lab4`) | Статус / Проблема |
| :--- | :--- | :--- |
| `UI -> FastAPI Backend` | `Lab2` (усі UC + WebSocket NFR), `Lab3` (Сценарії 1–6), `Lab4` | Коректно (додати `GUEST` та розділити UI-клієнти) |
| `FastAPI Backend -> OAuth` | `Lab2` NFR §6.1 (`OAuth 2.0 / JWT`) | Порушує шаруватість (краще через `AuthService`) |
| `FastAPI Backend -> Data Access (ORM)` | `Lab1` (`USERS`, `ROLES`), `Lab2` NFR §6.3 (RBAC) | Порушує шаруватість (обхід сервісного шару) |
| `FastAPI Backend -> Сервіси` | `Lab2` (4 підсистеми UC), `Lab3` (`ClientApp -> ReservationService`) | Коректно |
| `ReservationService -> Data Access` | `Lab1` (`RESERVATION`, `TABLE`), `Lab2` (`REQ1–REQ7`), `Lab3` (Сценарії 1–7), `Lab4` (`SERIALIZABLE`) | Коректно |
| `ReservationService -> NotificationService` | `Lab2` (`REQ4`, `REQ5`, `REQ8`), `Lab3` (Сценарії 1, 2, 5, 7), `Lab4` (`Send Signal`) | Коректно (у §3 прибрати «Backend», виправити ім'я інтерфейсу) |
| `ReservationService -> Redis` | `Lab4` (черга `retry` при таймауті 5 с) | Незамкнено: немає споживача `IRedisQueue` і немає `IEventPublisher` для `Lab3` Сценарію 6 |
| `OrderService / KitchenService -> Data Access` | `Lab1` (`ORDER`, `MENU_ITEM`, `MENU_ORDER`, `RESERVATION`), `Lab2` (`REQ9–REQ15`, `REQ22–REQ27`) | Для `OrderService` бракує `ITableRepo` |
| `OrderService / KitchenService -> Redis -> FastAPI Backend` | `Lab2` (`REQ22–REQ26`, NFR §6.2, §6.4, §6.5 WebSocket) | **Помилка UML:** невірний напрям `Redis -> FastAPI` (має бути `FastAPI -> Redis` як subscriber) |
| `PaymentService -> Payment Gateway` | `Lab2` (`REQ16–REQ18`, NFR `PCI DSS / TLS 1.3`) | Коректно (дописати `REQ18` і відмежувати готівку/`POS` у §3) |
| `PaymentService -> Data Access` | `Lab1` (`ORDER`), `Lab2` (`REQ17`, `REQ19–REQ21`) | Неповно: бракує `ITableRepo` (`TABLE -> FREE` за `REQ19`) і `IEventPublisher` |
| `Data Access -> PostgreSQL` | `Lab1` (7 таблиць), `Lab2` NFR §6.5 (`PostgreSQL 16`), `Lab4` (`SERIALIZABLE`) | Коректно (виділити `PostgreSQL` окремо від `Redis`) |

---

## 5. Топ-3 розбіжності (`Lab1`–`Lab4` ↔ `Lab5`, вимога `task.md#L8`)

1. **Розбіжність №1 — Неповнота наскрізних залежностей доменних сервісів і незамкнена черга фонових задач (`Lab1`–`Lab4` ↔ `Lab5`):**
   - `PaymentService` не має доступу до `TABLE` та `Redis Pub/Sub` (не може виконати `REQ19` зі звільненням столу й синхронізацією карти залу за `p95 ≤ 500 мс`), `ReservationService` не має `Redis Pub/Sub` для карти залу (`REQ6`/`REQ7`/`Lab3` Сценарій 6), `KitchenService` не має шляху до `NotificationService` (`REQ24`), `OrderService` не має `ITableRepo` (`Lab1` / `REQ23`), а черга `IRedisQueue` (`Lab4`) не має жодного воркера-споживача, як і таймера нагадувань `REQ8` (`Lab3` Сценарій 7).
2. **Розбіжність №2 — Укрупнення 4 клієнтських пристроїв у `ClientApp` та невідповідність моделі користувачів і зовнішніх систем (`Lab1`–`Lab2` ↔ `Lab5`):**
   - У `Lab2` визначено 4 різні клієнтські платформи (`Client/Guest`, `Admin Desktop`, `Waiter Tablet/POS`, `Kitchen KDS`), режим `GUEST` без авторизації (`REQ11`) та 2 зовнішні системи (`Payment`, `NotificationService`) за наявності локальних паролів `bcrypt` (`Lab1` `USERS.password_hash`). У `Lab5` усі 4 інтерфейси зведено під `ClientApp`, пропущено `GUEST` і `bcrypt`, введено третю зовнішню систему `OAuth` без фіксації розширення відносно `Lab2` §1 та злито `POS` з онлайн-шлюзом.
3. **Розбіжність №3 — Структурні й UML-дефекти компонентної моделі (`Lab5` внутрішня vs `task.md`):**
   - У `spec.md` не заповнена `System Boundary` (`<!-- TODO -->`), хибно обґрунтовано формат діаграми (Component Diagram не використовувалася раніше), злито `PostgreSQL` і `Redis` в один компонент, перевернуто напрям залежності `Redis -> FastAPI Backend` (потік даних замість залежності), порушено шаруватість прямим викликом `FastAPI -> IUserRepo`, а `NotificationService` має помилкову назву provided-інтерфейсу `INotificationClient`.

---

## 6. Рекомендований порядок дій перед побудовою діаграми

1. Ухвалити **4 архітектурні рішення** (див. таблицю в [`02_12_26.md`](./02_12_26.md#3-відкриті-архітектурні-питання-та-вибір-варіантів-для-автора)):
   - Синтаксис діаграми: `PlantUML component` (**1A**) чи `Mermaid` (**1B**);
   - Деталізація UI: 4 окремі компоненти (**2A**) чи 2 укрупнені (**2B**);
   - Споживач `IRedisQueue` і таймер `REQ8`: окремий `NotificationWorker / Scheduler` (**3A**) чи всередині `ReservationService` (**3B**);
   - Авторизація та шаруватість: окремий `AuthService` (**5A**) чи `AuthMiddleware` у `FastAPI Backend` (**5B**).
2. Власноруч оновити [`Labs/Lab5/spec.md`](../spec.md) і виправити копіпаст `Lab4` → `Lab5` у [`Labs/Lab5/README.md`](../README.md).
3. Провести контрольну перевірку (Ітерація 2 — Readiness Gate), після чого побудувати фінальну UML Component Diagram і рендер у `Labs/Lab5/models/`.
