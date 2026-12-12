# AUDIT.md — Інженерний аудит компонентної моделі (`lab-05-architecture`)

Аудит проведено шляхом наскрізної звірки [model.mmd](model.mmd), [render.png](render.png) та [diagram.html](diagram.html) проти [spec.md](spec.md) і попередніх моделей ланцюга (Лаб 1 ER → Лаб 2 UC → Лаб 3 Sequence → Лаб 4 BPMN). Усі виправлення внесено виключно через атомарні коміти у `spec.md` із подальшою регенерацією моделей та рендерів (No Manual Patching).

---

## Топ-3 виявлені розбіжності та трасування виправлень

| # | Розбіжність | Пункт `spec.md` / Попередня модель | Фідбек (`ai/`) | Коміт у `spec.md` | Результат виправлення |
| :- | :-- | :-- | :-- | :-- | :-- |
| **1** | **Відсутні справжні UML-дуги `socket` у `diagram.html`** — інтерфейси рендерилися лише кружечками `lollipop` без півкола-гнізда (`socket`) з боку споживача. | Розділ 4 (Критерії прийняття: `lollipop + socket` assembly) | [02-feedback-interactive-html.md](ai/02-feedback-interactive-html.md) (п. 1) | `982e76b` | У `spec.md` зафіксовано вимогу справжніх `socket`-дуг; у `diagram.html` (`0cc81a9`) усі 26 інтерфейсів переведено на повноцінну UML 2.5 assembly-нотацію (`lollipop` + концентрична півкругла дуга `socket` на стороні споживача). |
| **2** | **Відсутній ініціатор події `SESSION_EXPIRED` у `Registrations`** — порт `WS out` декларував push `SESSION_EXPIRED`, але модуль `Registrations` мав лише HTTP `RegistrationController` без фонового таймера TTL. | Розділ 2 (таблиця модулів), Розділ 3 (`WS out`), Лаб 4 BPMN (таймер `min(registered_at + 15 хв, deadline)`) | [02-feedback-interactive-html.md](ai/02-feedback-interactive-html.md) (п. 2) | `bb211f6` | До модуля `Registrations` додано фоновий компонент **`RegistrationExpiryJob (cron)`** (`RegistrationExpiryJob ..> RegistrationService` → `INotifications` → `WS out`), оновлено `model.mmd` (`8dbbfc2`), `render.png` та `diagram.html` (`0cc81a9`, включно зі сценарієм *«Тайм-аут TTL»*). |
| **3** | **Циклічна залежність `Registrations ⇄ Payments`** — `RegistrationService` споживав `IPayments`, а `PaymentService` одночасно споживав `IRegistrations`, що порушувало принцип ациклічності (ADP) та прив'язувало `Payments` до домену реєстрацій. | Розділ 2 (`Registrations`, `Payments`), Розділ 4 (ациклічні контракти) | [02-feedback-interactive-html.md](ai/02-feedback-interactive-html.md) (п. 3) | `72e199d` | Застосовано інверсію залежності без введення брокера: `Payments` визначає абстрактний **`IPaymentCallback`** (Required), який реалізує `RegistrationService` (Provided). Залежність стала односпрямованою (`Registrations → Payments`). |

---

## Додаткова консистентність нотації

- За запитом [04-prompt-component-icons.md](ai/04-prompt-component-icons.md) (`fc39347`) додано UML 2 піктограму компонента (`«component»`) на всі внутрішні компоненти модулів у `diagram.html` (`a366f7d`), усунувши візуальну невідповідність між верхньорівневими та внутрішніми компонентами.

---

## Наскрізна перевірка узгодженості ланцюга (Лаб 1–5)

- **Лаб 1 (ER → `Billiard DB`):** усі 10 таблиць розподілено 1-в-1 по 6 ізольованих схемах (`identity`: `users`, `player`; `clubs`: `club`, `billiard_table`; `teams`: `team`, `team_member`; `tournaments`: `tournament`; `registrations`: `tournament_registration`; `matches`: `match`, `match_participant`).
- **Лаб 2 (UC → Межа системи):** 5 людських акторів (`User`, `Player`, `Captain`, `Organizer`, `Admin`) працюють через `Frontend (WebUI SPA)`; `Payment Gateway` та `Payments API` винесено за межу системи (`<<external>>`).
- **Лаб 3–4 (Sequence & BPMN → Порти й модулі):** `AuthMiddleware` реалізовано в `API Gateway` через `IAuth`; `RegistrationController`, `RegistrationExpiryJob (cron)`, `RegistrationService`, `PaymentWebhookController` (`webhook in`, HMAC), `PaymentService` (`PSP out`) та `NotificationService` (`WS out`: `REGISTRATION_CONFIRMED`, `SESSION_EXPIRED`) повністю відповідають сценаріям Лаб 3–4.
