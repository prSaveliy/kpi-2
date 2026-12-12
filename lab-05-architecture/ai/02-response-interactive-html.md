# Відповідь моделі: Генерація інтерактивної HTML-діаграми (`diagram.html`)

Відповідно до оновленої специфікації `lab-05-architecture/spec.md` створено самодостатню інтерактивну HTML-сторінку `lab-05-architecture/diagram.html` (inline SVG + CSS + vanilla JS, без зовнішніх залежностей), повністю синхронізовану з `model.mmd`.

---

## 1. Реалізована архітектура та нотація UML Component

- **Межа системи (`«system boundary» Billiard CRM`):** `Frontend (WebUI SPA)`, `Billiard CRM Backend` (з портами на межі) та `Billiard DB (PostgreSQL)`.
- **Зовнішні елементи поза межею:** 5 акторів (`User`, `Player`, `Captain`, `Organizer`, `Admin`), `Payment Gateway (Stripe / LiqPay)` (`Hosted Checkout Page`, `Payment Processor Core`) та зовнішній інтерфейс `Payments API`.
- **Порти на межі `Billiard CRM Backend`:** `HTTP in`, `WS out`, `webhook in`, `PSP out` та 6 окремих портів `SQL out` (по одному на кожен модуль із власною схемою БД).
- **8 вертикальних фіча-модулів (`<<module>>`):** вирівняні в один ряд із консистентним напрямом абстракції `Controller ..> Service ..> Repository` та порожніми позиціями для відсутніх шарів у `Payments` (`«без репозиторію»`) та `Notifications` (`«без контролера»`, `«без репозиторію»`).
- **Ізоляція БД:** 6 циліндрів схем `Billiard DB` (`identity`, `clubs`, `teams`, `tournaments`, `registrations`, `matches`) із усіма 10 таблицями Лаб 1 вирівняні безпосередньо під власними портами `SQL out`.

---

## 2. Інтерактивні можливості

- **Наведення та клік (фіксація):** підсвічує обраний компонент/порт/контракт/схему БД разом з усіма його зв'язками, затемнює решту елементів і відображає картку в боковій панелі-інспекторі.
- **Перемикачі сценаріїв:**
  - *Усі зв'язки* — повний огляд архітектури;
  - *Сценарій: Реєстрація + Оплата (Лаб 3–4)* — підсвічує наскрізний потік через `API Gateway (IAuth)`, `Registrations`, `Payments`, `Payment Gateway`, `Webhook` та `Notifications (WS out)`;
  - *Зміна: Заміна PSP* — ілюструє локалізацію змін у модулі `Payments`;
  - *Ізоляція БД (6 схем)* — підсвічує відповідність 1-до-1 `Repository → SQL out → SQL → Schema`.
- **Масштабування (`−` / `100%` / `+`)** та вбудована легенда нотації UML Component.
