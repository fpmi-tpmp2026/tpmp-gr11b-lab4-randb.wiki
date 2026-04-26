# Схема базы данных

## ERD-диаграмма

```mermaid
erDiagram
    FLEET_USERS {
        INTEGER user_id PK
        TEXT    username UK
        TEXT    password
        TEXT    role
        INTEGER driver_id FK
    }

    FLEET_CARS {
        INTEGER car_id PK
        TEXT    license_plate UK
        TEXT    brand
        INTEGER initial_mileage
        REAL    capacity
    }

    FLEET_DRIVERS {
        INTEGER driver_id PK
        TEXT    employee_id UK
        TEXT    last_name
        TEXT    category
        INTEGER experience
        TEXT    address
        INTEGER birth_year
    }

    FLEET_ORDERS {
        INTEGER order_id PK
        DATE    order_date
        INTEGER driver_id FK
        INTEGER car_id FK
        REAL    distance_km
        REAL    cargo_weight
        REAL    transport_cost
    }

    FLEET_EARNINGS {
        INTEGER earnings_id PK
        INTEGER driver_id FK
        DATE    period_start
        DATE    period_end
        REAL    total_earnings
    }

    FLEET_DRIVERS ||--o{ FLEET_ORDERS   : "выполняет"
    FLEET_CARS    ||--o{ FLEET_ORDERS   : "используется в"
    FLEET_DRIVERS ||--o{ FLEET_EARNINGS : "получает"
    FLEET_DRIVERS ||--o| FLEET_USERS    : "имеет учётную запись"
```

---

## Описание таблиц

### FLEET_USERS — пользователи системы
Хранит учётные данные для аутентификации. Роль `admin` или `driver`.

### FLEET_CARS — автомобили
Содержит технические характеристики каждого автомобиля: госномер, марка, начальный пробег, грузоподъёмность.

### FLEET_DRIVERS — водители
Персональные данные водителей: табельный номер, ФИО, категория, стаж, адрес, год рождения.

### FLEET_ORDERS — заказы
Записи о выполненных перевозках. Связывает водителя с автомобилем. Содержит километраж, массу груза и стоимость.

### FLEET_EARNINGS — начисленная зарплата
Вспомогательная таблица, заполняемая функциями `fn_calculate_earnings` и `fn_calculate_driver_earnings`. Хранит итоги расчёта зарплаты за период.

---

## Триггер

```sql
CREATE TRIGGER trg_check_cargo
BEFORE INSERT ON FLEET_ORDERS
BEGIN
    SELECT CASE
        WHEN NEW.cargo_weight > (
            SELECT capacity FROM FLEET_CARS WHERE car_id = NEW.car_id
        )
        THEN RAISE(ABORT, 'Cargo weight exceeds vehicle capacity')
    END;
END;
```

Триггер выполняется **до** вставки каждой строки в `FLEET_ORDERS` и отменяет операцию, если масса груза превышает грузоподъёмность автомобиля.

---

## Ссылка на SQL-скрипт

Файл [`docs/schema.sql`](../docs/schema.sql) содержит полную схему базы данных с тестовыми данными для импорта в **DB Browser for SQLite** или **Valentina Studio**.

### Импорт в DB Browser for SQLite

1. File → New Database → `autopark.db`
2. File → Import → Database from SQL file → выбрать `schema.sql`
3. Write Changes
