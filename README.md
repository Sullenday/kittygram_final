# Kittygram: контейнеры и CI/CD

Проект настроен для запуска в Docker-контейнерах и для автоматической проверки/публикации образов через GitHub Actions.

## Что настроено

- `backend/Dockerfile` — сборка образа `kittygram_backend`.
- `nginx/Dockerfile` + `nginx/nginx.conf` — сборка gateway и проксирование `/api/`, `/admin/`, раздача `/static/` и `/media/`.
- `docker-compose.yml` — локальный запуск из исходников через `build`.
- `docker-compose.production.yml` — запуск на сервере из образов Docker Hub без `build`.
- Volumes:
  - `static` — общая статика backend, frontend и gateway;
  - `media` — пользовательские файлы backend и gateway;
  - `pg_data` — данные PostgreSQL.
- `.github/workflows/main.yml` — GitHub Actions workflow: ruff, backend tests, frontend tests, сборка и push образов в Docker Hub, уведомление в Telegram.
- `kittygram_workflow.yml` — копия workflow в корне для проверки практикума.

## Локальный запуск

Создайте `.env` из примера:

```bash
cp .env.example .env
```

При необходимости измените значения в `.env`, затем запустите контейнеры:

```bash
docker compose up --build
```

Приложение будет доступно по адресу:

```text
http://localhost:9000/
```

Полезные команды:

```bash
# посмотреть логи
docker compose logs -f

# создать суперпользователя
docker compose exec backend python manage.py createsuperuser

# остановить контейнеры
docker compose down

# остановить и удалить volumes с БД/статикой/media
docker compose down -v
```

## Запуск на сервере из Docker Hub

1. Заполните `.env` на сервере. Обязательно укажите свой Docker Hub логин:

```env
DOCKERHUB_USERNAME=your_dockerhub_username
```

2. Скопируйте на сервер `docker-compose.production.yml` и `.env`.

3. Запустите:

```bash
docker compose -f docker-compose.production.yml pull
docker compose -f docker-compose.production.yml up -d
```

4. В уже установленном на сервере Nginx настройте проксирование домена Kittygram на gateway, например на порт `9000`.

## GitHub Actions

В репозитории GitHub добавьте Secrets:

```text
DOCKER_USERNAME      # логин Docker Hub
DOCKER_PASSWORD      # пароль или access token Docker Hub
TELEGRAM_TOKEN       # token Telegram-бота
TELEGRAM_TO          # chat_id получателя
```

После push в ветку `main` workflow выполнит:

1. установку зависимостей backend;
2. проверку backend через `ruff`;
3. запуск тестов backend;
4. установку зависимостей frontend;
5. запуск тестов frontend;
6. сборку и публикацию образов:
   - `DOCKER_USERNAME/kittygram_backend:latest`;
   - `DOCKER_USERNAME/kittygram_frontend:latest`;
   - `DOCKER_USERNAME/kittygram_gateway:latest`;
7. отправку сообщения в Telegram.

## Как проверить перед отправкой

Проверьте локальную сборку:

```bash
docker compose up --build
```

Проверьте API через gateway:

```bash
curl -i -X POST http://localhost:9000/api/users/ \
  -H 'Content-Type: application/json' \
  -d '{"username":"newuser","password":""}'
```

Ожидаемый результат — HTTP `400 Bad Request` и JSON с ошибкой поля `password`. Это значит, что запрос дошёл до backend через gateway.

Для автотестов практикума заполните `tests.yml` реальными значениями:

```yaml
repo_owner: ваш_логин_на_GitHub
kittygram_domain: https://ваш_домен_kittygram
taski_domain: https://ваш_домен_taski
dockerhub_username: ваш_логин_DockerHub
```

Затем запустите тесты из корня проекта:

```bash
python -m venv venv
source venv/bin/activate
pip install -r backend/requirements.txt
pytest
```
