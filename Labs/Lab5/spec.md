# Specification


### 1. Мета моделі, формат та межа системи

**Мета:** показати архітектуру системи, її модулі, інтерфейси, залежності та чітку межу між внутрішніми компонентами і зовнішніми сервісами

**Обраний формат діаграми:** UML Component Diagram
Вже використовувався цей тип діаграми у минулих лабах

**System Boundary:**
- Усередині системи: UI (Client & Guest App, Staff & Kitchen Apps), FastAPI Backend (API + Audit Logger), сервіси бізнес-логіки (AuthService, ReservationService, OrderService, PaymentService, KitchenService, NotificationDispatcher), Data Access (ORM), PostgreSQL та Redis
- Поза системою: актори (Client, Guest, Admin, Waiter, Chef) та зовнішні інтеграції (NotificationService, Payment Gateway, OAuth 2.0 Identity Provider)


### 2. Внутрішні компоненти системи

- **UI:**
  - Client & Guest App (iOS, Android, Web) - бронювання столів, замовлення (включно з Takeaway для GUEST без авторизації) та онлайн-оплата
  - Staff & Kitchen Apps (Admin Panel, Waiter POS, KDS) - керування бронюваннями і картою залу, прийом замовлень і розрахунок у залі, черга приготування і стоп-лист

- **API / Backend:** FastAPI Backend - маршрутизація запитів від UI, контроль навантаження (HTTP 429), WebSocket-підключення та Audit Logger

- **Сервіси бізнес-логіки:** AuthService для авторизації (OAuth 2.0, bcrypt, JWT, ролі), ReservationService для бронювань і карти залу, OrderService для замовлень, PaymentService для оплати, KitchenService для кухні та стоп-листа, NotificationDispatcher для єдиного надсилання Push/SMS, вичитування черги retry і таймера нагадувань REQ8

- **Data Access:** шар репозиторіїв (ORM), через який сервіси читають і оновлюють таблиці БД (USERS, ROLES, TABLE, RESERVATION, ORDER, MENU_ITEM, MENU_ORDER) та виконують транзакції SERIALIZABLE для бронювань

- **PostgreSQL:** основна реляційна БД із таблицями системи

- **Redis:** брокер подій Pub/Sub для WebSocket, черга retry для сповіщень, кеш і сесії (HTTP 429)


### 3. Зовнішні інтеграції

- **NotificationService (Push/SMS):** NotificationDispatcher звертається до цього сервісу, передає sendConfirmation, нагадування (REQ8), скасування та сповіщення готовності страв (REQ24). Якщо відповіді немає протягом таймауту (5сек) або стається збій, помилка фіксується в логах, а сповіщення ставиться в чергу retry у Redis без скасування бронювання

- **Payment Gateway (Apple Pay/Google Pay/POS):** PaymentService викликає оплату. Дані банківських карт у БД не зберігаються, а фіксується лише результат успішної оплати через зміну статусу

- **OAuth 2.0 Identity Provider:** зовнішній сервіс авторизації для входу користувачів, після підтвердження якого AuthService перевіряє токен, видає JWT і прив'язує роль до користувача


### 4. Інтерфейси


#### Provided / Required

- **Client & Guest App (iOS, Android, Web):**
  - required: IRESTAPI, IWebSocketEvents
- **Staff & Kitchen Apps (Admin Panel, Waiter POS, KDS):**
  - required: IRESTAPI, IWebSocketEvents
- **FastAPI Backend (API + Audit Logger):**
  - provided: IRESTAPI, IWebSocketEvents
  - required: IAuthService, IReservationService, IOrderService, IPaymentService, IKitchenService, IEventSubscriber, ICacheAndSessions
- **AuthService:**
  - provided: IAuthService
  - required: IUserRepo, IOAuthProvider, ICacheAndSessions
- **ReservationService:**
  - provided: IReservationService
  - required: IReservationRepo, ITableRepo, INotificationDispatcher, IEventPublisher
- **OrderService:**
  - provided: IOrderService
  - required: IOrderRepo, IMenuRepo, IReservationRepo, ITableRepo, IEventPublisher
- **PaymentService:**
  - provided: IPaymentService
  - required: IOrderRepo, ITableRepo, IPaymentGateway, IEventPublisher
- **KitchenService:**
  - provided: IKitchenService
  - required: IOrderRepo, IMenuRepo, INotificationDispatcher, IEventPublisher
- **NotificationDispatcher:**
  - provided: INotificationDispatcher
  - required: IRedisQueue, IReservationRepo, ITableRepo, INotificationAPI
- **Data Access (ORM):**
  - provided: IUserRepo, ITableRepo, IReservationRepo, IOrderRepo, IMenuRepo
  - required: IPostgreSQL
- **PostgreSQL:**
  - provided: IPostgreSQL
- **Redis:**
  - provided: IRedisQueue, IEventPublisher, IEventSubscriber, ICacheAndSessions
- **Зовнішні сервіси:**
  - NotificationService (provided: INotificationAPI)
  - Payment Gateway (provided: IPaymentGateway)
  - OAuth 2.0 Identity Provider (provided: IOAuthProvider)

#### Основні залежності

- **Client & Guest App / Staff & Kitchen Apps -> FastAPI Backend (API):** надсилання REST-запитів та отримання WebSocket-подій
- **FastAPI Backend -> Сервіси бізнес-логіки:** маршрутизація запитів до AuthService, ReservationService, OrderService, PaymentService та KitchenService
- **FastAPI Backend -> Redis:** підписка на події (IEventSubscriber) для WebSocket, кеш і rate limiting HTTP 429 (ICacheAndSessions)
- **AuthService -> OAuth 2.0 Identity Provider:** перевірка токена авторизації для входу користувача
- **AuthService -> Data Access (ORM):** перевірка пароля bcrypt і ролей із USERS та ROLES
- **AuthService -> Redis:** зберігання сесій і токенів (ICacheAndSessions)
- **ReservationService -> Data Access (ORM):** перевірка столів і фіксація бронювання у транзакції SERIALIZABLE
- **ReservationService / KitchenService -> NotificationDispatcher:** передача запитів на надсилання Push/SMS (підтвердження, скасування, готовність страв REQ24)
- **NotificationDispatcher -> NotificationService:** доставка Push/SMS клієнту та персоналу
- **NotificationDispatcher -> Redis:** запис і вичитування черги retry (IRedisQueue) при таймауті (5 с) або збої
- **NotificationDispatcher -> Data Access (ORM):** вибірка найближчих бронювань і столів за таймером нагадувань REQ8
- **OrderService / KitchenService -> Data Access (ORM):** створення й оновлення замовлень, Pre-order, прив'язка до столу, меню та стоп-лист
- **PaymentService -> Payment Gateway:** виконання онлайн-оплати (Apple Pay/Google Pay/POS)
- **PaymentService -> Data Access (ORM):** оновлення ORDER.status на COMPLETED і звільнення столу TABLE (FREE)
- **ReservationService / OrderService / PaymentService / KitchenService -> Redis:** публікація подій реального часу (IEventPublisher) для карти залу і статусів замовлень
- **Data Access (ORM) -> PostgreSQL:** читання й запис таблиць USERS, ROLES, TABLE, RESERVATION, ORDER, MENU_ITEM, MENU_ORDER