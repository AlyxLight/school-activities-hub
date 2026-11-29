# ER-модель — School Activities Hub

## Назначение

ER-модель описывает основные сущности, атрибуты, ключи и связи, необходимые для MVP School Activities Hub.

Это **логическая модель данных**: она показывает, что требуется хранить системе, но не является готовой SQL-схемой работающей базы данных. Полные определения полей и типов будут согласованы со [словарём данных](data_dictionary.md).

Границы модели определяются [Vision & Scope](../01_vision_and_scope/vision_and_scope.md) и [бизнес-правилами](../02_requirements/business_rules.md).

## 1. Диаграмма сущностей и связей

Нотация — **Crow's Foot**, формат — Mermaid `erDiagram`. Для читаемости на диаграмме представлены основные поля; второстепенные атрибуты перечислены ниже и в словаре данных.

```mermaid
erDiagram
    USER ||--o| STUDENT : "has"
    USER ||--o| TEACHER : "has"
    USER ||--o| PARENT : "has"

    "CLASS" ||--o{ STUDENT : "includes"
    "CLASS" ||--o{ ACTIVITY : "targets"
    TEACHER ||--o{ ACTIVITY : "creates"
    SUBJECT ||--o{ ACTIVITY : "defines"

    STUDENT ||--o{ ENROLLMENT : "makes"
    ACTIVITY ||--o{ ENROLLMENT : "receives"

    STUDENT ||--o{ STUDENT_PARENT : "links"
    PARENT ||--o{ STUDENT_PARENT : "links"

    USER ||--o{ NOTIFICATION : "receives"
    ACTIVITY ||--o{ NOTIFICATION : "concerns"

    USER {
        uuid user_id PK
        string full_name
        string email UK
        string password_hash
        string role
        string account_status
    }
    STUDENT {
        uuid student_id PK
        uuid user_id FK
        uuid class_id FK
    }
    TEACHER {
        uuid teacher_id PK
        uuid user_id FK
        string specialization
    }
    PARENT {
        uuid parent_id PK
        uuid user_id FK
    }
    "CLASS" {
        uuid class_id PK
        int grade_number
        string class_letter
        string academic_year
    }
    STUDENT_PARENT {
        uuid student_parent_id PK
        uuid student_id FK
        uuid parent_id FK
        string relation_type
    }
    SUBJECT {
        uuid subject_id PK
        string subject_name
    }
    ACTIVITY {
        uuid activity_id PK
        uuid teacher_id FK
        uuid subject_id FK
        uuid class_id FK
        string title
        date activity_date
        time start_time
        time end_time
        int participant_limit
        string activity_status
    }
    ENROLLMENT {
        uuid enrollment_id PK
        uuid activity_id FK
        uuid student_id FK
        string enrollment_status
        datetime enrolled_at
        datetime cancelled_at
    }
    NOTIFICATION {
        uuid notification_id PK
        uuid user_id FK
        uuid activity_id FK
        string notification_type
        string text
        datetime created_at
    }
```

**Обозначения:** `PK` — первичный ключ, `FK` — внешний ключ, `UK` — уникальное значение; `||` — ровно одна запись, `o|` — ноль или одна, `o{` — ноль или много. Связь в диаграмме читается в обе стороны: например, одно занятие может иметь много записей, но каждая запись относится ровно к одному занятию.

## 2. Сущности и назначение

| Сущность | Назначение | Основные связи |
|---|---|---|
| `USER` | Учётная запись и общие сведения пользователя | Профиль одной из трёх ролей; уведомления |
| `STUDENT` | Данные ученика | Пользователь, класс, записи на занятия, родители |
| `TEACHER` | Данные учителя | Пользователь, созданные занятия |
| `PARENT` | Данные родителя | Пользователь, связи с детьми |
| `CLASS` | Школьный класс с указанием учебного года | Ученики и занятия |
| `STUDENT_PARENT` | Связь ученика с родителем (разрешает M:N) | `STUDENT`, `PARENT` |
| `SUBJECT` | Справочник школьных предметов | Занятия |
| `ACTIVITY` | Дополнительное занятие | Учитель, предмет, класс, записи, уведомления |
| `ENROLLMENT` | Факт записи ученика с сохранением истории отмен | Ученик и занятие |
| `NOTIFICATION` | Внутреннее уведомление конкретному пользователю | Получатель (`USER`) и занятие |

Дополнительные поля, не показанные на схеме ради читаемости: `USER.phone`, `USER.created_at`, `ACTIVITY.description`, `ACTIVITY.created_at`. Поле `NOTIFICATION` с датой прочтения не вводим, поскольку функция «отметить как прочитанное» отсутствует в MVP.

## 3. Кардинальности и внешние ключи

| Связь | Кардинальность | Внешний ключ |
|---|---|---|
| `USER` — `STUDENT` | 1 → 0..1 | `STUDENT.user_id` |
| `USER` — `TEACHER` | 1 → 0..1 | `TEACHER.user_id` |
| `USER` — `PARENT` | 1 → 0..1 | `PARENT.user_id` |
| `CLASS` — `STUDENT` | 1 → 0..N | `STUDENT.class_id` |
| `CLASS` — `ACTIVITY` | 1 → 0..N | `ACTIVITY.class_id` |
| `TEACHER` — `ACTIVITY` | 1 → 0..N | `ACTIVITY.teacher_id` |
| `SUBJECT` — `ACTIVITY` | 1 → 0..N | `ACTIVITY.subject_id` |
| `STUDENT` — `ENROLLMENT` | 1 → 0..N | `ENROLLMENT.student_id` |
| `ACTIVITY` — `ENROLLMENT` | 1 → 0..N | `ENROLLMENT.activity_id` |
| `STUDENT` — `STUDENT_PARENT` | 1 → 0..N | `STUDENT_PARENT.student_id` |
| `PARENT` — `STUDENT_PARENT` | 1 → 0..N | `STUDENT_PARENT.parent_id` |
| `USER` — `NOTIFICATION` | 1 → 0..N | `NOTIFICATION.user_id` |
| `ACTIVITY` — `NOTIFICATION` | 1 → 0..N | `NOTIFICATION.activity_id` |

