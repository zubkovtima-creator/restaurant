# Restaurant — Gastronomic Restaurant of World Cuisines

Веб-платформа ресторану: меню за кухнями світу, бронювання столиків, онлайн-замовлення, події, відгуки, адмін-панель.

---

## Stack / Стек

| Layer / Шар | Technology / Технологія |
|-------------|-------------------------|
| Backend | Node.js + Express + Prisma |
| Frontend | React + Vite (SPA) |
| Database / БД | PostgreSQL 16 |
| Object storage / Сховище | Silo (S3-compatible) |
| Reverse proxy | Nginx + Let's Encrypt |
| CI/CD | GitHub Actions |
| Hosting / Хостинг | Hetzner VPS |

---

## Roles / Ролі

| Role / Роль | Responsibility / Відповідальність |
|-------------|----------------------------------|
| DevOps (Тимофій) | Server, domain, HTTPS, Docker, CI/CD, DB, backups, monitoring / Сервер, домен, HTTPS, Docker, CI/CD, БД, бекапи, моніторинг |
| Backend (Денис) | REST API, business logic, DB schema, auth, email / REST API, бізнес-логіка, схема БД, авторизація, email |
| Frontend (Вікторія) | Pages, UI logic, admin panel, API integration / Сторінки, логіка інтерфейсу, адмін-панель, інтеграція з API |

---

## Quick Start / Швидкий старт

    git clone https://github.com/zubkovtima-creator/restaurant.git
    cd restaurant
    git checkout develop
    cp infra/docker/.env.example infra/docker/.env
    # edit infra/docker/.env: set real passwords
    # відредагуй infra/docker/.env: задай паролі
    docker compose -f infra/docker/docker-compose.yml up -d

Check / Перевірка:

    docker compose -f infra/docker/docker-compose.yml ps
    docker exec restaurant-postgres psql -U restaurant -d restaurant -c "SELECT 1;"
    curl -s -o /dev/null -w "%{http_code}\n" http://localhost:9000/minio/health/live

Expected / Очікується: both containers `healthy`, `1`, `200`.

---

## Environments / Середовища

| Environment / Середовище | Branch / Гілка | URL |
|--------------------------|----------------|-----|
| Staging | develop | https://staging.2.31.225.126.nip.io |
| Production | main | TBD |

---

## CI/CD

- PR to `develop`/`main`: compose validation, secret scan, `.env` not tracked.
- Push to `develop`: auto-deploy to Staging (SSH → git pull → docker compose up -d).
- Push to `main`: auto-deploy to Production (TBD).

---

## Secrets / Секрети

- Local / Локально: `infra/docker/.env` (in `.gitignore`).
- CI: GitHub Secrets (`VPS_HOST`, `VPS_USER`, `VPS_SSH_KEY`).
- Server / Сервер: `/opt/restaurant/staging/infra/docker/.env` (chmod 600).
- Never commit `.env`, `acme.json`, `backups/`.

---

## Backups / Бекапи

- Daily at 03:00, retention 7 days / Щоденно о 03:00, зберігання 7 днів.
- Path / Шлях: `/opt/restaurant/backups/db_YYYYMMDD_HHMMSS.sql.gz`.
- Restore / Відновлення: `gunzip -c db_*.sql.gz | docker exec -i restaurant-postgres psql -U restaurant restaurant`.

---

## HTTPS

- Nginx + Certbot (Let's Encrypt).
- Auto-renew via `certbot.timer`.
- Config: `/etc/nginx/sites-available/restaurant-staging`.

---

## Documentation / Документація

- `infra/README.md` — deployment, variables, commands / розгортання, змінні, команди.
- `docs/` — TZ, questionnaires, test plan / ТЗ, опитувальники, тест-план.
