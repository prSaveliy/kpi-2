# spec.md - Архітектура системи (UML Component Diagram)

## 1. Намір та архітектурний стиль

Описати статичну архітектуру **Billiard CRM** у **UML Component Diagram** (**Mermaid** `model.mmd` + `render.png`, доповнена самодостатньою інтерактивною HTML-сторінкою `diagram.html`): компоненти, інтерфейси, залежності, порти, межу системи та зовнішні інтеграції.

- **Стиль - вертикальні фіча-модулі (Варіант B):** `subgraph = бізнес-модуль`. Модулі містять лише потрібні їм компоненти без жорсткої прив'язки до всіх горизонтальних шарів (`Notifications` без контролера й репозиторію; `Payments` без клієнтського CRUD і власної таблиці).
- **Розкладка:** напрям абстракції в модулях - **згори донизу** (`Controller → Service → Repository`); відсутній рівень лишається порожнім.

---

## 2. Межа системи та внутрішні компоненти (`Billiard CRM`)

Усі власні компоненти розміщуються всередині рамки `Billiard CRM`:

- `Frontend (WebUI)` - клієнтський SPA-інтерфейс для акторів `User`, `Player`, `Captain`, `Organizer`, `Admin`; споживає `REST /api` та підписується на `WS /events`.
- `Billiard CRM Backend` - єдиний серверний компонент із портами на межі, усередині якого розміщено `API Gateway` (приймає `HTTP in`, перевіряє JWT і роль через `IAuth` та маршрутизує запити до HTTP-контрактів модулів) і **8 вертикальних модулів**:

| Модуль (`<<module>>`)  | Внутрішні компоненти                                                                                       | Надає (Provided)                               | Споживає (Required)                                                 | Схема в `Billiard DB` (власний `SQL out`)      |
| :--------------------- | :--------------------------------------------------------------------------------------------------------- | :--------------------------------------------- | :------------------------------------------------------------------ | :--------------------------------------------- |
| **Identity & Players** | `AuthController`, `PlayerController`, `AuthService`, `PlayerService`, `UserRepository`, `PlayerRepository` | `IAuth`, `IPlayers`, `auth API`, `players API` | -                                                                   | `identity` (`users`, `player`)                 |
| **Clubs & Tables**     | `ClubTableController`, `ClubTableService`, `ClubRepository`                                                | `ITables`, `clubs API`                         | -                                                                   | `clubs` (`club`, `billiard_table`)             |
| **Teams**              | `TeamController`, `TeamService`, `TeamRepository`                                                          | `ITeams`, `teams API`                          | `IPlayers`                                                          | `teams` (`team`, `team_member`)                |
| **Tournaments**        | `TournamentController`, `TournamentService`, `TournamentRepository`                                        | `ITournaments`, `tournaments API`              | `ITables`                                                           | `tournaments` (`tournament`)                   |
| **Registrations**      | `RegistrationController`, `RegistrationExpiryJob (cron)`, `RegistrationService`, `RegistrationRepository`  | `IRegistrations`, `IPaymentCallback`, `registrations API` | `ITournaments`, `IPlayers`, `ITeams`, `IPayments`, `INotifications` | `registrations` (`tournament_registration`)    |
| **Matches**            | `MatchController`, `MatchService`, `MatchRepository`                                                       | `matches API`                                  | `ITournaments`, `ITables`, `IRegistrations`                         | `matches` (`match`, `match_participant`)       |
| **Payments**           | `PaymentWebhookController`, `PaymentService` *(без клієнтського CRUD і без репозиторію)*                   | `IPayments`, `Webhook`                         | `IPaymentCallback` *(інверсія залежності)*, `Payments API`          | - *(статус оплати належить* `Registrations`*)* |
| **Notifications**      | `NotificationService` *(без контролера й без репозиторію)*                                                 | `INotifications`                               | - *(надсилає події через* `WS out`*)*                               | -                                              |

- `Billiard DB` **(PostgreSQL)** - окремий процес БД усередині межі системи, поділений на ізольовані схеми за модулями. Репозиторій кожного модуля звертається **виключно до своєї схеми** через власний порт `SQL out`; чужі дані модуль отримує через контракти (`lollipop + socket`).

