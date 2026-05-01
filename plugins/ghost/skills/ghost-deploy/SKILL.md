---
name: ghost-deploy
description: "Deploy Ghost to production: Ubuntu VPS install, Docker Compose stack, SSL, NGINX, MySQL, updates, and backups."
allowed-tools: Read, Write, Bash, Glob, Grep
---

# Ghost Production Deployment

## Overview

Two primary deployment paths:
1. **Ubuntu + ghost-cli** — Recommended for VPS; handles NGINX, MySQL, SSL, and systemd automatically
2. **Docker Compose** — Good for containerised environments; official stack includes Ghost, Caddy (TLS), and MySQL

Ghost(Pro) at ghost.org is the zero-ops managed option.

**Announce at start:** "I'm using the ghost-deploy skill."

---

## Path 1: Ubuntu VPS

### Requirements

- Ubuntu 22.04 or 24.04 (LTS)
- 1 GB RAM minimum (2 GB recommended)
- A domain name pointing to the server
- Root or sudo access

### Step 1 — System preparation

```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Install NGINX
sudo apt install -y nginx

# Install MySQL 8
sudo apt install -y mysql-server
sudo mysql_secure_installation

# Install Node.js 22 LTS
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt install -y nodejs

# Install Ghost CLI
sudo npm install -g ghost-cli@latest
```

### Step 2 — Create Ghost user and directory

```bash
# Create a dedicated non-root user
sudo adduser --disabled-password --gecos "" ghost-user
sudo usermod -aG sudo ghost-user

# Create install directory with correct ownership
sudo mkdir -p /var/www/ghost
sudo chown ghost-user:ghost-user /var/www/ghost
sudo chmod 775 /var/www/ghost

# Switch to ghost user
sudo -i -u ghost-user
cd /var/www/ghost
```

### Step 3 — Install Ghost

```bash
ghost install
```

The interactive installer will prompt for:
- Blog URL (e.g., `https://example.com`)
- MySQL hostname, username, password, database name
- Whether to set up NGINX (yes)
- Whether to set up SSL via Let's Encrypt (yes — provide email)
- Whether to set up systemd (yes)

Ghost will be running and accessible at your domain when complete.

### Step 4 — Verify

```bash
ghost ls        # Should show the instance as running
ghost doctor    # Confirm no issues
```

Admin panel: `https://example.com/ghost`

---

## Path 2: Docker Compose

### Requirements

- Docker and Docker Compose installed
- A domain name with DNS pointed to the server
- Ports 80 and 443 open

### Step 1 — Clone the official Docker repo

```bash
git clone https://github.com/TryGhost/ghost-docker.git
cd ghost-docker
```

### Step 2 — Configure environment

```bash
cp .env.example .env
```

Edit `.env`:
```dotenv
DOMAIN=example.com
ADMIN_DOMAIN=example.com

# MySQL
DATABASE_ROOT_PASSWORD=strong_root_password_here
DATABASE_PASSWORD=strong_ghost_password_here

# SMTP (required for newsletters — use Mailgun)
SMTP_HOST=smtp.mailgun.org
SMTP_PORT=587
SMTP_USER=postmaster@mg.example.com
SMTP_PASSWORD=your_mailgun_smtp_password

# Optional profiles: analytics, activitypub
COMPOSE_PROFILES=
```

### Step 3 — Start the stack

```bash
docker compose up -d
```

Caddy automatically provisions Let's Encrypt TLS certificates on first start. Ghost admin available at `https://example.com/ghost`.

### Step 4 — Updates

```bash
git pull
docker compose pull
docker compose up -d
```

### Optional profiles

```bash
# Enable Tinybird analytics
COMPOSE_PROFILES=analytics docker compose up -d

# Enable ActivityPub (fediverse)
COMPOSE_PROFILES=activitypub docker compose up -d

# Enable both
COMPOSE_PROFILES=analytics,activitypub docker compose up -d
```

---

## Migrating from Ghost CLI to Docker

```bash
# From inside the ghost-docker directory
bash scripts/migrate.sh
```

This script exports content from an existing CLI install and imports it into the Docker stack.

---

## Updating Ghost (CLI installs)

```bash
cd /var/www/ghost
ghost update              # Update to latest
ghost update 5.x.x        # Update to specific version
ghost update --rollback   # Roll back if something breaks
```

Always check the Ghost changelog at ghost.org/changelog before major version updates.

---

## Backup & Restore

### Backup

```bash
ghost backup
```

Creates a timestamped zip in the current directory containing:
- Content export (JSON)
- Member list (CSV)
- All themes
- All uploaded media

### Restore

In Ghost Admin: Settings → Labs → Import content → upload the JSON.

For a full restore including media, extract the zip and copy the `content/` directory back into place before starting Ghost.

---

## Separate Admin Domain (Security)

Ghost recommends serving the admin panel from a separate subdomain to isolate it from front-end code injection risks.

In `config.production.json`:
```json
{
  "url": "https://example.com",
  "admin": {
    "url": "https://admin.example.com"
  }
}
```

Configure NGINX with a second server block pointing to the same Ghost instance for `admin.example.com`.

---

## Key Production Config Options

```json
{
  "url": "https://example.com",
  "database": {
    "client": "mysql",
    "connection": {
      "host": "localhost",
      "user": "ghost",
      "password": "secret",
      "database": "ghost_prod"
    }
  },
  "mail": {
    "transport": "SMTP",
    "options": {
      "host": "smtp.mailgun.org",
      "port": 587,
      "auth": {
        "user": "postmaster@mg.example.com",
        "pass": "smtp_password"
      }
    }
  },
  "logging": {
    "transports": ["file"],
    "level": "warn"
  }
}
```

---

## Checklist

- [ ] Domain DNS A record pointing to server IP
- [ ] NGINX, MySQL 8, Node.js 22 LTS installed (Ubuntu path)
- [ ] Ghost installed as non-root user
- [ ] SSL certificate provisioned (Let's Encrypt)
- [ ] Admin setup wizard completed
- [ ] Mail transport configured (required for newsletters)
- [ ] Backup scheduled (ghost backup or Docker volume backup)
- [ ] `ghost doctor` reports no issues
