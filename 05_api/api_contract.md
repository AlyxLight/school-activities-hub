# API Contract MVP — School Activities Hub

## Назначение

Документ описывает проектируемый REST API веб-приложения School Activities Hub: методы, параметры, запросы, ответы, права доступа и ошибки. Это **проектный контракт**, а не документация работающего сервера. Машиночитаемая версия будет согласована в [OpenAPI](openapi.yaml).

Основание: [Vision & Scope](../01_vision_and_scope/vision_and_scope.md), [Use Cases](../02_requirements/use_cases.md), [Business Rules](../02_requirements/business_rules.md), [ER-модель](../04_data_model/erd.md) и [словарь данных](../04_data_model/data_dictionary.md).

## 1. Общие соглашения

| Параметр | Решение для MVP |
|---|---|
| Формат | REST; JSON для тел запросов и ответов |
| Базовый путь | `/v1` |
| Авторизация | `Authorization: Bearer <access_token>` |
| Роли | `student`, `teacher`, `parent` |
| Путь `me` | Пользователь определяется сервером из токена |
| Идентификаторы | UUID в строковом формате |
| Дата/время занятия | `YYYY-MM-DD` и `HH:MM` по местному времени школы |
| Системные временные метки | ISO 8601 в UTC, например `2027-02-15T12:20:00Z` |
| Ошибки | JSON с полями `code`, `message` |

**Допущения:** существующие учётные записи и механизм выдачи токенов считаются внешними условиями. Операции входа, регистрации, восстановления пароля и обновления токенов не проектируются. Все методы требуют действительного токена. При отсутствии токена сервер возвращает `401 UNAUTHENTICATED`; при нехватке полномочий — `403 ACCESS_DENIED`.

Система рассчитана на одну школу. Пагинация и расширенная сортировка не проектируются в MVP. Для получения вариантов предметов и классов предусмотрены два простых справочных метода.

При изменении нескольких связанных записей (например, записи ученика и уведомлений) требуется согласованное сохранение данных. Технический механизм транзакции относится к реализации.

## 2. Сводка операций

| Метод | Путь | Роль | Назначение | UC |
|---|---|---|---|---|
| GET | `/subjects` | Ученик, учитель | Справочник предметов | UC-01, UC-06 |
| GET | `/classes` | Ученик, учитель | Справочник классов | UC-01, UC-06 |
| GET | `/activities` | Ученик, учитель | Каталог занятий | UC-01 |
| GET | `/activities/{activityId}` | Ученик, учитель | Карточка занятия | UC-02 |
| POST | `/activities` | Учитель | Создать и опубликовать | UC-06 |
| PUT | `/activities/{activityId}` | Автор занятия | Изменить занятие | UC-07 |
| PATCH | `/activities/{activityId}/cancel` | Автор занятия | Отменить занятие | UC-08 |
| GET | `/teachers/me/activities` | Учитель | Собственные занятия | UC-11 |
| GET | `/activities/{activityId}/participants` | Автор занятия | Список участников | UC-09 |
| POST | `/activities/{activityId}/enrollments` | Ученик | Записаться | UC-03 |
| DELETE | `/enrollments/{enrollmentId}` | Владелец записи | Отменить запись | UC-04 |
| GET | `/students/me/enrollments` | Ученик | Будущие записи | UC-05 |
| GET | `/notifications` | Ученик, родитель | Свои уведомления | UC-10 |

Все маршруты указаны относительно `/v1`.

## 3. Справочники

### 3.1. `GET /subjects`

**Доступ:** `student`, `teacher`. Возвращает предметы для выбора при создании занятия и для фильтра.

**`200 OK`:**

```json
{
  "items": [
    {"id": "e5a80c73-3a5b-4a2d-b98d-33fa2b88ebaf", "name": "Английский язык"}
  ]
}
```

### 3.2. `GET /classes`

**Доступ:** `student`, `teacher`. Возвращает классы текущей школы.

