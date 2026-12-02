# Specification


### 1. Мета моделі, формат та межа системи

**Мета:** показати архітектуру системи, її модулі, інтерфейси, залежності та чітку межу між внутрішніми компонентами і зовнішніми сервісами

**Обраний формат діаграми:** UML Component Diagram
Вже використовувався цей тип діаграми у минулих лабах

**System Boundary:** <!-- TODO -->


### 2. Внутрішні компоненти системи

- **UI:** ClientApp (iOS, Android, Web) 
  - бронювання столів, замовлення та оплата клієнтом
  - адмін-панель - керування бронюваннями і картою залу
  - інтерфейс офіціанта - прийом замовлень і розрахунок у залі
  - екран кухні - черга приготування і стоп-лист

- **API / Backend:** FastAPI Backend - маршрутизація запитів від UI, перевірка авторизації OAuth 2.0 та контроль навантаження

- **Сервіси бізнес-логіки:** ReservationService для бронювань і карти залу, OrderService для замовлень, PaymentService для оплати, KitchenService для кухні та стоп-листа

- **Data Access:** шар репозиторіїв (ORM), через який сервіси читають і оновлюють таблиці БД (USERS, ROLES, TABLE, RESERVATION, ORDER, MENU_ITEM, MENU_ORDER) та виконують транзакції SERIALIZABLE для бронювань

- **База даних:** PostgreSQL із таблицями та Redis для надсилання retry і WebSocket-подій


### 3. Зовнішні інтеграції

- **NotificationService (Push/SMS):** Backend звертається до цього сервісу, передає sendConfirmation, нагадування та скасування. Якщо відповіді немає протягом таймауту (5сек) або стається збій, помилка записується в логи, а сповіщення ставиться в чергу retry у Redis без скасування бронювання

- **Payment Gateway (Apple Pay/Google Pay/POS):** Backend викликає оплату. Дані банківських карт у БД не зберігаються, а фіксується лише результат успішної оплати через зміну статусу на COMPLETED

- **Інші зовнішні сервіси (OAuth):** зовнішній сервіс авторизації OAuth 2.0 для входу користувачів, після підтвердження якого Backend перевіряє токен, видає JWT і прив'язує роль до користувача


### 4. Інтерфейси


#### Provided / Required

- **UI (ClientApp, адмін-панель, офіціант, кухня):** 
  - required: IRESTAPI, IWebSocketEvents
- **FastAPI Backend (API):** 
  - provided: IRESTAPI, IWebSocketEvents
  - required: IReservationService, IOrderService, IPaymentService, IKitchenService, IUserRepo, IOAuthProvider, IRedisEvents
- **ReservationService:** 
  - provided: IReservationService 
  - required: IReservationRepo, ITableRepo, INotificationClient, IRedisQueue
- **OrderService:** 
  - provided: IOrderService
  - required: IOrderRepo, IMenuRepo, IReservationRepo, IRedisEvents
- **PaymentService:** 
  - provided: IPaymentService
  - required: IOrderRepo, IPaymentGateway
- **KitchenService:** 
  - provided: IKitchenService
  - required: IOrderRepo, IMenuRepo, IRedisEvents
- **Data Access (ORM):** 
  - provided: IUserRepo, ITableRepo, IReservationRepo, IOrderRepo, IMenuRepo
  - required: IPostgreSQL
- **PostgreSQL / Redis:** 
  - provided: IPostgreSQL, IRedisQueue, IRedisEvents
- **Зовнішні сервіси:** 
  * NotificationService (provided: INotificationClient)
  * Payment Gateway (provided: IPaymentGateway)
  * OAuth (provided: IOAuthProvider)

#### Основні залежності

- **UI -> FastAPI Backend (API):** надсилання REST-запитів та отримання WebSocket-подій
- **FastAPI Backend -> OAuth:** перевірка токена авторизації для входу користувача
- **FastAPI Backend -> Data Access (ORM):** отримання ролі користувача та видача JWT
- **FastAPI Backend -> Сервіси бізнес-логіки:** маршрутизація запитів до ReservationService, OrderService, PaymentService та KitchenService
- **ReservationService -> Data Access (ORM):** перевірка столів і фіксація бронювання
- **ReservationService -> NotificationService:** надсилання підтверджень, нагадувань та скасувань клієнту
- **ReservationService -> Redis:** постановка сповіщень у чергу retry при таймауті (5сек) або збої NotificationService
- **OrderService / KitchenService -> Data Access (ORM):** створення й оновлення замовлень, Pre-order, меню та стоп-листа
- **OrderService / KitchenService -> Redis -> FastAPI Backend:** передача WebSocket-подій про готовність і зміну статусу замовлень
- **PaymentService -> Payment Gateway:** виконання онлайн-оплати (Apple Pay/Google Pay/POS)
- **PaymentService -> Data Access (ORM):** оновлення статусу замовлення
- **Data Access (ORM) -> PostgreSQL:** читання й запис таблиць USERS, ROLES, TABLE, RESERVATION, ORDER, MENU_ITEM, MENU_ORDER