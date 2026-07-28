## Иван Романов — Python Backend Developer

Разрабатываю асинхронные REST API на FastAPI поверх PostgreSQL: слоистая архитектура, JWT/RBAC, миграции Alembic, тесты pytest, деплой в Docker за Nginx.

В production: Telegram-бот приёма клиентских заявок для сервисной компании DS-Service — ~50 заявок/мес обрабатываются без ручного ввода ([код открыт](https://github.com/roivser/DSSRV-Bot)).

---

### Стек

**Backend** · Python · FastAPI · Django · Flask
**Базы данных** · PostgreSQL · SQLAlchemy 2.0 (async) · asyncpg · Alembic · SQLite · Peewee
**Инфраструктура** · Docker · docker-compose · Nginx · Linux (Ubuntu) · GitHub Actions · CI/CD
**Остальное** · Pydantic · pytest · JWT · RBAC · Celery · Redis · APScheduler · ruff · asyncio

---

### Проекты

| Проект | О чём | Стек |
|---|---|---|
| [fullstack-test-task](https://github.com/roivser/fullstack-test-task) | Рефакторинг файлообменника: устранил race condition между удалением файла и commit, убрал блокирующий I/O, разложил монолитный фронт на слои | FastAPI · Celery · Redis · PostgreSQL · Next.js |
| [auth_system](https://github.com/roivser/auth_system) | Сервис аутентификации: JWT access/refresh, blacklist токенов, кастомный RBAC вида `ресурс:действие`, 19 интеграционных тестов | FastAPI · PostgreSQL · asyncpg · pytest |
| [OMS_FastAPI](https://github.com/roivser/OMS_FastAPI) | Управление заказами: ACID-транзакции через `SELECT FOR UPDATE` против гонок при списании остатков, фронт за Nginx | FastAPI · PostgreSQL · Alembic · React/TS |
| [bot-habit-tracker](https://github.com/roivser/bot-habit-tracker) | Трекер привычек: два клиента на общем бэкенде — Telegram-бот и REST API, персональные напоминания через APScheduler | FastAPI · pyTelegramBotAPI · PostgreSQL |
| [fastapi_ci](https://github.com/roivser/fastapi_ci) | Асинхронный CRUD-сервис с тестами на изолированной БД и CI на каждый push | FastAPI · SQLAlchemy (async) · GitHub Actions |
| [CRM_system](https://github.com/roivser/CRM_system) | CRM: лиды → клиенты → контракты, рекламные кампании с расчётом ROI, ролевой доступ на 4 роли | Django · PostgreSQL · Bootstrap |

Остальные проекты — во [вкладке репозиториев](https://github.com/roivser?tab=repositories).

---

### Связь

Telegram [@iromanov22](https://t.me/iromanov22) · roivser@yandex.ru
