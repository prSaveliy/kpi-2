# Відповідь моделі: Генерація UML Component Diagram для Billiard CRM (Mermaid)

Відповідно до специфікації `lab-05-architecture/spec.md` згенеровано декларативну архітектурну модель у синтаксисі **Mermaid** (`model.mmd`) та її графічний експорт високої роздільної здатності (`render.png`).

---

## 1. Межа системи та зовнішні інтеграції

- **Актори (поза межею):** `User`, `Player`, `Captain`, `Organizer`, `Admin` взаємодіють із `Frontend (WebUI SPA)`, а `Player` додатково перенаправляється на `Hosted Checkout Page` зовнішнього платіжного шлюзу.
- **Зовнішня система (`<<external>>`, поза межею):** `Payment Gateway (Stripe / LiqPay)` із компонентами `Payment Processor Core` та `Hosted Checkout Page`. Надає зовнішній контракт `Payments API (POST /v1/checkout/sessions)` (поза межею `Billiard CRM`) і споживає `Webhook (POST /api/webhooks/payment)`.
- **Межа системи (`<<system boundary>> Billiard CRM`):** об'єднує `Frontend (WebUI SPA)`, `Billiard CRM Backend` та `Billiard DB (PostgreSQL)`.

---

## 2. Порти на межі `Billiard CRM Backend`

- **`HTTP in` (`<<port in>>`):** надає `REST /api` для `Frontend (WebUI SPA)`, делегує запити до `API Gateway (Router + AuthMiddleware)`.
- **`webhook in` (`<<port in>>`):** надає `Webhook (POST /api/webhooks/payment)` для `Payment Gateway`, делегує з HMAC-перевіркою до `Payments.PaymentWebhookController`.
- **`WS out` (`<<port out>>`):** надає `WS /events` для `Frontend (WebUI SPA)`, отримує події `REGISTRATION_CONFIRMED` / `SESSION_EXPIRED` від `Notifications.NotificationService`.
- **`PSP out` (`<<port out>>`):** споживає зовнішній `Payments API`, використовується `Payments.PaymentService`.
- **`SQL out` (6 окремих портів):** по одному вихідному порту на кожен модуль із репозиторієм (`identity`, `clubs`, `teams`, `tournaments`, `registrations`, `matches`), кожен підключено виключно до власної схеми `Billiard DB` через контракт `SQL`.

---

## 3. Вертикальні фіча-модулі (`<<module>>`) та ізоляція даних

Усі 8 модулів оформлено як окремі `subgraph` із напрямом абстракції **згори донизу** (`Controller -.-> Service -.-> Repository`):
1. **Identity & Players:** `AuthController`, `PlayerController`, `AuthService`, `PlayerService`, `UserRepository`, `PlayerRepository` → схема `identity` (`users`, `player`); надає `IAuth`, `IPlayers`, `auth API`, `players API`.
2. **Clubs & Tables:** `ClubTableController`, `ClubTableService`, `ClubRepository` → схема `clubs` (`club`, `billiard_table`); надає `ITables`, `clubs API`.
3. **Teams:** `TeamController`, `TeamService`, `TeamRepository` → схема `teams` (`team`, `team_member`); надає `ITeams`, `teams API`; споживає `IPlayers`.
4. **Tournaments:** `TournamentController`, `TournamentService`, `TournamentRepository` → схема `tournaments` (`tournament`); надає `ITournaments`, `tournaments API`; споживає `ITables`.
5. **Registrations:** `RegistrationController`, `RegistrationService`, `RegistrationRepository` → схема `registrations` (`tournament_registration`); надає `IRegistrations`, `registrations API`; споживає `ITournaments`, `IPlayers`, `ITeams`, `IPayments`, `INotifications`.
6. **Matches:** `MatchController`, `MatchService`, `MatchRepository` → схема `matches` (`match`, `match_participant`); надає `matches API`; споживає `ITournaments`, `ITables`, `IRegistrations`.
7. **Payments:** `PaymentWebhookController`, `PaymentService` *(порожня позиція `<<no repository>>`)*; надає `IPayments`, `Webhook`; споживає `IRegistrations`, `Payments API`.
8. **Notifications:** `NotificationService` *(порожні позиції `<<no controller>>`, `<<no repository>>`)*; надає `INotifications`, делегує події на `WS out`.

---

## 4. Створені артефакти

- `lab-05-architecture/model.mmd` — декларативна UML Component Diagram у синтаксисі Mermaid.
- `lab-05-architecture/render.png` — графічний рендер високої роздільної здатності (`@mermaid-js/mermaid-cli`).
