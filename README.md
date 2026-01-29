# n8n Example

Локальный запуск n8n с PostgreSQL через Docker Compose.

## Требования

- [Docker](https://docs.docker.com/get-docker/)
- [Docker Compose](https://docs.docker.com/compose/install/)

## Запуск

1. **Создайте файл `.env`** из примера:

```bash
cp .env.example .env
```

При необходимости отредактируйте переменные (логин, пароль, имя БД).

2. **Запустите сервисы:**

```bash
docker compose up -d
```

3. **Откройте n8n** в браузере: [http://localhost:5678](http://localhost:5678)

## Остановка

```bash
docker compose down
```

Данные PostgreSQL и n8n сохраняются в Docker volumes и не удаляются при остановке.

## Переменные окружения (.env)

| Переменная | Описание |
|------------|----------|
| `POSTGRES_USER` | Пользователь-администратор PostgreSQL |
| `POSTGRES_PASSWORD` | Пароль администратора |
| `POSTGRES_DB` | Имя базы данных |
| `POSTGRES_NON_ROOT_USER` | Пользователь для n8n |
| `POSTGRES_NON_ROOT_PASSWORD` | Пароль пользователя n8n |