**`200 OK`:**

```json
{
  "items": [
    {
      "id": "f70ddf2d-11e7-48f2-aed9-2fd8dcd76553",
      "gradeNumber": 9,
      "classLetter": "Б",
      "academicYear": "2026/2027",
      "name": "9Б"
    }
  ]
}
```

`name` вычисляется из параллели и буквы и не хранится отдельным полем в таблице `CLASS`.

## 4. Занятия

### 4.1. `GET /activities` — каталог занятий

**Доступ:** `student`, `teacher`.

| Query-параметр | Тип | Обяз. | Значение |
|---|---|:---:|---|
| `subjectId` | UUID | Нет | Предмет |
| `classId` | UUID | Нет | Класс |
| `dateFrom` | date | Нет | Начало периода включительно |
| `dateTo` | date | Нет | Конец периода включительно |

Фильтры можно применять по отдельности и вместе (логическое И). При `dateFrom > dateTo` — `400 VALIDATION_ERROR`. Возвращаются только занятия со статусом `published`, которые ещё не начались. При отсутствии совпадений `items` — пустой массив.

**Пример:** `GET /v1/activities?dateFrom=2027-02-01&dateTo=2027-02-28`

**`200 OK`:**

```json
{
  "items": [
    {
      "id": "b7f3f6b2-2f43-4d8a-9c8f-9f2d1c1a1111",
      "title": "Консультация по ОГЭ",
      "subjectId": "e5a80c73-3a5b-4a2d-b98d-33fa2b88ebaf",
      "subject": "Английский язык",
      "classId": "f70ddf2d-11e7-48f2-aed9-2fd8dcd76553",
      "className": "9Б",
      "date": "2027-02-18",
      "startTime": "15:30",
      "endTime": "16:15",
      "availablePlaces": 4,
      "status": "published"
    }
  ]
}
```

`availablePlaces` вычисляется как `participant_limit − количество активных ENROLLMENT`, в базе отдельное поле не хранится.

### 4.2. `GET /activities/{activityId}` — карточка занятия

**Доступ:** `student`, `teacher`. Ученик видит опубликованные занятия; если занятие отменено после его записи, ученик может открыть карточку по прежней ссылке и увидеть новый статус. Учитель может видеть собственные занятия, в том числе отменённые и завершённые.

**Path:** `activityId` (UUID).

**`200 OK`:**

```json
{
  "id": "b7f3f6b2-2f43-4d8a-9c8f-9f2d1c1a1111",
  "title": "Консультация по ОГЭ",
  "description": "Разбор заданий письменной части",
  "subjectId": "e5a80c73-3a5b-4a2d-b98d-33fa2b88ebaf",
  "subject": "Английский язык",
  "classId": "f70ddf2d-11e7-48f2-aed9-2fd8dcd76553",
  "className": "9Б",
  "teacherName": "Иванов Иван Иванович",
  "date": "2027-02-18",
  "startTime": "15:30",
  "endTime": "16:15",
  "participantLimit": 15,
  "availablePlaces": 4,
  "status": "published"
}
```

`description` может быть `null`. При отсутствии мест карточка доступна, но запись будет отклонена. **Ошибки:** `400 VALIDATION_ERROR`, `403 ACCESS_DENIED`, `404 ACTIVITY_NOT_FOUND`.

### 4.3. `POST /activities` — создать и опубликовать занятие

**Доступ:** `teacher`. `teacherId` определяется по токену; передавать чужой `teacherId` нельзя.

**Request body:**

```json
{
  "title": "Консультация по ОГЭ",
  "description": "Разбор заданий письменной части",
  "subjectId": "e5a80c73-3a5b-4a2d-b98d-33fa2b88ebaf",
  "classId": "f70ddf2d-11e7-48f2-aed9-2fd8dcd76553",
  "date": "2027-02-18",
  "startTime": "15:30",
  "endTime": "16:15",
  "participantLimit": 15
}
```

