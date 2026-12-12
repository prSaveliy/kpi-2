# Розбіжності, виявлені внаслідок першої ітерації генерації рендеру (за допомогою декл. синтаксису mermaid та інт. html сторінки)

1. на інтерактивній html сторінці не показані sockets. потрібно домалювати справжні дуги, що охоплюють lollipop

2. на порту WS out заявлено push-подію SESSION_EXPIRED, але в модулі Registrations є лише RegistrationController, який реагує на http запити. немає компонента , який буде спрацьовувати по таймауту та викликає INotifications для надсилання SESSION_EXPIRED

3. між модулями Registrations і Payments є циклічна залежність (IPayments <-> IRegistrations). потрібно розірвати цикл через інверсію залежності - додати IPaymentCallback на стороні Payments (реалізує RegistrationService), щоб Payments не залежав від IRegistrations, без окремого брокера
