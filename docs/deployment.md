# Deployment Guide

---

## Contents

1. [Local Development](#local-development)
2. [Production — On-Premise / Private Server](#production--on-premise--private-server)
3. [Production — Cloud](#production--cloud)
4. [Environment Variables](#environment-variables)
5. [Backups](#backups)
6. [Production Checklist](#production-checklist)
7. [Troubleshooting](#troubleshooting)

---

## Local Development

**Requirements:** Docker, Docker Compose v2, Git. 2 CPU cores, 4 GB RAM, 10 GB disk minimum.

```bash
git clone https://github.com/questbee-io/questbee.git
cd questbee/community
cp .env.example .env
# Edit .env — see Environment Variables section
docker compose up --build
```

| Service | URL |
|---|---|
| Web dashboard | http://localhost:3000 |
| API | http://localhost:8000 |
| API docs (Swagger) | http://localhost:8000/docs |

On first login you will be prompted to change the default credentials.

**Stop services:**
```bash
docker compose down
```

**Stop and delete all data:**
```bash
docker compose down -v   # WARNING: destroys database and media volumes
```

---

## Production — On-Premise / Private Server

The most common deployment for governments and NGOs who want full data control.

**Server requirements:**
- Ubuntu 22.04 LTS (or equivalent Linux)
- 2 CPU cores, 4 GB RAM, 50 GB SSD (minimum)
- Static IP address or domain name
- Ports 80 and 443 open to the internet (or your intranet)
- Port 22 open for SSH administration

### 1. Install Docker

```bash
sudo apt update && sudo apt upgrade -y
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
sudo usermod -aG docker $USER
sudo apt install -y docker-compose-plugin
# Log out and back in for group changes to take effect
```

### 2. Deploy Questbee


```bash
sudo mkdir -p /opt/questbee && sudo chown $USER:$USER /opt/questbee
git clone https://github.com/Questbee/community.git /opt/questbee
cd /opt/questbee

cp .env.example .env
nano .env   # see Environment Variables below

docker compose up -d --build
docker compose ps
```

The `COMPOSE_FILE` line in `.env` adds the production settings: ports 3000 and 8000 answer only on the server itself, so everything goes through HTTPS. It needs Docker Compose 2.24.4 or newer (`docker compose version`).

> Without that line, those ports are open to the internet even if `ufw` blocks them, because Docker sets its own firewall rules.

### 3. Set Up a Reverse Proxy (TLS / HTTPS)


HTTPS is needed for public links: phone browsers only share their position on secure pages.

**Option A: Caddy (gets the certificate by itself)**

```bash
sudo apt install -y caddy

sudo tee /etc/caddy/Caddyfile > /dev/null << 'EOF'
your-domain.com {
    reverse_proxy /api/* 127.0.0.1:8000
    reverse_proxy /* 127.0.0.1:3000
}
EOF

sudo systemctl reload caddy
```

**Option B: nginx and Certbot**

```bash
sudo apt install -y nginx certbot python3-certbot-nginx

sudo tee /etc/nginx/sites-available/questbee > /dev/null << 'EOF'
server {
    server_name your-domain.com;

    # Photos are bigger than nginx's 1 MB default
    client_max_body_size 50m;

    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $remote_addr;
    proxy_set_header X-Forwarded-Proto $scheme;

    location /api/ {
        proxy_pass http://127.0.0.1:8000;
    }

    location / {
        proxy_pass http://127.0.0.1:3000;
    }
}
EOF

sudo ln -s /etc/nginx/sites-available/questbee /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
sudo certbot --nginx -d your-domain.com
```

### 4. Configure Firewall

```bash
sudo ufw enable
sudo ufw allow 22/tcp    # SSH
sudo ufw allow 80/tcp    # HTTP (redirects to HTTPS)
sudo ufw allow 443/tcp   # HTTPS
# Do NOT expose port 5432 (PostgreSQL), 8000, or 3000 directly
```

---

## Production — Cloud

Questbee runs on any Linux host that supports Docker. Cloud deployments follow the same steps as on-premise, just on a cloud VM.

**Recommended VM sizing:**

| Provider | Instance | Spec |
|---|---|---|
| AWS | t3.medium | 2 vCPU, 4 GB RAM |
| Azure | B2s | 2 vCPU, 4 GB RAM |
| GCP | e2-medium | 2 vCPU, 4 GB RAM |
| DigitalOcean | 4 GB Droplet | 2 vCPU, 4 GB RAM |

---

## Environment Variables


Create `.env` in `/opt/questbee`. Never share this file.

```env
DB_PASSWORD=a_very_strong_password
SECRET_KEY=replace_with_64_random_hex_chars   # openssl rand -hex 32
ADMIN_EMAIL=admin@your-domain.com
ADMIN_PASSWORD=a_first_password
ALLOWED_ORIGINS=https://your-domain.com
COMPOSE_FILE=docker-compose.yml:docker-compose.prod.yml
```

| Variable | Required | Default | Description |
|---|:---:|---|---|
| `DB_PASSWORD` | Yes | | Password of the database |
| `SECRET_KEY` | Yes | | Signs the sessions |
| `ADMIN_EMAIL` | Yes | | Email of the first account |
| `ADMIN_PASSWORD` | Yes | | Its first password. You change it when you sign in |
| `ALLOWED_ORIGINS` | Yes | | Address of the dashboard |
| `COMPOSE_FILE` | On a server | | Adds the production settings to every `docker compose` and `./questbee` command |
| `MAX_UPLOAD_MB` | No | `50` | Largest photo or file accepted. With nginx, change `client_max_body_size` too |
| `NEXT_PUBLIC_API_URL` | No | | Only if the API has an address of its own. Build again after changing it |

---

## Backups


Questbee does not back itself up. This script copies the database and the photos every night and keeps 30 days.

```bash
sudo tee /usr/local/bin/questbee-backup.sh > /dev/null << 'EOF'
#!/bin/bash
set -euo pipefail
cd /opt/questbee
TO=/backups/questbee
DAY=$(date +%Y%m%d_%H%M%S)
mkdir -p "$TO"

docker compose exec -T db pg_dump -U questbee --clean --if-exists questbee | gzip > "$TO/db_$DAY.sql.gz.part"
docker compose exec -T api tar czf - -C /data/media . > "$TO/media_$DAY.tar.gz.part"

# Only complete copies get their final name
mv "$TO/db_$DAY.sql.gz.part" "$TO/db_$DAY.sql.gz"
mv "$TO/media_$DAY.tar.gz.part" "$TO/media_$DAY.tar.gz"
find "$TO" -name "*.gz" -mtime +30 -delete
EOF

sudo chmod +x /usr/local/bin/questbee-backup.sh
sudo /usr/local/bin/questbee-backup.sh   # try it once
echo "0 2 * * * root /usr/local/bin/questbee-backup.sh" | sudo tee /etc/cron.d/questbee-backup
```

**Bring a backup back** (this replaces what is there now):

```bash
cd /opt/questbee
docker compose stop api web
gunzip -c /backups/questbee/db_DATE.sql.gz | docker compose exec -T db psql -q -U questbee questbee
docker compose start api web
docker compose exec -T api tar xzf - -C /data/media < /backups/questbee/media_DATE.tar.gz
```

> A backup on the same disk is lost with the disk. Copy the folder to another place, and try to bring one back before you need it.

---

## Production Checklist

- [ ] Default credentials changed on first login
- [ ] `SECRET_KEY` set to a long random value (not the example)
- [ ] Database password is strong and not the default
- [ ] `.env` file is not committed to version control
- [ ] TLS/HTTPS configured and certificate is valid
- [ ] `ALLOWED_ORIGINS` set to your domain
- [ ] Firewall configured — only ports 80 and 443 are exposed
- [ ] `docker compose ps` shows ports 3000 and 8000 only on `127.0.0.1`
- [ ] Daily database backup is scheduled and tested
- [ ] Media volume is included in backup schedule
- [ ] `docker compose ps` shows all containers as `Up`
- [ ] Health check endpoint responds: `GET /api/v1/health`

---

## Day-to-Day Operations

All commands run from `questbee/community/`:

| Task | Command |
|---|---|
| Start (first time / after code changes) | `docker compose up --build -d` |
| Normal restart | `docker compose up -d` |
| Stop, keep data | `docker compose down` |
| Stop, wipe all data | `docker compose down -v` |
| View logs | `docker compose logs -f api` |
| Update (pull + rebuild) | `git pull && docker compose up --build -d` |

---

## Troubleshooting

**Containers not starting**
```bash
docker compose logs api
docker compose logs db
docker compose logs web
```

**Database connection error**
```bash
docker compose ps
docker exec questbee-community-db-1 psql -U questbee -c "SELECT 1"
docker exec questbee-community-api-1 printenv DATABASE_URL
```

**Dashboard not reachable**
```bash
docker compose ps
docker compose port web 3000
```

**Disk space issues**
```bash
df -h
docker system prune    # remove unused containers and images
```

---

## See Also

- [Getting Started](getting-started.md) — Local development setup
- [Architecture](architecture.md) — System design
- [API Reference](api-reference.md) — Endpoint reference