Все поля обязательны, кроме `description`. Дата и время начала — в будущем, окончание позже начала в пределах той же даты, лимит — целое число больше нуля. Класс и предмет должны существовать (BR-09).

**`201 Created`:**

```json
{
  "id": "b7f3f6b2-2f43-4d8a-9c8f-9f2d1c1a1111",
  "status": "published"
}
```

Занятие сразу становится `published`; сохранение черновика не входит в MVP. Заголовок ответа: `Location: /v1/activities/{activityId}`.

**Ошибки:** `400 VALIDATION_ERROR`, `403 ACCESS_DENIED`, `404 REFERENCE_NOT_FOUND`.

### 4.4. `PUT /activities/{activityId}` — изменить занятие

**Доступ:** только учитель-создатель.

**Request body:** полный набор редактируемых полей, **аналогичный `POST /activities`**. `PUT` означает полную замену редактируемых параметров, поэтому частичное тело не принимается.

**`200 OK`:**

```json
{
  "id": "b7f3f6b2-2f43-4d8a-9c8f-9f2d1c1a1111",
  "status": "published"
}
```

**Проверки:** занятие опубликовано и ещё не началось; новый лимит не ниже числа активных записей; нельзя сменить класс при наличии активных записей; при изменении даты/времени создаются внутренние уведомления ученикам с активными записями и их родителям (BR-05, BR-10, BR-11, BR-14).

**Ошибки:** `400 VALIDATION_ERROR`, `403 ACCESS_DENIED`, `404 ACTIVITY_NOT_FOUND` / `REFERENCE_NOT_FOUND`, `409 ACTIVITY_NOT_EDITABLE` / `LIMIT_BELOW_ENROLLMENTS` / `CLASS_CHANGE_NOT_ALLOWED`.

### 4.5. `PATCH /activities/{activityId}/cancel` — отменить занятие

**Доступ:** учитель-создатель. **Тело запроса отсутствует**: причина отмены в модели MVP не хранится.

**`200 OK`:**

```json
{
  "id": "b7f3f6b2-2f43-4d8a-9c8f-9f2d1c1a1111",
  "status": "cancelled"
}
```

Перед отменой система определяет учеников с активными записями и связанных родителей. Затем согласованно переводит занятие и активные записи в `cancelled`, заполняет `cancelled_at` и создаёт внутренние уведомления (BR-04, BR-12).

**Ошибки:** `400 VALIDATION_ERROR`, `403 ACCESS_DENIED`, `404 ACTIVITY_NOT_FOUND`, `409 ACTIVITY_NOT_CANCELLABLE`.

### 4.6. `GET /teachers/me/activities` — мои занятия учителя

**Доступ:** `teacher`. Возвращаются все созданные учителем занятия со статусами `published`, `cancelled`, `completed`.

**`200 OK`:**

```json
{
  "items": [
    {
      "id": "b7f3f6b2-2f43-4d8a-9c8f-9f2d1c1a1111",
      "title": "Консультация по ОГЭ",
      "subject": "Английский язык",
      "className": "9Б",
      "date": "2027-02-18",
      "startTime": "15:30",
      "endTime": "16:15",
      "status": "published",
      "activeEnrollments": 11,
      "participantLimit": 15
    }
  ]
}
```

Пустой список возвращается как `{"items": []}`.

### 4.7. `GET /activities/{activityId}/participants` — участники

**Доступ:** только учитель-создатель. Возвращаются ученики с активными записями, чужие списки недоступны.

**`200 OK`:**

```json
{
  "items": [
    {
      "studentId": "c78b4b22-51fb-497b-8c37-55729a644b32",
      "fullName": "Петров Пётр",
      "className": "9Б",
      "enrolledAt": "2027-02-15T12:20:00Z"
    }
  ]
}
```

**Ошибки:** `400 VALIDATION_ERROR`, `403 ACCESS_DENIED`, `404 ACTIVITY_NOT_FOUND`.

