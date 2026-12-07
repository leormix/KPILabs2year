# Специфікація архітектури: SkateShop Platform

## 1. Межі системи (System Boundary)
Система **SkateShop Platform** — це платформа для продажу скейтбордів, комплектуючих (деки, підвіски, колеса) та одягу.

- **У межах системи (In-Scope):** клієнтський інтерфейс (Web/Mobile), API Gateway, бізнес-сервіси (каталог, замовлення, склад, оплата, сповіщення), шар доступу до даних (DAL) та база даних (PostgreSQL).
- **Поза межами системи (External / Out-of-Scope):** зовнішні актори (Покупець), платіжні шлюзи (`Payment Gateway`), служби доставки (`Shipping API`) та провайдери поштових/SMS-сповіщень (`Email / SMS Provider`).

## 2. Внутрішні компоненти (Модулі)
1. **UI (Web/Mobile)**: каталог товарів, конфігуратор скейтборду, кошик, оформлення замовлення.
2. **API Gateway**: маршрутизація запитів, автентифікація та авторизація (OAuth/JWT).
3. **Catalog Service**: управління каталогом товарів (деки, колеса, підвіски), фільтрація за розмірами, сумісністю та брендами.
4. **Order Service**: створення та життєвий цикл замовлень, розрахунок фінальної вартості, координація резервування, оплати, доставки та сповіщень.
5. **Inventory Service**: перевірка та резервування залишків на складі (критично для обробки помилок наявності товару / US-2).
6. **Payment Service**: ініціалізація та обробка транзакцій оплати, фіксація статусу платежу (US-3).
7. **Notification Service**: відправка чеків, підтверджень та статусів замовлень клієнтам.
8. **Data Access Layer (DAL)**: абстракція доступу до сховища, виконання запитів та транзакцій.
9. **Database (PostgreSQL)**: реляційне зберігання даних про товари, користувачів, замовлення, залишки та платежі.

## 3. Зовнішні інтеграції
* **Payment Gateway**: проведення оплати та повернення коштів.
* **Shipping API**: розрахунок вартості/термінів доставки та генерація ТТН.
* **Email / SMS Provider**: доставка електронних листів і SMS-повідомлень клієнтам.

## 4. Інтерфейси (Provided / Required)

### UI (Web/Mobile)
* **Requires:** `I_REST_API` (від API Gateway)

### API Gateway
* **Provides:** `I_REST_API`
* **Requires:** `I_Catalog_gRPC`, `I_Order_gRPC`

### Catalog Service
* **Provides:** `I_Catalog_gRPC`
* **Requires:** `I_Inventory_gRPC` (перевірка наявності), `I_SQL_Connection`

### Order Service
* **Provides:** `I_Order_gRPC`
* **Requires:** `I_Inventory_gRPC`, `I_Payment_gRPC`, `I_Notification_gRPC`, `I_Shipping_API`, `I_SQL_Connection`

### Inventory Service
* **Provides:** `I_Inventory_gRPC`
* **Requires:** `I_SQL_Connection`

### Payment Service
* **Provides:** `I_Payment_gRPC`
* **Requires:** `I_Payment_API`, `I_SQL_Connection`

### Notification Service
* **Provides:** `I_Notification_gRPC`
* **Requires:** `I_Notification_API`, `I_SQL_Connection`

### Data Access Layer (DAL)
* **Provides:** `I_SQL_Connection`
* **Requires:** `I_DB_Protocol` (TCP/PostgreSQL до Database)

### Database (PostgreSQL)
* **Provides:** `I_DB_Protocol`
* **Requires:** немає