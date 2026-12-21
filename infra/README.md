# Infra — Restaurant

## Environments

| Environment | Path on VPS | Branch | URL |
|-------------|-------------|--------|-----|
| Staging | /opt/restaurant/staging | develop | https://staging.2.31.225.126.nip.io |
| Production | /opt/restaurant/prod | main | TBD |

## Services

| Service | Image | Port | Purpose |
|---------|-------|------|---------|
| postgres | postgres:16 | 5432 | Database |
| minio (silo) | pgsty/silo | 9000, 9001 | S3-compatible storage |
| nginx | system | 80, 443 | Reverse proxy + HTTPS |

## Local start

    cp infra/docker/.env.example infra/docker/.env
    # edit infra/docker/.env: set real passwords
    docker compose -f infra/docker/docker-compose.yml up -d

## Deploy

- Push to `develop` → auto-deploy to Staging via GitHub Actions.
- Push to `main` → auto-deploy to Production (TBD).

## Secrets

- GitHub Secrets: `VPS_HOST`, `VPS_USER`, `VPS_SSH_KEY`.
- Server: `/opt/restaurant/staging/infra/docker/.env` (chmod 600).
- Never commit `.env`, `acme.json`, `backups/`.

## Backups

- Daily at 03:00, retention 7 days.
- Path: `/opt/restaurant/backups/db_YYYYMMDD_HHMMSS.sql.gz`.
- Restore: `gunzip -c db_*.sql.gz | docker exec -i restaurant-postgres psql -U restaurant restaurant`.

## HTTPS

- Nginx + Certbot (Let's Encrypt).
- Auto-renew via `certbot.timer`.
- Config: `/etc/nginx/sites-available/restaurant-staging`.

## Healthcheck

- Backend endpoint `/api/health` (to be provided by backend dev).
- Cron check every minute: `curl -fsS https://staging.2.31.225.126.nip.io/api/health`.
