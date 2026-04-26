# Спецификация проекта

## 1. Диаграмма классов

Описывает структуру файлов проекта и связи между модулями.

```mermaid
classDiagram
    class db {
        +db_connect(path) sqlite3*
        +db_close(db) void
        +db_init(db) int
        +db_execute(db, sql) int
    }

    class auth {
        +User user_id
        +User username
        +User role
        +User driver_id
        +auth_login(db, username, password, User) int
        +auth_register(db, username, password, role, driver_id) int
        +auth_change_password(db, user_id, old, new) int
    }

    class cars {
        +Car car_id
        +Car license_plate
        +Car brand
        +Car initial_mileage
        +Car capacity
        +car_add(db, Car) int
        +car_update(db, Car) int
        +car_delete(db, id) int
        +car_get_by_id(db, id, Car) int
        +car_list_all(db) void
        +car_report_mileage_cargo(db, plate) void
        +car_max_mileage_report(db) void
    }

    class drivers {
        +Driver driver_id
        +Driver employee_id
        +Driver last_name
        +Driver category
        +Driver experience
        +Driver address
        +Driver birth_year
        +driver_add(db, Driver) int
        +driver_update(db, Driver) int
        +driver_delete(db, id) int
        +driver_get_by_id(db, id, Driver) int
        +driver_list_all(db) void
        +driver_orders_by_period(db, name, from, to) void
        +driver_stats_all(db) void
        +driver_min_trips_report(db) void
    }

    class orders {
        +Order order_id
        +Order order_date
        +Order driver_id
        +Order car_id
        +Order distance_km
        +Order cargo_weight
        +Order transport_cost
        +order_add(db, Order) int
        +order_update(db, Order) int
        +order_delete(db, id) int
        +order_list_all(db) void
        +order_list_by_driver_id(db, id) void
        +fn_calculate_earnings(db, from, to) int
        +fn_calculate_driver_earnings(db, name, from, to) int
    }

    class main {
        +main() int
        +menu_admin(db) void
        +menu_cars(db) void
        +menu_drivers(db) void
        +menu_orders(db) void
        +menu_driver_self(db, User) void
    }

    main --> db : uses
    main --> auth : uses
    main --> cars : uses
    main --> drivers : uses
    main --> orders : uses
    auth --> db : uses
    cars --> db : uses
    drivers --> db : uses
    orders --> db : uses
    orders --> cars : depends
    orders --> drivers : depends
```

---

## 2. Диаграмма деятельности — «Войти в систему»

```mermaid
flowchart TD
    Start([Начало]) --> InputCreds[Ввести логин и пароль]
    InputCreds --> QueryDB[(Запрос к FLEET_USERS)]
    QueryDB --> Found{Найден?}
    Found -- Нет --> ErrorMsg[Вывести: Invalid credentials]
    ErrorMsg --> Retry{Повторить?}
    Retry -- Да --> InputCreds
    Retry -- Нет --> End([Конец])
    Found -- Да --> CheckRole{Роль?}
    CheckRole -- admin --> AdminMenu[Открыть Admin Panel]
    CheckRole -- driver --> DriverMenu[Открыть Driver Menu]
    AdminMenu --> End
    DriverMenu --> End
```

---

## 3. Диаграмма деятельности — «CRUD Заказ»

```mermaid
flowchart TD
    Start([Начало]) --> SelectOp[Выбрать операцию]
    SelectOp --> Op{Операция}

    Op -- Добавить --> InputOrder[Ввести данные заказа]
    InputOrder --> CheckCargo{Груз ≤ грузоподъёмности?}
    CheckCargo -- Нет --> ErrCargo[Ошибка: превышение грузоподъёмности]
    ErrCargo --> End
    CheckCargo -- Да --> SaveOrder[(INSERT INTO FLEET_ORDERS)]
    SaveOrder --> Success[Заказ добавлен]
    Success --> End

    Op -- Изменить --> SelectID1[Ввести ID заказа]
    SelectID1 --> InputUpdate[Ввести новые данные]
    InputUpdate --> UpdateDB[(UPDATE FLEET_ORDERS)]
    UpdateDB --> End

    Op -- Удалить --> SelectID2[Ввести ID заказа]
    SelectID2 --> DeleteDB[(DELETE FROM FLEET_ORDERS)]
    DeleteDB --> End

    Op -- Список --> ListDB[(SELECT FROM FLEET_ORDERS)]
    ListDB --> PrintList[Вывести таблицу]
    PrintList --> End

    End([Конец])
```

---

## 4. Диаграмма последовательности — «Войти в систему»

```mermaid
sequenceDiagram
    actor User
    participant main
    participant auth
    participant db as SQLite DB

    User->>main: Ввести username, password
    main->>auth: auth_login(db, username, password, &user)
    auth->>db: SELECT user_id, role, driver_id WHERE username=? AND password=?
    db-->>auth: row / empty
    alt Запись найдена
        auth-->>main: return 0, заполнен User
        main-->>User: "Welcome, <name>! Role: <role>"
        main->>main: menu_admin() или menu_driver_self()
    else Не найдена
        auth-->>main: return -1
        main-->>User: "Invalid username or password."
    end
```

---

## 5. Диаграмма последовательности — «CRUD Автомобиль»

```mermaid
sequenceDiagram
    actor Admin
    participant main
    participant cars
    participant db as SQLite DB

    Admin->>main: Выбрать Cars → Add car
    main->>Admin: Запрос: plate, brand, mileage, capacity
    Admin->>main: Ввод данных
    main->>cars: car_add(db, &car)
    cars->>db: INSERT INTO FLEET_CARS(...)
    alt Успех
        db-->>cars: SQLITE_DONE
        cars-->>main: return 0
        main-->>Admin: "Added."
    else Ошибка (дублирующий номер)
        db-->>cars: SQLITE_CONSTRAINT
        cars-->>main: return -1
        main-->>Admin: "Error."
    end
```

---

## 6. Диаграмма компонентов

```mermaid
graph TB
    subgraph binaries["bin/"]
        EXE[autopark]
        T1[test_cars]
        T2[test_drivers]
        T3[test_orders]
    end

    subgraph sources["src/"]
        MAIN[main.c]
        DB[db.c]
        AUTH[auth.c]
        CARS[cars.c]
        DRV[drivers.c]
        ORD[orders.c]
    end

    subgraph headers["includes/"]
        DBH[db.h]
        AUTHH[auth.h]
        CARSH[cars.h]
        DRVH[drivers.h]
        ORDH[orders.h]
    end

    subgraph tests_dir["tests/"]
        TC[test_cars.c]
        TD[test_drivers.c]
        TO[test_orders.c]
    end

    subgraph docs_dir["docs/"]
        SQL[schema.sql]
    end

    subgraph ci[".github/workflows/"]
        YML[c-cpp.yml]
    end

    MAIN --> DBH & AUTHH & CARSH & DRVH & ORDH
    DB --> DBH
    AUTH --> AUTHH & DBH
    CARS --> CARSH & DBH
    DRV --> DRVH & DBH
    ORD --> ORDH & DBH

    EXE --> MAIN & DB & AUTH & CARS & DRV & ORD
    T1 --> TC & DB & CARS
    T2 --> TD & DB & DRV
    T3 --> TO & DB & CARS & DRV & ORD

    DB -.SQLite3 lib.-> EXE

    YML -.triggers.-> EXE
    YML -.triggers.-> T1 & T2 & T3
```
