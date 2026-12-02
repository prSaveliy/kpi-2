# Відповідь моделі: Усунення топ-3 розбіжностей аудиту в моделі та рендерах

Відповідно до фідбеку `lab-05-architecture/ai/02-feedback-interactive-html.md` та трьох атомарних оновлень у `lab-05-architecture/spec.md` оновлено декларативну модель `model.mmd`, перегенеровано `render.png` та оновлено інтерактивну сторінку `diagram.html`:

1. **Справжні UML-дуги `socket` (assembly «кулька в гнізді»):**
   - У `diagram.html` кожен інтерфейс (`REST /api`, `WS /events`, `Webhook`, `Payments API`, 7 HTTP-контрактів модулів, 9 міжмодульних контрактів і 6 `SQL`-контрактів) відображено як повноцінну UML 2.5 assembly-нотацію: кружечок `lollipop` (постачальник) + концентрична півкругла дуга `socket` з боку споживача.
   - У `model.mmd` залежність на `IPaymentCallback` явно марковано символом сокета `«required» ⊃` (через відсутність нативного примітиву `socket` у Mermaid `flowchart`).
2. **Ініціатор тайм-ауту `SESSION_EXPIRED` (`RegistrationExpiryJob (cron)`):**
   - До модуля `Registrations` у `model.mmd`, `render.png` та `diagram.html` додано компонент `RegistrationExpiryJob (cron)` поруч із `RegistrationController` (пунктирна залежність `RegistrationExpiryJob ..> RegistrationService`).
   - У `diagram.html` додано інтерактивний сценарій **«Тайм-аут TTL (SESSION_EXPIRED)»**, що трасує шлях `RegistrationExpiryJob → RegistrationService → RegistrationRepository → INotifications → WS out → Frontend`.
3. **Розрив циклічної залежності `Registrations ⇄ Payments` (`IPaymentCallback`):**
   - Залежність `PaymentService` від `IRegistrations` замінено на абстрактний callback-контракт **`IPaymentCallback`** (визначений на стороні `Payments`, реалізований `RegistrationService`).
   - Міжмодульний граф залежностей став ациклічним (`Registrations → Payments`).
