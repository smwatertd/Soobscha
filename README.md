# Платформа «Сообща»

Мастер-репозиторий выпускной квалификационной работы  
**Кораблев Данил Денисович**, ИКНТ, группа ИПО-3, 2026

Цифровая платформа для координации взаимодействия между благополучателями, волонтёрами и сотрудниками-партнёрами при организации адресной волонтёрской помощи.

Исходный код размещён в **трёх отдельных репозиториях** (клиент-серверная архитектура):

| Компонент | Назначение | Стек | Репозиторий |
|---|---|---|---|
| Серверная часть | REST API, бизнес-логика, БД, фоновые задачи | Python 3.11, FastAPI, PostgreSQL, Celery, Redis | [Soobscha-Backend](https://github.com/smwatertd/Soobscha-Backend) |
| Мобильное приложение | Интерфейсы благополучателя и волонтёра | React Native, Expo, TypeScript | [Soobscha-Mobile](https://github.com/smwatertd/Soobscha-Mobile) |
| Веб-приложение | Кабинеты партнёра и администратора | React 19, Vite, TypeScript, Ant Design | [Soobscha-Web](https://github.com/smwatertd/Soobscha-Web) |

## Структура платформы

```
Soobscha (этот репозиторий)
├── Soobscha-Backend      → API, доменная логика, миграции Alembic
├── Soobscha-Mobile    → iOS / Android
└── Soobscha-Web       → SPA для модерации и администрирования
```

Мобильное и веб-приложение используют **единую спецификацию OpenAPI** серверной части.

## Быстрый старт

Клонирование всех репозиториев:

```bash
git clone https://github.com/smwatertd/Soobscha.git
git clone https://github.com/smwatertd/Soobscha-Backend.git
git clone https://github.com/smwatertd/Soobscha-Mobile.git
git clone https://github.com/smwatertd/Soobscha-Web.git
```

Запуск серверной части (подробности — в README репозитория backend):

```bash
cd Soobscha-Backend
docker compose up --build
```

## Документация

- Таблица ссылок для **приложения к диплому**: [docs/repositories.md](docs/repositories.md).

## Автор

Кораблев Данил Денисович  
Научный руководитель: Черепанов Иван Николаевич

## Лицензия

Исходный код предоставляется в учебных целях в рамках ВКР. Использование вне академического контекста — по согласованию с автором.
