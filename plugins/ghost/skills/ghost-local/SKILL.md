---
name: ghost-local
description: "Install, run, and manage a local Ghost instance for development and theme testing. Covers ghost-cli commands, config, logs, and troubleshooting."
allowed-tools: Read, Write, Bash, Glob, Grep
---

# Ghost Local Development

## Overview

A local Ghost install uses SQLite (no MySQL needed), runs at `http://localhost:2368`, and enables live theme reloading. It is the standard environment for theme development and API testing.

**Announce at start:** "I'm using the ghost-local skill."

---

## Prerequisites

```bash
node --version   # Must be Node.js 18 LTS or 22 LTS
npm --version    # Comes with Node.js
```

Install Ghost CLI globally:
```bash
npm install -g ghost-cli@latest
```

---

## Install a Local Instance

```bash
# Create a directory for your Ghost install
mkdir my-ghost && cd my-ghost

# Install in local/dev mode (SQLite, no process manager)
ghost install local
```

Ghost starts automatically after install.

- Frontend: `http://localhost:2368`
- Admin: `http://localhost:2368/ghost`
- Complete setup wizard on first visit

---

## Daily CLI Commands

### Start / Stop / Restart

```bash
ghost start       # Start Ghost (from the install directory)
ghost stop        # Stop Ghost
ghost restart     # Restart Ghost (required after adding new theme files)
ghost run         # Run directly in foreground — shows all output, no process manager
```

### Status & Info

```bash
ghost ls          # List all Ghost instances and their status/ports
ghost doctor      # Run diagnostics — catches common config and startup issues
```

### Logs

```bash
ghost log         # Show recent logs
ghost log -f      # Follow logs in real time (Ctrl+C to stop)
ghost log -e      # Show errors only
ghost log -n 50   # Show last 50 lines
```

### Config

```bash
ghost config                     # Show all current config
ghost config url http://localhost:2369   # Change a value
ghost config port 2369           # Change port
```

Config is stored in `config.development.json` in the install directory.

### Update & Backup

```bash
ghost update                     # Update to latest Ghost
ghost update 5.x.x               # Update to a specific version
ghost backup                     # Creates a full backup: content JSON, member CSV, themes, media
```

### Uninstall

```bash
ghost uninstall   # Removes Ghost completely — irreversible
```

---

## Default Directory Layout

```
my-ghost/
├── config.development.json   # Local config (url, port, db, mail)
├── content/
│   ├── data/                 # SQLite database
│   ├── images/               # Uploaded media
│   ├── logs/
│   ├── settings/
│   │   └── routes.yaml       # Custom routing (see ghost-themes-routing)
│   └── themes/               # Drop custom themes here
│       ├── casper/           # Default theme
│       └── your-theme/       # Your custom theme
└── current -> /path/to/ghost/core   # Symlink to Ghost version
```

---

## Installing and Testing a Theme

```bash
# Copy your theme into the themes directory
cp -r /path/to/my-theme content/themes/my-theme

# Restart Ghost so it detects the new theme
ghost restart

# Activate via Admin: Settings → Design → Change theme
# Or via Admin API — see ghost-admin-api-auth + ghost-themes-templates
```

**Live reload:** Edits to existing `.hbs` and asset files are picked up automatically. Adding *new* files requires `ghost restart`.

### Validate with GScan

```bash
npm install -g gscan

# Validate a theme directory
gscan content/themes/my-theme

# Validate a zipped theme
gscan -z my-theme.zip
```

GScan reports fatal errors, deprecations, and compatibility warnings. Fix all fatal errors before uploading to production.

---

## Key Config Options (`config.development.json`)

```json
{
  "url": "http://localhost:2368",
  "server": {
    "port": 2368,
    "host": "127.0.0.1"
  },
  "database": {
    "client": "sqlite3",
    "connection": { "filename": "content/data/ghost-local.db" }
  },
  "mail": { "transport": "Direct" },
  "logging": {
    "transports": ["stdout"],
    "level": "info"
  },
  "process": "local"
}
```

Change port if you need multiple Ghost instances running simultaneously:
```bash
ghost config port 2369
ghost restart
```

---

## Running Multiple Instances

```bash
mkdir ghost-site-2 && cd ghost-site-2
ghost install local --port 2369
```

Use `ghost ls` to see all running instances.

---

## Troubleshooting

**Ghost won't start:**
```bash
ghost doctor          # Run diagnostics first
ghost log -e          # Check for error messages
```

**Port already in use:**
```bash
lsof -i :2368         # Find what's using the port
ghost config port 2370 && ghost restart
```

**Theme not appearing:**
```bash
ghost restart         # Always restart after adding new theme files
```

**Database issues:**
```bash
# Nuclear option — delete the database and start fresh
rm content/data/ghost-local.db
ghost start
```

**Update broke something:**
```bash
ghost update --rollback   # Roll back to previous version
```

---

## Checklist

- [ ] Node.js 18 or 22 LTS installed
- [ ] `ghost-cli` installed globally
- [ ] `ghost install local` run in a dedicated directory
- [ ] Setup wizard completed at `http://localhost:2368/ghost`
- [ ] Theme placed in `content/themes/` and activated
- [ ] `gscan` run on theme — no fatal errors
