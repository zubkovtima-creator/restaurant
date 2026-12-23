# Restaurant Infrastructure / Інфраструктура ресторану

## Environments / Середовища

| Env / Середовище | Location / Розташування | Branch / Гілка | URL |
|------------------|-------------------------|----------------|-----|
| Local / Локально | developer machine / машина розробника | any / будь-яка | http://localhost |
| Staging / Тестове | Hetzner VPS 2.31.225.126 | `develop` | https://staging.2.31.225.126.nip.io |
| Prod / Робоче | TBD | `main` | TBD |

## Services / Сервіси

| Service / Сервіс | Image / Образ | Port (local) | Port (server) |
|------------------|---------------|--------------|---------------|
| postgres | postgres:16 | 127.0.0.1:5432 | 127.0.0.1:5432 |
| silo (S3) | pgsty/silo | 127.0.0.1:9000-9001 | 127.0.0.1:9000-9001 |

## Local start / Локальний запуск

    cp infra/docker/.env.example infra/docker/.env
    # edit .env: set real passwords / відредагуй .env: задай реальні паролі
    docker compose -f infra/docker/docker-compose.yml up -d

Check / Перевірка:

    docker compose -f infra/docker/docker-compose.yml ps
    docker exec restaurant-postgres psql -U restaurant -d restaurant -c "SELECT 1;"
    curl -s -o /dev/null -w "%{http_code}\n" http://localhost:9000/minio/health/live

## Server layout / Структура на сервері

    /opt/restaurant/staging    # dev branch, auto-deploy on push / автодеплой при push
    /opt/restaurant/prod       # main branch, deploy manually (TBD) / ручний деплой (TBD)
    /opt/restaurant/backups    # daily pg_dump, retention 7 days / щоденний pg_dump, зберігання 7 днів

## Deploy / Деплой

- Push to `develop` -> GitHub Actions `Deploy Staging` -> SSH -> `git pull` -> `docker compose up -d --build`.
- Push to `main` -> `Deploy Prod` (TBD).
- Push у `develop` -> GitHub Actions `Deploy Staging` -> SSH -> `git pull` -> `docker compose up -d --build`.
- Push у `main` -> `Deploy Prod` (TBD).

## Secrets / Секрети

- GitHub Secrets: `VPS_HOST`, `VPS_USER`, `VPS_SSH_KEY`.
- Server / Сервер: `/opt/restaurant/staging/infra/docker/.env` (chmod 600).
- Local / Локально: `infra/docker/.env` (not committed / не комітиться).

## Database access / Доступ до БД

- Local / Локально: `localhost:5432`, user `restaurant`, db `restaurant`.
- Staging / Тестове: `127.0.0.1:5432` on server only / лише на сервері (bound to localhost / прив'язано до localhost).
- Credentials / Облікові дані: see `.env` on the corresponding environment / див. `.env` у відповідному середовищі.

## Object storage (Silo / S3)

- Endpoint local / локально: `http://localhost:9000`
- Endpoint staging / тестове: `http://127.0.0.1:9000` (server only / лише сервер)
- Console / Консоль: `http://localhost:9001` (local) / SSH tunnel to `127.0.0.1:9001` (staging)
- Credentials / Облікові дані: `MINIO_ROOT_USER`, `MINIO_ROOT_PASSWORD` from `.env`
- Bucket / Бакет: `restaurant-media` (public read / публічне читання)

## Healthcheck / Перевірка стану

Backend must expose `/health` returning HTTP 200. Nginx proxies `/api` to backend.
Backend має надавати `/health`, що повертає HTTP 200. Nginx проксює `/api` на backend.

## Backups / Резервні копії

- Script / Скрипт: `/opt/restaurant/backups/backup.sh`
- Cron: daily 03:00 / щодня о 03:00
- Retention / Зберігання: 7 days / 7 днів
- Restore test / Перевірка відновлення:

    gunzip -c /opt/restaurant/backups/db_YYYYMMDD_HHMMSS.sql.gz | docker exec -i restaurant-postgres psql -U restaurant -d restaurant

## Nginx

- Config / Конфіг: `/etc/nginx/sites-available/restaurant-staging`
- HTTPS: Let's Encrypt via Certbot, auto-renew (`certbot.timer`)
- Current routes / Поточні маршрути: `/` -> 503, `/api` -> 503 (placeholder until frontend/backend are deployed / заглушка до деплою frontend/backend)
- After frontend/backend `Dockerfile` appear / Коли з'являться `Dockerfile` frontend/backend: update routes to proxy `/` -> frontend container, `/api` -> backend container / оновити маршрути: `/` -> контейнер frontend, `/api` -> контейнер backend

## Handover to team / Передача команді

- Backend (Denis / Денис): DB params / параметри БД, Silo endpoint/credentials / endpoint та облікові дані Silo, SMTP params (when ready) / параметри SMTP (коли будуть), `/health` endpoint / ендпоінт `/health`, Prisma migrate step in deploy workflow / крок міграцій Prisma у deploy workflow.
- Frontend (Victoria / Вікторія): API URL `https://staging.2.31.225.126.nip.io/api`, `VITE_API_URL`, build output `dist/` / результат збірки `dist/`.

## Troubleshooting / Діагностика

- Ports 5432, 9000-9001 are bound to 127.0.0.1 and not reachable from outside. / Порти 5432, 9000-9001 прив'язані до 127.0.0.1 і недоступні ззовні.
- `docker ps` on server / на сервері: check container status / перевірити статус контейнерів.
- `docker logs <container>`: check logs / перевірити логи.
- CI/CD: `gh run list --workflow=deploy-staging.yml --limit 3`.
