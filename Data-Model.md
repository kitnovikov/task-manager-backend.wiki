# Data Model

[Главная](Home)

## Основные сущности

| Сущность | Назначение |
|---|---|
| User | Аккаунт пользователя |
| EmailVerificationToken | Подтверждение email |
| Project | Проект |
| ProjectMember | Связь пользователя и проекта |
| ProjectInvite | Приглашение в проект |
| Task | Задача проекта |

## User

| Поле | Тип | Обязательно | Назначение |
|---|---|---|---|
| id | UUID | Да | Primary Key |
| email | varchar | Да | Email |
| passwordHash | varchar | Да | Hash пароля |
| firstName | varchar | Да | Имя |
| lastName | varchar | Да | Фамилия |
| isEmailVerified | boolean | Да | Подтверждение email |
| createdAt | timestamp | Да | Дата создания |
| updatedAt | timestamp | Да | Дата изменения |

Ограничения:

- email уникален;
- email нормализуется перед сохранением и сравнением;
- пароль в открытом виде не хранится;
- passwordHash не возвращается через API;
- после регистрации isEmailVerified = false.

Удаление аккаунта отсутствует в первой версии.

## EmailVerificationToken

| Поле | Тип | Обязательно |
|---|---|---|
| id | UUID | Да |
| userId | UUID | Да |
| tokenHash | varchar | Да |
| expiresAt | timestamp | Да |
| usedAt | timestamp | Нет |
| createdAt | timestamp | Да |

Связь: userId → User.id.

Raw token не хранится в БД.

Token недействителен, если:

```text
usedAt != null
OR expiresAt <= currentTime
```

## Project

| Поле | Тип | Обязательно |
|---|---|---|
| id | UUID | Да |
| name | varchar | Да |
| description | text | Нет |
| createdById | UUID | Да |
| createdAt | timestamp | Да |
| updatedAt | timestamp | Да |

Связь: createdById → User.id.

Project содержит участников, приглашения и задачи.

При создании проекта для создателя создаётся ProjectMember с ролью owner.

## ProjectMember

| Поле | Тип | Обязательно |
|---|---|---|
| id | UUID | Да |
| projectId | UUID | Да |
| userId | UUID | Да |
| role | ProjectRole | Да |
| createdAt | timestamp | Да |
| updatedAt | timestamp | Да |

Связи:

- projectId → Project.id;
- userId → User.id.

Ограничение:

```text
UNIQUE(projectId, userId)
```

Один пользователь не может иметь две записи участия в одном проекте.

## ProjectRole

Допустимые значения:

```text
owner
admin
member
viewer
```

В каждом проекте ровно один Owner.

## ProjectInvite

| Поле | Тип |
|---|---|
| id | UUID |
| projectId | UUID |
| email | varchar |
| role | ProjectRole |
| tokenHash | varchar |
| invitedById | UUID |
| expiresAt | timestamp |
| acceptedAt | timestamp/null |
| createdAt | timestamp |

Связи:

- projectId → Project.id;
- invitedById → User.id.

Приглашение адресуется email. Пользователь с таким email может ещё не существовать.

Для одного email в одном проекте не должно быть двух активных приглашений.

Активное приглашение:

```text
acceptedAt = null
AND expiresAt > currentTime
```

Просроченные приглашения сохраняются. Поэтому правило активности нельзя заменять постоянной уникальностью всех записей по паре projectId/email.

## Task

| Поле | Тип | Обязательно |
|---|---|---|
| id | UUID | Да |
| projectId | UUID | Да |
| authorId | UUID | Да |
| assigneeId | UUID | Нет |
| title | varchar | Да |
| description | text | Нет |
| status | TaskStatus | Да |
| createdAt | timestamp | Да |
| updatedAt | timestamp | Да |

Связи:

- projectId → Project.id;
- authorId → User.id;
- assigneeId → User.id, если значение не null.

Автор и исполнитель имеют разные ограничения:

- Author может больше не состоять в проекте.
- Ненулевой Assignee должен быть действующим участником того же проекта.
- Viewer может быть Assignee.
- authorId неизменяем.
- При удалении участника его назначения в этом проекте снимаются.

## TaskStatus

Допустимые значения:

```text
todo
in_progress
done
```

Пользовательские статусы отсутствуют.

## Связи сущностей

```mermaid
erDiagram
    User ||--o{ EmailVerificationToken : has
    User ||--o{ Project : creates
    User ||--o{ ProjectMember : participates
    User ||--o{ ProjectInvite : sends
    User ||--o{ Task : authors
    User o|--o{ Task : assigned

    Project ||--|{ ProjectMember : contains
    Project ||--o{ ProjectInvite : contains
    Project ||--o{ Task : contains
```

Диаграмма не выражает все бизнес-ограничения. Правила единственного Owner и принадлежности Assignee проекту описываются отдельно.

## Удаление связанных данных

- Удаление Project удаляет его ProjectMember, ProjectInvite и Task.
- User при удалении Project сохраняется.
- Удаление ProjectMember сохраняет задачи и авторство, но снимает назначения удаляемого участника.
- Удаление Task является физическим.

## Детали, требующие уточнения

В доступном исходнике не определены полностью:

- длины varchar;
- ограничения длины текстов;
- индексы;
- точные типы timestamp и правила часовых поясов;
- полный набор FK и их ON DELETE;
- способ обеспечения единственного Owner;
- способ обеспечения уникальности активного приглашения.

Разделы 59–61 исходной SRS требуют восстановления.

## Связанные страницы

- [Project Members](Project-Members)
- [Tasks](Tasks)
- [Data Integrity and Transactions](Data-Integrity-and-Transactions)

Источник: разделы 4–5, 8, 11, 14, 22, 31–32 SRS.