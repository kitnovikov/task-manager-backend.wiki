# TeamFlow — документация проекта

TeamFlow — REST API для управления проектами, участниками и задачами.

Документация описывает границы первой версии, модель данных, жизненный цикл сущностей, бизнес-правила, права доступа и требования к API.

Статус документации: Draft.
Основа: SRS 1.1.

## Общая информация

- [System Overview](System-Overview) — назначение и границы системы.
- [Architecture](Architecture) — компоненты и инфраструктура.

## Данные и бизнес-правила

- [Data Model](Data-Model) — сущности, поля, связи и ограничения.
- [Authentication and Email Verification](Authentication-and-Email-Verification) — регистрация, подтверждение email и вход.
- [Projects](Projects) — жизненный цикл проекта.
- [Project Members](Project-Members) — участники, изменение ролей и удаление из проекта.
- [Project Invitations](Project-Invitations) — создание и принятие приглашений.
- [Tasks](Tasks) — создание, изменение, назначение и удаление задач.

## Доступ и API

- [Authorization and RBAC](Authorization-and-RBAC) — роли и проверки доступа.
- [API Specification](API-Specification) — HTTP-контракты, ответы и ошибки.

## Целостность и решения

- [Data Integrity and Transactions](Data-Integrity-and-Transactions) — транзакции и инварианты.
- [Open Questions and Decisions](Open-Questions-and-Decisions) — решения и вопросы, требующие уточнения.

## Где искать последствия операций

| Вопрос | Страница |
|---|---|
| Что происходит с задачами после удаления участника? | [Project Members](Project-Members) |
| Что удаляется вместе с проектом? | [Projects](Projects) |
| Можно ли удалить аккаунт пользователя? | [Authentication and Email Verification](Authentication-and-Email-Verification) |
| Что меняется при понижении до Viewer? | [Project Members](Project-Members) |
| Восстанавливаются ли назначения после повторного вступления? | [Project Members](Project-Members) |
| Почему существующий ресурс возвращает 404? | [Authorization and RBAC](Authorization-and-RBAC) |
| Можно ли принять просроченное приглашение? | [Project Invitations](Project-Invitations) |

## Правила чтения документации

- Обязательные требования описывают поведение первой версии.
- Рекомендации не считаются принятыми решениями.
- Открытые вопросы перечислены отдельно и не должны реализовываться на основании предположений.
- Правило подробно описывается на одной основной странице; остальные страницы ссылаются на неё.
- Требования к тестированию в эту документацию не входят.

## Полнота источника

Доступный текст исходной SRS обрывается внутри раздела 54.
Содержание последующих разделов и полный перечень API-контрактов требуют восстановления из исходного документа.