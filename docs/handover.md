# Handover: параметры для команды

## Backend (Денис)

### PostgreSQL (staging)

- Host (с сервера): `127.0.0.1`
- Port: `5432`
- User: `restaurant`
- Password: см. `/opt/restaurant/staging/infra/docker/.env` (на сервере) или у DevOps
- Database: `restaurant`
- Локально: `localhost:5432`, те же креды из локального `infra/docker/.env`

### Silo (S3-совместимое хранилище)

- Endpoint (staging, с сервера): `http://127.0.0.1:9000`
- Endpoint (локально): `http://localhost:9000`
- Access Key: `MINIO_ROOT_USER` из `.env`
- Secret Key: `MINIO_ROOT_PASSWORD` из `.env`
- Bucket: `restaurant-media` (public read)
- Console: `http://localhost:9001` (локально) / SSH-туннель к `127.0.0.1:9001` (staging)

### SMTP

TBD — DevOps передаст параметры (host, port, user, password) после выбора сервиса.

### /health

Backend должен отдавать `GET /health` → HTTP 200. DevOps настроит мониторинг на этот эндпоинт.

### Prisma migrate в деплое

Когда появится `backend/Dockerfile` и `prisma/schema.prisma`, DevOps добавит в `deploy-staging.yml` шаг:

    docker compose -f infra/docker/docker-compose.yml exec -T backend npx prisma migrate deploy

## Frontend (Виктория)

- API URL (staging): `https://staging.2.31.225.126.nip.io/api`
- API URL (локально): `http://localhost:3000/api` (если backend на 3000)
- Переменная окружения: `VITE_API_URL` — задать в `.env` frontend
- Сборка: `npm run build` (Vite), результат в `dist/`
- DevOps добавит `frontend/Dockerfile` в `docker-compose.yml` и маршрут `/` в Nginx, когда появятся файлы

## DevOps (Тимофей)

- Инфраструктура: `infra/README.md`
- CI/CD: `.github/workflows/ci.yml`, `.github/workflows/deploy-staging.yml`
- Доступ к серверу: только у DevOps и тимлида
- Секреты: GitHub Secrets (`VPS_HOST`, `VPS_USER`, `VPS_SSH_KEY`), `.env` на сервере
# test backend role
