# Проектирование приложения «Планировщик задач» (ПЗ-2026)

Проектная документация по ТЗ (шифр ПЗ-2026): схема базы данных, микросервисная архитектура, контракты API, сценарии запросов и функциональная карта приложения.

## Содержание

1. [ER-диаграмма с сущностями](#1-er-диаграмма-с-сущностями)
2. [Схема сервисов приложения](#2-схема-сервисов-приложения)
3. [Основные запросы и сценарии взаимодействия](#3-основные-запросы-и-сценарии-взаимодействия)
4. [Mind-map (функциональная карта)](#4-mind-map-функциональная-карта)

\---

## 1\. ER-диаграмма с сущностями

### Перечень сущностей

По требованиям разделов 3 и 6 ТЗ в базе данных выделены 7 таблиц:

1. `User` — учётная запись пользователя.
2. `Task` — пользовательская задача (название, описание, сроки, ссылки на статус и приоритет).
3. `TaskStatus` — справочник статусов задачи (`Новая`, `В работе`, `Выполнена` по п. 3.7 ТЗ).
4. `Priority` — справочник приоритетов (`Низкий`, `Средний`, `Высокий` по п. 3.8 ТЗ).
5. `Tag` — пользовательские теги для группировки задач.
6. `TaskTag` — промежуточная таблица для связи *Many-to-Many* между задачами и тегами.
7. `Session` — активные сессии авторизации и токены обновления.

### Атрибуты сущностей

#### 1\. `User` (Пользователи)

|Название поля|Тип данных|Ограничения|
|-|-|-|
|`id`|`UUID`|`PRIMARY KEY`, `NOT NULL`|
|`name`|`VARCHAR(100)`|`NOT NULL`|
|`email`|`VARCHAR(255)`|`NOT NULL`, `UNIQUE`|
|`password\_hash`|`VARCHAR(255)`|`NOT NULL`|
|`created\_at`|`TIMESTAMP`|`NOT NULL`, `DEFAULT NOW()`|

#### 2\. `TaskStatus` (Справочник статусов)

|Название поля|Тип данных|Ограничения|
|-|-|-|
|`id`|`SERIAL`|`PRIMARY KEY`, `NOT NULL`|
|`code`|`VARCHAR(30)`|`NOT NULL`, `UNIQUE`|
|`name`|`VARCHAR(50)`|`NOT NULL`, `UNIQUE`|

#### 3\. `Priority` (Справочник приоритетов)

|Название поля|Тип данных|Ограничения|
|-|-|-|
|`id`|`SERIAL`|`PRIMARY KEY`, `NOT NULL`|
|`code`|`VARCHAR(30)`|`NOT NULL`, `UNIQUE`|
|`name`|`VARCHAR(50)`|`NOT NULL`, `UNIQUE`|
|`weight`|`INT`|`NOT NULL`|

#### 4\. `Task` (Задачи)

|Название поля|Тип данных|Ограничения|
|-|-|-|
|`id`|`UUID`|`PRIMARY KEY`, `NOT NULL`|
|`user\_id`|`UUID`|`FOREIGN KEY (User.id)`, `NOT NULL`|
|`title`|`VARCHAR(255)`|`NOT NULL`|
|`description`|`TEXT`|`NULL`|
|`created\_at`|`TIMESTAMP`|`NOT NULL`, `DEFAULT NOW()`|
|`due\_date`|`TIMESTAMP`|`NULL`|
|`status\_id`|`INT`|`FOREIGN KEY (TaskStatus.id)`, `NOT NULL`|
|`priority\_id`|`INT`|`FOREIGN KEY (Priority.id)`, `NOT NULL`|

#### 5\. `Tag` (Теги)

|Название поля|Тип данных|Ограничения|
|-|-|-|
|`id`|`UUID`|`PRIMARY KEY`, `NOT NULL`|
|`user\_id`|`UUID`|`FOREIGN KEY (User.id)`, `NOT NULL`|
|`name`|`VARCHAR(50)`|`NOT NULL`, `UNIQUE (user\_id, name)`|

#### 6\. `TaskTag` (Связь задач и тегов — Many-to-Many)

|Название поля|Тип данных|Ограничения|
|-|-|-|
|`task\_id`|`UUID`|`PRIMARY KEY`, `FOREIGN KEY (Task.id)`, `NOT NULL`|
|`tag\_id`|`UUID`|`PRIMARY KEY`, `FOREIGN KEY (Tag.id)`, `NOT NULL`|

#### 7\. `Session` (Сессии авторизации)

|Название поля|Тип данных|Ограничения|
|-|-|-|
|`id`|`UUID`|`PRIMARY KEY`, `NOT NULL`|
|`user\_id`|`UUID`|`FOREIGN KEY (User.id)`, `NOT NULL`|
|`refresh\_token`|`VARCHAR(512)`|`NOT NULL`, `UNIQUE`|
|`expires\_at`|`TIMESTAMP`|`NOT NULL`|

### Схема данных (ER-диаграмма)

!\[Рисунок 1 — ER-диаграмма базы данных приложения «Планировщик задач»](images/er\_diagram.png)

*Рисунок 1 — ER-диаграмма базы данных приложения «Планировщик задач»*

### SQL-запросы на создание таблиц (`CREATE TABLE`)

```sql
CREATE EXTENSION IF NOT EXISTS "pgcrypto";

-- 1. Пользователи
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),
    name VARCHAR(100) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE,
    password\_hash VARCHAR(255) NOT NULL,
    created\_at TIMESTAMP NOT NULL DEFAULT NOW()
);

-- 2. Справочник статусов
CREATE TABLE task\_statuses (
    id SERIAL PRIMARY KEY,
    code VARCHAR(30) NOT NULL UNIQUE,
    name VARCHAR(50) NOT NULL UNIQUE
);

INSERT INTO task\_statuses (code, name) VALUES
    ('new', 'Новая'),
    ('in\_progress', 'В работе'),
    ('done', 'Выполнена');

-- 3. Справочник приоритетов
CREATE TABLE priorities (
    id SERIAL PRIMARY KEY,
    code VARCHAR(30) NOT NULL UNIQUE,
    name VARCHAR(50) NOT NULL UNIQUE,
    weight INT NOT NULL
);

INSERT INTO priorities (code, name, weight) VALUES
    ('low', 'Низкий', 1),
    ('medium', 'Средний', 2),
    ('high', 'Высокий', 3);

-- 4. Задачи (связи One-to-Many с users, task\_statuses, priorities)
CREATE TABLE tasks (
    id UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),
    user\_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    title VARCHAR(255) NOT NULL,
    description TEXT NULL,
    created\_at TIMESTAMP NOT NULL DEFAULT NOW(),
    due\_date TIMESTAMP NULL,
    status\_id INT NOT NULL REFERENCES task\_statuses(id) ON DELETE RESTRICT,
    priority\_id INT NOT NULL REFERENCES priorities(id) ON DELETE RESTRICT
);

CREATE INDEX idx\_tasks\_user\_id ON tasks(user\_id);
CREATE INDEX idx\_tasks\_status\_id ON tasks(status\_id);
CREATE INDEX idx\_tasks\_due\_date ON tasks(due\_date);

-- 5. Пользовательские теги (связь One-to-Many с users)
CREATE TABLE tags (
    id UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),
    user\_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    name VARCHAR(50) NOT NULL,
    CONSTRAINT uq\_user\_tag\_name UNIQUE (user\_id, name)
);

-- 6. Связь задач и тегов (Many-to-Many)
CREATE TABLE task\_tags (
    task\_id UUID NOT NULL REFERENCES tasks(id) ON DELETE CASCADE,
    tag\_id UUID NOT NULL REFERENCES tags(id) ON DELETE CASCADE,
    PRIMARY KEY (task\_id, tag\_id)
);

-- 7. Сессии авторизации (связь One-to-Many с users)
CREATE TABLE sessions (
    id UUID PRIMARY KEY DEFAULT gen\_random\_uuid(),
    user\_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    refresh\_token VARCHAR(512) NOT NULL UNIQUE,
    expires\_at TIMESTAMP NOT NULL
);

CREATE INDEX idx\_sessions\_user\_id ON sessions(user\_id);
```

\---

## 2\. Схема сервисов приложения

!\[Рисунок 2 — Архитектурная схема сервисов приложения «Планировщик задач»](images/services\_architecture.png)

*Рисунок 2 — Архитектурная схема сервисов приложения «Планировщик задач»*

### Назначение сервисов

1. **Web UI / UI Native App** — клиентские приложения для браузера и ОС (десктоп/мобильные). Отрисовывают экраны из п. 4 ТЗ, проверяют заполнение полей до отправки и передают запросы на сервер.
2. **API Gateway** — единая точка входа для всех запросов от клиентов. Проверяет подпись JWT-токенов, ограничивает частоту запросов (Rate Limit) и маршрутизирует трафик во внутренние сервисы.
3. **Auth Service** — отвечает за регистрацию, вход в систему и выпуск токенов (`Access` и `Refresh`). Пароли перед сохранением в базу хешируются алгоритмом `Argon2id`.
4. **User Profile Service** — сервис работы с профилем пользователя. Позволяет получить или обновить имя и почту текущей учётной записи.
5. **Task Management Service** — основной сервис приложения, реализующий CRUD-операции над задачами, смену статусов и приоритетов. При каждом запросе проверяет `user\_id`, чтобы пользователь видел только свои задачи.
6. **Notification Service** — фоновый сервис уведомлений. Отслеживает приближение дедлайнов (`due\_date`) и отправляет пользователю напоминания.
7. **PostgreSQL** — основная реляционная БД, где хранятся пользователи, задачи, справочники и сессии.
8. **Redis** — быстрое in-memory хранилище для кэша сессий и счётчиков ограничения запросов.
9. **Message Broker (RabbitMQ)** — брокер сообщений, через который `Task Management Service` передаёт задачи с дедлайнами в `Notification Service` в фоне, не задерживая ответ пользователю.

### Протоколы взаимодействия

* **Клиенты <-> API Gateway:** `HTTPS` (TLS 1.3) + `REST / JSON`.
* **API Gateway <-> Микросервисы (`Auth`, `User`, `Task`):** `gRPC` поверх `HTTP/2` с сериализацией `Protobuf` (меньше накладных расходов на передачу данных внутри сервера).
* **Микросервисы <-> PostgreSQL / Redis:** стандартные протоколы СУБД (`PostgreSQL Wire Protocol` и `RESP`) поверх TCP.
* **Task Management Service <-> Notification Service:** асинхронный обмен событиями по протоколу `AMQP` через `RabbitMQ`.

### Контракты API (ключевые сервисы)

#### Auth Service

* `POST /api/v1/auth/register` — регистрация нового пользователя.

  * Request (JSON): `{"name": "Иван Иванов", "email": "ivan@example.com", "password": "StrongPassword123!"}`
  * Response (`201 Created`): `{"user\_id": "550e8400-e29b-41d4-a716-446655440000", "name": "Иван Иванов", "email": "ivan@example.com"}`
  * Ошибки: `400 Bad Request` (некорректные данные), `409 Conflict` (email уже занят).
* `POST /api/v1/auth/login` — вход и получение пары токенов.

  * Request (JSON): `{"email": "ivan@example.com", "password": "StrongPassword123!"}`
  * Response (`200 OK`): `{"access\_token": "eyJhbGci...", "refresh\_token": "dGhpcyBp...", "expires\_in": 3600}`
  * Ошибки: `401 Unauthorized` (неверный логин или пароль).

#### Task Management Service

*(Все запросы требуют заголовок `Authorization: Bearer <access\_token>`)*

* `GET /api/v1/tasks` — список задач текущего пользователя (поддерживает фильтры `?status=in\_progress\&priority=high`).

  * Response (`200 OK`): `{"items": \[{"id": "a1b2c3d4...", "title": "Сдать отчёт", "due\_date": "2026-12-25T18:00:00Z", "status": "В работе", "priority": "Высокий"}], "total": 1}`
* `POST /api/v1/tasks` — создание задачи.

  * Request (JSON): `{"title": "Сдать отчёт", "description": "Описать схемы", "due\_date": "2026-12-25T18:00:00Z", "priority\_code": "high", "status\_code": "new"}`
  * Response (`201 Created`): возвращает созданную задачу.
* `PATCH /api/v1/tasks/{task\_id}` — изменение параметров задачи, статуса или приоритета.

  * Request (JSON): `{"status\_code": "done"}`
  * Response (`200 OK`): обновлённый объект задачи (ошибки: `403 Forbidden`, `404 Not Found`).
* `DELETE /api/v1/tasks/{task\_id}` — удаление задачи (вызывается после подтверждения в интерфейсе).

  * Response: `204 No Content`.

#### User Profile Service

* `GET /api/v1/users/me` — получение данных текущего профиля.

  * Response (`200 OK`): `{"id": "550e8400...", "name": "Иван Иванов", "email": "ivan@example.com", "created\_at": "2026-12-01T10:15:00Z"}`

\---

## 3\. Основные запросы и сценарии взаимодействия

### Сценарий 1. Регистрация пользователя

!\[Рисунок 3 — Диаграмма последовательности сценария регистрации пользователя](images/seq\_register.png)

*Рисунок 3 — Диаграмма последовательности (Sequence-диаграмма) сценария регистрации пользователя*

**Ход выполнения:**

1. Пользователь заполняет имя, email и пароль в интерфейсе (`Web / Native UI`).
2. Клиент проверяет заполнение полей и отправляет `POST /api/v1/auth/register` на `API Gateway`.
3. Шлюз передаёт вызов по `gRPC` (`RegisterUser`) в `Auth Service`.
4. `Auth Service` проверяет формат данных и делает запрос в `PostgreSQL` (`SELECT id FROM users WHERE email = $1`), чтобы убедиться, что почта свободна.
5. Сервис хеширует пароль (`Argon2id`) и записывает нового пользователя в таблицу `users`.
6. Клиент получает статус `201 Created` и уведомляет пользователя об успешной регистрации.

### Сценарий 2. Авторизация и загрузка списка задач

!\[Рисунок 4 — Диаграмма последовательности сценария авторизации и загрузки списка задач](images/seq\_login.png)

*Рисунок 4 — Диаграмма последовательности (Sequence-диаграмма) сценария авторизации и загрузки списка задач*

**Ход выполнения:**

1. Пользователь вводит email и пароль на экране входа.
2. Запрос `POST /api/v1/auth/login` через `API Gateway` уходит в `Auth Service`.
3. `Auth Service` находит пользователя в `PostgreSQL` и сверяет введённый пароль с `password\_hash`.
4. Если всё верно, сервис сохраняет сессию в таблицу `sessions` и возвращает `access\_token` и `refresh\_token`.
5. Клиент сразу запрашивает список задач (`GET /api/v1/tasks`), передавая JWT-токен в заголовке.
6. `API Gateway` проверяет токен, достаёт из него `user\_id` и вызывает `ListTasks(user\_id)` в `Task Service`.
7. `Task Service` выбирает из БД задачи только для этого `user\_id` и возвращает их на главный экран.

### Сценарий 3. Создание новой задачи

!\[Рисунок 5 — Диаграмма последовательности сценария создания новой задачи](images/seq\_create\_task.png)

*Рисунок 5 — Диаграмма последовательности (Sequence-диаграмма) сценария создания новой задачи*

**Ход выполнения:**

1. Пользователь заполняет карточку новой задачи (название, описание, срок, приоритет, статус) и жмёт «Сохранить».
2. Клиент отправляет `POST /api/v1/tasks` с JWT-токеном на `API Gateway`.
3. Шлюз проверяет токен, определяет `user\_id` и передаёт данные в `Task Service` (`CreateTask`).
4. `Task Service` проверяет обязательные поля, находит ID статуса и приоритета в справочниках БД и сохраняет запись в `tasks`.
5. Если задан срок выполнения (`due\_date`), сервис отправляет событие `TaskCreatedWithDeadline` в `RabbitMQ` для планирования уведомления.
6. Сервер возвращает `201 Created`, и задача появляется в списке на экране.

### Сценарий 4. Удаление задачи

!\[Рисунок 6 — Диаграмма последовательности сценария удаления задачи с подтверждением](images/seq\_delete\_task.png)

*Рисунок 6 — Диаграмма последовательности (Sequence-диаграмма) сценария удаления задачи с подтверждением*

**Ход выполнения:**

1. В карточке задачи пользователь нажимает «Удалить».
2. Интерфейс показывает окно подтверждения удаления (требование п. 3.6 и п. 11 ТЗ).
3. После подтверждения клиент отправляет `DELETE /api/v1/tasks/{task\_id}` с JWT-токеном.
4. `API Gateway` валидирует токен и передаёт команду `DeleteTask(user\_id, task\_id)` в `Task Service`.
5. `Task Service` удаляет запись из `PostgreSQL` с двойным условием `WHERE id = $1 AND user\_id = $2`, чтобы никто не мог удалить чужую задачу.
6. Сервер возвращает `204 No Content`, и задача исчезает из списка.

\---

## 4\. Mind-map (функциональная карта)

!\[Рисунок 7 — Функциональная карта (Mind-map) приложения «Планировщик задач»](images/mindmap.png)

*Рисунок 7 — Функциональная карта (Mind-map) приложения «Планировщик задач» с учётом кроссплатформенности*

### Описание крупных узлов

1. **Аутентификация и Профиль** — регистрация, вход в систему, защита паролей и управление данными аккаунта (п. 3.1, 3.2, 4, 9 ТЗ). Включает стандартный вход по паролю везде и биометрию в нативной версии.
2. **Управление задачами (CRUD)** — основной раздел работы с задачами: создание, просмотр карточки, редактирование параметров (срок, приоритет, статус) и удаление с подтверждением (п. 3.3–3.8 ТЗ).
3. **Главный экран и Навигация** — список задач пользователя с фильтрацией по статусам/приоритетам и сортировкой по дедлайнам (п. 3.9, 11 ТЗ), а в нативном клиенте — ещё и виджеты рабочего стола.
4. **Уведомления и Синхронизация** — контроль сроков и надёжность хранения (п. 1.3, 5 ТЗ): подсветка просроченных задач, Push-уведомления и локальный кэш для работы без интернета.

### Кроссплатформенность (Web vs UI Native App)

* **Web + Native (синий цвет на схеме):**

  * регистрация и вход по email и паролю;
  * просмотр профиля и смена пароля;
  * создание, просмотр, редактирование задач, смена статуса и приоритета, удаление с подтверждением;
  * список задач, фильтры, сортировка и подсветка просроченных дедлайнов.
* **Только UI Native App (зелёный цвет на схеме):**

  * вход по биометрии (FaceID / TouchID);
  * виджеты рабочего стола с задачами на сегодня;
  * системные локальные Push-уведомления о дедлайнах;
  * офлайн-режим с локальным кэшем и автосинхронизацией при появлении сети.
* **Только Web-версия (оранжевый цвет на схеме):**

  * браузерные уведомления (Web Push).

