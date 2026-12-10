# Практическая работа №5: Методы описания схем баз данных в современных СУБД. Структуры данных СУБД

**Вариант №10:** Гостиничный комплекс

---

## 1. Исходные требования по варианту №10

* **Предметная область:** Гостиничный комплекс.
* **Пользовательские типы:** `ENUM` категории номера; `DOMAIN` для процента скидки (0–100).
* **Сложные структуры данных:** `DATERANGE` (период бронирования с защитой от пересечений дат), `JSONB` (удобства в номере).

---

## 2. Описание схемы в нотации DBML (Database Markup Language)

Данный код предназначен для генерации ER-диаграмм (например, в сервисе dbdiagram.io).

```dbml
Project hotel_complex {
  database_type: 'PostgreSQL'
  Note: 'Схема базы данных информационной системы гостиничного комплекса'
}

Enum room_category {
  standard [note: 'Стандартный номер']
  comfort [note: 'Номер повышенной комфортности']
  junior_suite [note: 'Полулюкс']
  suite [note: 'Люкс']
  presidential [note: 'Президентский люкс']
}

Table guests {
  guest_id integer [pk, increment]
  full_name varchar(120) [not null]
  phone varchar(20) [unique, not null]
  email varchar(100) [unique]
  loyalty_discount integer [default: 0, note: 'Персональная скидка клиента (0-100%)']
  created_at timestamptz [default: `now()`]
}

Table rooms {
  room_id integer [pk, increment]
  room_number varchar(10) [unique, not null, note: 'Номер комнаты, например 101А']
  category room_category [not null, default: 'standard']
  base_price numeric(10,2) [not null, note: 'Базовая стоимость за сутки']
  amenities jsonb [not null, note: 'Удобства в номере (Wi-Fi, мини-бар, вид на море и т.д.)']
}

Table bookings {
  booking_id bigint [pk, increment]
  guest_id integer [not null, ref: > guests.guest_id]
  room_id integer [not null, ref: > rooms.room_id]
  stay_period daterange [not null, note: 'Период проживания [заезд, выезд)']
  applied_discount integer [default: 0, note: 'Примененная скидка на бронь (0-100%)']
  total_price numeric(10,2) [not null, note: 'Итоговая сумма к оплате']
  created_at timestamptz [default: `now()`]
}

Table services_orders {
  order_id integer [pk, increment]
  booking_id bigint [not null, ref: > bookings.booking_id]
  service_name varchar(100) [not null]
  price numeric(10,2) [not null]
  ordered_at timestamptz [default: `now()`]
}
```

---

## 3. Реализация схемы и структур данных на SQL DDL (PostgreSQL)

Чтобы в PostgreSQL заработала **защита от пересечения периодов бронирования** (`DATERANGE`) для одного и того же номера, используется ограничение целостности `EXCLUDE USING GIST` вместе со стандартным расширением `btree_gist`.

```sql
-- 1. Создание изолированного пространства имен (схемы)
CREATE SCHEMA IF NOT EXISTS hotel;
SET search_path TO hotel, public;

-- Подключение расширения, необходимого для проверки пересечений дат по конкретному номеру
CREATE EXTENSION IF NOT EXISTS btree_gist;

-- 2. Создание пользовательского перечисления (ENUM) для категорий номеров
CREATE TYPE room_category AS ENUM (
    'standard',
    'comfort',
    'junior_suite',
    'suite',
    'presidential'
);

-- 3. Создание пользовательского домена (DOMAIN) для процента скидки (от 0 до 100)
CREATE DOMAIN discount_percent AS SMALLINT
    DEFAULT 0
    CHECK (VALUE >= 0 AND VALUE <= 100);

-- 4. Создание явной последовательности для нумерации бронирований
CREATE SEQUENCE seq_booking_number START WITH 10000 INCREMENT BY 1;

-- 5. Таблица гостей отеля
CREATE TABLE guests (
    guest_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    full_name VARCHAR(120) NOT NULL,
    phone VARCHAR(20) NOT NULL UNIQUE,
    email VARCHAR(100) UNIQUE,
    loyalty_discount discount_percent NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- 6. Таблица номерного фонда с полуструктурированным полем JSONB (удобства)
CREATE TABLE rooms (
    room_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    room_number VARCHAR(10) NOT NULL UNIQUE,
    category room_category NOT NULL DEFAULT 'standard',
    base_price NUMERIC(10,2) NOT NULL CHECK (base_price > 0),
    amenities JSONB NOT NULL DEFAULT '{"wifi": true, "tv": true, "air_conditioning": false}'::jsonb
);

-- 7. Таблица бронирований с DATERANGE и защитой от наложения дат
CREATE TABLE bookings (
    booking_id BIGINT PRIMARY KEY DEFAULT nextval('seq_booking_number'),
    guest_id INT NOT NULL REFERENCES guests(guest_id) ON DELETE RESTRICT,
    room_id INT NOT NULL REFERENCES rooms(room_id) ON DELETE RESTRICT,
    stay_period DATERANGE NOT NULL,
    applied_discount discount_percent NOT NULL,
    total_price NUMERIC(10,2) NOT NULL CHECK (total_price >= 0),
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    
    -- Запрещаем пустые или некорректные интервалы дат
    CONSTRAINT chk_valid_stay_period CHECK (NOT isempty(stay_period)),
    
    -- Защита от овербукинга: один и тот же room_id не может иметь пересекающиеся (&&) периоды
    CONSTRAINT excl_room_double_booking EXCLUDE USING GIST (
        room_id WITH =,
        stay_period WITH &&
    )
);

-- 8. Таблица дополнительных услуг к бронированию (трансфер, спа, рум-сервис)
CREATE TABLE services_orders (
    order_id INT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    booking_id BIGINT NOT NULL REFERENCES bookings(booking_id) ON DELETE CASCADE,
    service_name VARCHAR(100) NOT NULL,
    price NUMERIC(10,2) NOT NULL CHECK (price >= 0),
    ordered_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- Индекс GIN для быстрого поиска номеров по удобствам внутри JSONB (например, найти все номера с балконом)
CREATE INDEX idx_rooms_amenities_gin ON rooms USING GIN (amenities);
```