Все указанные внешние ключи обязательны для соответствующих записей. Внешние ключи `user_id` в таблицах профилей дополнительно должны быть уникальными, чтобы одному пользователю не соответствовало несколько профилей одной роли.

Наличие конкретного профиля (`STUDENT`, `TEACHER` или `PARENT`) должно соответствовать значению `USER.role`: `student`, `teacher` или `parent`. Роль `admin` не входит в MVP. Само по себе наличие внешних ключей не гарантирует согласованность роли и профиля — это отдельное ограничение системы.

## 4. Ограничения целостности и бизнес-правила

### BR-01, BR-06 — доступность занятия

Запись разрешена только на опубликованное предстоящее занятие, предназначенное для класса ученика. Совпадение `STUDENT.class_id` и `ACTIVITY.class_id` проверяется при записи; обычные внешние ключи этого не обеспечивают.

### BR-02, BR-08 — уникальность активной записи

Для одной пары `activity_id` + `student_id` допускается **не более одной записи со статусом `active`**. Отменённые записи сохраняются; при повторной записи создаётся новая строка `ENROLLMENT`.

Обычный уникальный ключ на паре `activity_id` + `student_id` **не подходит**, потому что он запретит повторную запись после отмены. Возможный способ реализации в PostgreSQL — частичный уникальный индекс, действующий только для строк со статусом `active`. Это пример механизма реализации, а не дополнительная сущность ER-модели.

### BR-03 — лимит участников

Число свободных мест вычисляется по формуле:

`available_places = participant_limit − количество активных ENROLLMENT для данного ACTIVITY`

`available_places` **не хранится отдельным полем** в `ACTIVITY`, чтобы не дублировать производные данные. Проверка лимита и создание записи должны выполняться атомарно: одной проверки количества перед вставкой недостаточно при одновременных запросах.

### BR-07, BR-12 — отмена записей и занятия

При добровольной отмене или отмене самого занятия запись не удаляется: `ENROLLMENT.enrollment_status` изменяется на `cancelled`, а `cancelled_at` фиксирует время отмены.

При отмене занятия система сначала определяет учеников с активными записями и связанных с ними родителей, затем отменяет занятие и активные записи и создаёт соответствующие уведомления. Эти изменения должны выполняться согласованно.

### BR-05, BR-15 — разграничение доступа

`ACTIVITY.teacher_id` определяет учителя-владельца занятия. `STUDENT_PARENT` определяет связи родителя и ребёнка. Эти связи используются для проверки прав на просмотр участников и уведомлений; наличие FK само по себе не заменяет проверок доступа на сервере.

### Дополнительные ограничения

- `USER.email` — уникален.
- `STUDENT_PARENT (student_id, parent_id)` — уникальная пара, чтобы не дублировать одну связь.
- `CLASS (grade_number, class_letter, academic_year)` — уникальная комбинация в рамках одной школы.
- `ACTIVITY.participant_limit` — положительное целое число.
- `ACTIVITY.end_time` — позже `start_time` в пределах `activity_date`.
- `ACTIVITY.activity_date` и время начала при создании должны указывать на будущее.

## 5. Статусы и границы MVP

| Сущность | Используемые статусы MVP | Примечание |
|---|---|---|
| `ACTIVITY` | `published`, `cancelled`, `completed` | В MVP создаётся опубликованное занятие; отдельное сохранение черновиков не предусмотрено. `completed` обозначает завершённое занятие; механизм автоматической смены статуса отдельно не моделируется. |
| `ENROLLMENT` | `active`, `cancelled` | Статусы посещаемости `attended` и `missed` отнесены за пределы MVP. |
| `NOTIFICATION` | Типы `enrollment_confirmed`, `activity_changed`, `activity_cancelled` | Для внутренних уведомлений достаточно записи о событии и получателе; статусы внешней доставки не требуются. |

В текущем `data_dictionary.md` и OpenAPI ещё встречаются поля и статусы из прежней версии (`password`, `admin`, `draft`, `attended`, `missed`, `sending_status`, `sent_at`). Они будут согласованно пересмотрены на следующих этапах. До этого соответствие документов **не является полным**.

## 6. Связь с другими артефактами

- [Vision & Scope](../01_vision_and_scope/vision_and_scope.md) — роли и границы MVP.
- [User Story Map](../02_requirements/user_story_map.md) — функции пользователя.
- [Use Cases](../02_requirements/use_cases.md) — сценарии создания, записи, отмены и уведомлений.
- [Business Rules](../02_requirements/business_rules.md) — ограничения данных и операций.
- [Data Dictionary](data_dictionary.md) — полное описание типов, обязательности и значений полей.
- [API Contract](../05_api/api_contract.md) — данные запросов и ответов.

**Примечание:** приведённая схема — проектная модель, а не отражение существующей production-БД. В примерах используются вымышленные данные.