## 5. Записи учеников

### 5.1. `POST /activities/{activityId}/enrollments` — записаться

**Доступ:** `student`. Тела запроса нет; `studentId` определяется по токену.

Перед созданием записи сервер проверяет статус и время занятия, соответствие класса, свободные места и отсутствие повторной активной записи (BR-01, BR-02, BR-03, BR-06, BR-08). Проверка и сохранение выполняются атомарно, включая защиту от конкурирующих запросов.

**`201 Created`:**

```json
{
  "id": "e2c4bcd7-72c4-4b91-8c0c-b1e6c6a22222",
  "activityId": "b7f3f6b2-2f43-4d8a-9c8f-9f2d1c1a1111",
  "status": "active",
  "enrolledAt": "2027-02-15T12:20:00Z"
}
```

Система создаёт внутренние уведомления ученику и связанным родителям. Ранее отменённая запись не препятствует повторной записи.

| HTTP | `code` | Причина |
|---|---|---|
| 400 | `VALIDATION_ERROR` | Некорректный `activityId` |
| 403 | `ACCESS_DENIED` | Нет роли ученика или класс не совпадает |
| 404 | `ACTIVITY_NOT_FOUND` | Занятие отсутствует |
| 409 | `ACTIVITY_NOT_AVAILABLE` | Не опубликовано или уже началось |
| 409 | `NO_AVAILABLE_PLACES` | Нет свободных мест |
| 409 | `ALREADY_ENROLLED` | Активная запись уже существует |

При ошибке новая запись и уведомление об успехе не создаются.

### 5.2. `DELETE /enrollments/{enrollmentId}` — отменить запись

**Доступ:** ученик-владелец записи. Допускается только для активной записи до начала занятия (BR-07).

**`200 OK`:**

```json
{
  "id": "e2c4bcd7-72c4-4b91-8c0c-b1e6c6a22222",
  "status": "cancelled"
}
```

**Soft delete:** запись остаётся в БД, получает статус `cancelled`, заполняется `cancelled_at`, место освобождается.

**Ошибки:** `400 VALIDATION_ERROR`, `403 ACCESS_DENIED`, `404 ENROLLMENT_NOT_FOUND`, `409 ENROLLMENT_NOT_CANCELLABLE`.

### 5.3. `GET /students/me/enrollments` — мои будущие записи

**Доступ:** `student`. Только активные записи на опубликованные предстоящие занятия.

**`200 OK`:**

```json
{
  "items": [
    {
      "enrollmentId": "e2c4bcd7-72c4-4b91-8c0c-b1e6c6a22222",
      "activityId": "b7f3f6b2-2f43-4d8a-9c8f-9f2d1c1a1111",
      "title": "Консультация по ОГЭ",
      "subject": "Английский язык",
      "date": "2027-02-18",
      "startTime": "15:30",
      "endTime": "16:15",
      "status": "active"
    }
  ]
}
```

## 6. Внутренние уведомления

### 6.1. `GET /notifications` — свои уведомления

**Доступ:** `student`, `parent`. Пользователь видит только уведомления, для которых `NOTIFICATION.user_id` совпадает с текущей учётной записью.

**`200 OK`:**

```json
{
  "items": [
    {
      "id": "024c0bd1-2949-42d2-abd5-507a863243bd",
      "activityId": "b7f3f6b2-2f43-4d8a-9c8f-9f2d1c1a1111",
      "type": "enrollment_confirmed",
      "text": "Вы записаны на консультацию по ОГЭ 18 февраля в 15:30",
      "createdAt": "2027-02-15T12:20:01Z"
    }
  ]
}
```

Типы: `enrollment_confirmed`, `activity_changed`, `activity_cancelled`. Сортировка — от новых к старым. Для родителя текст должен различать детей, если их несколько. Признак прочтения и внешняя доставка (email/SMS/push) в MVP отсутствуют.

## 7. Общие HTTP-коды и ошибки