---

## 3. Порти бекенду та зовнішні інтеграції

### Порти на межі `Billiard CRM Backend`

- `HTTP in` (`portin`): надає `REST /api` для `Frontend (WebUI)`, делегує до `API Gateway`.
- `webhook in` (`portin`): надає `Webhook` (`POST /api/webhooks/payment`, HMAC-підпис) для `Payment Gateway`, делегує до `Payments.PaymentWebhookController`.
- `WS out` (`portout`): надає `WS /events` для `Frontend (WebUI)` (`REGISTRATION_CONFIRMED`, `SESSION_EXPIRED` із Лаб 4), делегується з `Notifications.NotificationService`.
- `PSP out` (`portout`): потребує `Payments API` (`POST /v1/checkout/sessions`), використовується `Payments.PaymentService`.
- `SQL out` **(по порту на кожен модуль із БД)**: потребує `SQL` від відповідної схеми `Billiard DB`.

### Зовнішні системи (`<<external>>`, поза межею `Billiard CRM`)

- `Payment Gateway` **(Stripe / LiqPay)**:
  - **Надає:** `Payments API` (створення Checkout-сесій) та Hosted Checkout Page (пряма взаємодія з актором `Player`).
  - **Споживає:** `Webhook`, який надає `Billiard CRM` (`webhook in`), для асинхронної доставки подій `charge.successful` / `charge.failed`.

---

## 4. Критерії прийняття (Acceptance Criteria)

- [ ] **Декларативна модель + рендер + інтерактивна HTML-сторінка:** валідний код `model.mmd` (Mermaid), читабельний `render.png` без зайвих перетинів та самодостатня інтерактивна сторінка `diagram.html` (справжні UML-дуги `socket`, що охоплюють `lollipop` з боку споживача; підсвічування зв'язків компонента при наведенні; повна відповідність елементам, портам і контрактам `model.mmd`).
- [ ] **Чітка межа системи:** `Frontend (WebUI)`, `Billiard CRM Backend` і `Billiard DB` усередині рамки `Billiard CRM`; `Payment Gateway <<external>>` - поза межею.
- [ ] **Консистентний вертикальний стиль:** усі 8 модулів оформлені як вертикальні фіча-пакети з напрямом абстракції згори донизу та порожніми позиціями для відсутніх шарів у `Payments` і `Notifications`.
- [ ] **Коректна нотація залежностей та ациклічність:** порти на межі `Billiard CRM Backend` доповнюють `lollipop/socket`; між модулями - виключно ациклічні контракти (`lollipop + socket`, без циклу `Registrations ⇄ Payments` завдяки `IPaymentCallback`) і без звернень до чужих репозиторіїв/таблиць; усередині модулів - лише пунктирні залежності (`Controller / Job ..> Service ..> Repository`, без lollipop на кожному класі); жодних стрілок у рамку пакета.
- [ ] **Ізоляція даних:** кожен модуль із репозиторієм має власний порт `SQL out` лише у свою схему `Billiard DB`.
- [ ] **Наскрізна трасованість (Лаб 1-4):**
  - **Лаб 1 (ER):** усі 10 таблиць (`users`, `player`, `club`, `billiard_table`, `team`, `team_member`, `tournament`, `tournament_registration`, `match`, `match_participant`) розподілені по схемах модулів-власників;
  - **Лаб 2 (UC):** усі 5 людських акторів працюють через `Frontend (WebUI)`, `Payment Gateway` винесено за межу (`<<external>>`);
  - **Лаб 3-4 (Sequence & BPMN):** `AuthMiddleware` реалізовано в `API Gateway` через `IAuth`, `RegistrationController/Service` та фоновий `RegistrationExpiryJob (cron)` (ініціатор тайм-ауту `SESSION_EXPIRED` по спливанню `min(registered_at + 15 хв, deadline)`), `PaymentService`, webhook `POST /api/webhooks/payment` та асинхронний `pushEvent(...)` відображені у відповідних модулях і портах; топ-3 розбіжності зафіксовані в `AUDIT.md` і виправлені через коміти в `spec.md`.
