# DEFENSE — Завдання 5: Архітектура (UML Component Diagram)

**Намір**: Описати статичну компонентну архітектуру **Billiard CRM** у стилі вертикальних фіча-модулів (Варіант B) — компоненти, надані та потрібні інтерфейси (`lollipop` + `socket`), залежності, порти на межі бекенду, межу системи, ізольовані схеми БД та зовнішню інтеграцію `Payment Gateway` — у декларативному синтаксисі **Mermaid** (`model.mmd` + `render.png`) із доповненням самодостатньою інтерактивною сторінкою `diagram.html` (критерії готовності та прийняття: [spec.md](./spec.md)).

## Взаємодія з AI

- [01-prompt-component-diagram.md](./ai/01-prompt-component-diagram.md) та [01-response-component-diagram.md](./ai/01-response-component-diagram.md) — генерація першої версії декларативної моделі `model.mmd` (Mermaid) та графічного рендеру `render.png` за початковою специфікацією.
- [02-prompt-interactive-html.md](./ai/02-prompt-interactive-html.md) та [02-response-interactive-html.md](./ai/02-response-interactive-html.md) — створення самодостатньої інтерактивної HTML-діаграми `diagram.html` (inline SVG + JS із підсвіткою зв'язків і перемикачами сценаріїв) після додавання вимоги у `spec.md` (`47f3f28`).
- [02-feedback-interactive-html.md](./ai/02-feedback-interactive-html.md) — інженерний аудит першої ітерації: виявлено відсутність справжніх `socket`-дуг, відсутність фонового ініціатора `SESSION_EXPIRED` у `Registrations` та циклічну залежність `Registrations ⇄ Payments`.
- [03-prompt-audit-fixes.md](./ai/03-prompt-audit-fixes.md) та [03-response-audit-fixes.md](./ai/03-response-audit-fixes.md) — регенерація `model.mmd`, `render.png` та `diagram.html` після фіксації топ-3 розбіжностей окремими `spec:`-комітами.
- [04-prompt-component-icons.md](./ai/04-prompt-component-icons.md) та [04-response-component-icons.md](./ai/04-response-component-icons.md) — додавання стандартної UML 2 піктограми `«component»` на всі внутрішні компоненти модулів у `diagram.html` для нотаційної консистентності.

## Топ-3 розбіжності

| # | Що було не так (проти якого пункту spec) | Мій слід (промпт / фідбек / дод. spec) | Виправлення (коміт) |
| --- | --- | --- | --- |
| 1 | **Відсутні справжні UML-дуги `socket` у `diagram.html`** (Розділ 4, критерій нотації `lollipop + socket`: інтерфейси відображалися лише кружечками `lollipop` без напівкруглого гнізда `socket` з боку споживача). | [02-feedback-interactive-html.md](./ai/02-feedback-interactive-html.md)<br/>[03-prompt-audit-fixes.md](./ai/03-prompt-audit-fixes.md)<br/>[AUDIT.md](./AUDIT.md) | `982e76b` (spec)<br/>`0cc81a9` (render) |
| 2 | **Відсутній ініціатор тайм-ауту `SESSION_EXPIRED` у модулі `Registrations`** (Розділи 2–3 `spec.md` та Лаб 4 BPMN: порт `WS out` декларував `SESSION_EXPIRED`, але `Registrations` мав лише HTTP `RegistrationController` без фонового таймера TTL). | [02-feedback-interactive-html.md](./ai/02-feedback-interactive-html.md)<br/>[03-prompt-audit-fixes.md](./ai/03-prompt-audit-fixes.md)<br/>[AUDIT.md](./AUDIT.md) | `bb211f6` (spec)<br/>`8dbbfc2` (model)<br/>`0cc81a9` (render) |
| 3 | **Циклічна залежність між модулями `Registrations ⇄ Payments`** (Розділи 2 і 4 `spec.md`: `RegistrationService` споживав `IPayments`, а `PaymentService` — `IRegistrations`, що порушувало ADP та прив'язувало `Payments` до домену реєстрацій; розірвано через `IPaymentCallback`). | [02-feedback-interactive-html.md](./ai/02-feedback-interactive-html.md)<br/>[03-prompt-audit-fixes.md](./ai/03-prompt-audit-fixes.md)<br/>[AUDIT.md](./AUDIT.md) | `72e199d` (spec)<br/>`8dbbfc2` (model)<br/>`0cc81a9` (render) |

## Ключове рішення

- [0001-vertical-modules-over-horizontal-layers.md](./adr/0001-vertical-modules-over-horizontal-layers.md) (`c12d623`) — Вибір вертикальних фіча-модулів (Варіант B) замість горизонтальних шарів (Варіант A)

### Розглянуті варіанти

1. Горизонтальні шари (Варіант A: Layered Architecture зі спільною схемою БД)
2. Вертикальні фіча-модулі (Варіант B: Modular Monolith з ізольованими схемами БД)

Обрано `варіант 2`. Наслідки:

Позитивні:

- **Чіткі межі володіння даними:** усі 10 таблиць із Лаб 1 розподілено по 6 ізольованих схемах у `Billiard DB (PostgreSQL)`; кожен модуль із репозиторієм має власний порт `SQL out` лише у свою схему.
- **Локалізація змін:** зовнішня інтеграція `Payment Gateway` ізольована в модулі `Payments` та портах `PSP out` / `webhook in`, тож заміна PSP не зачіпає інші модулі чи схеми БД.
- **Чесна структура модулів без штучних шарів:** відсутні рівні в `Payments` (без репозиторію) і `Notifications` (без контролера й репозиторію) лишаються порожніми позиціями зі стабільним напрямом абстракції `Controller / Job ..> Service ..> Repository`.
- **Збереження ACID-транзакційності:** модулі працюють в одному серверному процесі з єдиною PostgreSQL, що узгоджується з `SELECT ... FOR UPDATE` із Лаб 3–4 без розподілених транзакцій.

Негативні:

- Вищі витрати на проєктування та підтримку міжмодульних контрактів (`IAuth`, `IPlayers`, `ITables`, `ITeams`, `ITournaments`, `IRegistrations`, `IPayments`, `IPaymentCallback`, `INotifications`).
- Потрібна дисципліна рев'ю для збереження ациклічності залежностей між модулями та заборони cross-schema `JOIN` у SQL.

## Перевірка

- розроблено декларативну компонентну модель у синтаксисі Mermaid ([model.mmd](./model.mmd)), графічний експорт високої роздільної здатності ([render.png](./render.png)) та самодостатню інтерактивну діаграму ([diagram.html](./diagram.html), перевірено в headless Chromium — `0` JS-помилок).
- дотримано чіткої межі системи (`Frontend (WebUI SPA)`, `Billiard CRM Backend`, `Billiard DB` усередині рамки; `Payment Gateway <<external>>` та `Payments API` поза межею) і консистентної нотації UML 2 (`«component»` на всіх компонентах, порти на межі бекенду, assembly `lollipop + socket`, пунктирні залежності всередині модулів).
- усі 8 вертикальних модулів оформлено консистентно згори донизу з ациклічними міжмодульними контрактами (`IPaymentCallback` розриває цикл `Registrations ⇄ Payments`) і власними портами `SQL out` лише до своєї схеми БД.
- повна наскрізна узгодженість із моделлю даних [lab-01-er](../lab-01-er/) (усі 10 таблиць у 6 схемах), вимогами [lab-02-requirements-usecases](../lab-02-requirements-usecases/) (5 акторів через WebUI, `Payment Gateway` поза межею), Sequence (Лаб 3) та BPMN (Лаб 4: `AuthMiddleware` в `API Gateway`, `RegistrationExpiryJob (cron)`, `webhook in` з HMAC, `WS out` із `REGISTRATION_CONFIRMED` та `SESSION_EXPIRED`).