| HTTP | Назначение |
|---|---|
| `200 OK` | Успешное чтение или изменение |
| `201 Created` | Создано занятие либо запись |
| `400 Bad Request` | Ошибка валидации |
| `401 Unauthorized` | Пользователь не аутентифицирован |
| `403 Forbidden` | Нет прав |
| `404 Not Found` | Ресурс или справочное значение не найдено |
| `409 Conflict` | Конфликт с текущим состоянием или бизнес-правилом |

**Формат ошибки:**

```json
{
  "code": "NO_AVAILABLE_PLACES",
  "message": "На занятии больше нет свободных мест"
}
```

| `code` | Значение |
|---|---|
| `VALIDATION_ERROR` | Некорректные данные |
| `UNAUTHENTICATED` | Нет действительного токена |
| `ACCESS_DENIED` | Недостаточно прав |
| `REFERENCE_NOT_FOUND` | Не найден класс или предмет |
| `ACTIVITY_NOT_FOUND` | Занятие не найдено |
| `ACTIVITY_NOT_AVAILABLE` | Нельзя записаться в текущем состоянии |
| `ACTIVITY_NOT_EDITABLE` | Нельзя изменить занятие |
| `ACTIVITY_NOT_CANCELLABLE` | Нельзя отменить занятие |
| `LIMIT_BELOW_ENROLLMENTS` | Новый лимит слишком мал |
| `CLASS_CHANGE_NOT_ALLOWED` | Нельзя изменить класс при активных записях |
| `NO_AVAILABLE_PLACES` | Места закончились |
| `ALREADY_ENROLLED` | Ученик уже записан |
| `ENROLLMENT_NOT_FOUND` | Запись не найдена |
| `ENROLLMENT_NOT_CANCELLABLE` | Запись нельзя отменить |

Для всех операций возможен `401 UNAUTHENTICATED`; при проверке прав возможен `403 ACCESS_DENIED`, даже если они не повторены в каждом разделе.

## 8. Соответствие модели данных

| Поля API | Источник |
|---|---|
| `activityId`, `id` занятия | `ACTIVITY.activity_id` |
| `title`, `date`, `startTime`, `endTime` | `ACTIVITY.title`, `activity_date`, `start_time`, `end_time` |
| `subjectId`, `subject` | `ACTIVITY.subject_id` + `SUBJECT.subject_name` |
| `classId`, `className` | `ACTIVITY.class_id` + поля `CLASS` |
| `teacherName` | `ACTIVITY.teacher_id` → `TEACHER` → `USER.full_name` |
| `availablePlaces` | Расчёт из `participant_limit` и активных `ENROLLMENT` |
| `enrollmentId`, `enrolledAt`, `status` записи | Поля `ENROLLMENT` |
| `type`, `text`, `createdAt` уведомления | Поля `NOTIFICATION` |

API использует `camelCase`, модель данных — `snake_case`. Статусы имеют строчные значения, согласованные со словарём данных. Токен определяет текущего пользователя, поэтому маршруты `me` не принимают идентификаторы других лиц.

## 9. Связь с другими артефактами

- [Vision & Scope](../01_vision_and_scope/vision_and_scope.md) — цели и границы MVP.
- [Use Cases](../02_requirements/use_cases.md) — действия пользователя и альтернативные сценарии.
- [Business Rules](../02_requirements/business_rules.md) — ограничения BR-01–BR-15.
- [ER-модель](../04_data_model/erd.md) и [словарь данных](../04_data_model/data_dictionary.md) — структура данных.
- [OpenAPI](openapi.yaml) — машиночитаемый контракт.
- [Sequence Diagram](../06_sequence_diagrams/enrollment_sequence.md) — взаимодействие компонентов при записи.
- [UI-прототип](../07_ui_prototype/screens.md) — пользовательские экраны.

**Статус:** проектная спецификация API для аналитического кейса; сервер не реализован и операции не тестировались в работающей системе.