---

## 4. Сравнительный анализ методов описания схем БД (для гостиничного комплекса)

| Метод описания | Преимущества в контексте задачи | Недостатки в контексте задачи | Когда лучше применять |
| :--- | :--- | :--- | :--- |
| **SQL DDL** (PostgreSQL) | Позволяет напрямую реализовать сложную логику защиты от двойного бронирования (`EXCLUDE USING GIST` + `DATERANGE`), домены скидок и GIN-индексы для поиска по удобствам. | Код сложнее читать менеджерам и заказчикам; жесткая привязка к синтаксису PostgreSQL. | При финальном развертывании базы на сервере и настройке строгих правил целостности данных. |
| **DBML** | Позволяет быстро нарисовать наглядную схему связей «Гость — Бронь — Номер» и согласовать структуру с владельцем отеля или командой разработки. | Не умеет описывать сложные ограничения вроде запрета пересечения дат (`EXCLUDE`) или проверки диапазона скидки. | На этапе проектирования архитектуры, составления документации и обсуждения структуры с командой. |
| **ORM-миграции** (например, Prisma, Alembic, EF Core) | Удобно обновлять таблицы по мере развития сайта отеля (например, быстро добавить новую колонку в таблицу услуг) прямо из кода бэкенда. | Плохо поддерживают продвинутые типы PostgreSQL (`DATERANGE`, `DOMAIN`, GiST-индексы) — для защиты от овербукинга все равно придется писать чистый SQL-код внутри миграции. | При повседневной разработке веб-сервиса бронирования и личного кабинета гостя. |

---

## 5. Ответы на контрольные вопросы

1. **Зачем нужны схемы (пространства имен `CREATE SCHEMA`) в PostgreSQL?**
   Схема позволяет логически сгруппировать таблицы, типы и последовательности одного модуля или приложения внутри одной базы данных. Это защищает от конфликтов имен (например, таблица `hotel.users` не пересечется с `accounting.users`) и упрощает разграничение прав доступа между разными группами пользователей.

2. **В чем разница между `ENUM` и `DOMAIN`?**
   `ENUM` (перечисление) задает жесткий фиксированный список допустимых текстовых значений (например, категории номеров: `standard`, `suite`). `DOMAIN` (домен) — это обёртка над уже существующим базовым типом данных (например, `SMALLINT` или `VARCHAR`), на которую навешаны правила проверки (`CHECK`) и значения по умолчанию (например, число от 0 до 100 для скидки).

3. **Какие преимущества дает использование типа `JSONB` по сравнению с обычными столбцами или типом `JSON`?**
   `JSONB` хранит данные в бинарном разобранном виде. В отличие от обычного `JSON` (который хранится как текст), `JSONB` не требует повторного парсинга при каждом чтении и поддерживает быструю индексацию (через индекс `GIN`). Для гостиницы это удобно тем, что набор удобств в номерах может постоянно меняться (сегодня добавили кофемашину, завтра — халаты), и для этого не придется каждый раз менять структуру таблицы `rooms`.

4. **Как работают диапазонные типы (`DATERANGE`) и зачем они нужны?**
   Диапазонные типы хранят сразу два значения — начало и конец интервала — в одном поле. Они позволяют использовать встроенные математические операторы (например, `&&` для проверки пересечения периодов или `@>` для проверки, входит ли дата в интервал) и строить на их основе защиту от наложения записей на уровне самой СУБД.
