# ThinkMoreStupidLess Claude Plugin Marketplace

A curated marketplace of Claude Code plugins.

## Available Plugins

### ghost

Ghost blogging platform tools covering the full lifecycle: local development, production deployment, content management, newsletters, memberships, theme development, routing, webhooks, headless mode, and platform migration.

**Skills:**

| Skill | Purpose |
|---|---|
| `ghost-admin-api-auth` | Authenticate against the Admin API (JWT, Staff Token, Session) |
| `ghost-local` | Install and run Ghost locally for development and theme testing |
| `ghost-deploy` | Deploy to production: Ubuntu VPS, Docker Compose, SSL, NGINX |
| `ghost-content` | Create, edit, publish, and schedule posts and pages |
| `ghost-newsletters` | Manage newsletters, configure Mailgun, send to segments |
| `ghost-members` | Members, tiers, offers/discounts, Stripe subscriptions |
| `ghost-content-api` | Query content via the public read-only Content API |
| `ghost-themes-templates` | Handlebars theme structure, helpers, contexts, members integration |
| `ghost-themes-routing` | routes.yaml: collections, channels, taxonomies, redirects |
| `ghost-webhooks` | Configure and handle all 31 Ghost webhook events |
| `ghost-headless` | Use Ghost as a headless CMS with Next.js, Gatsby, Nuxt, Eleventy |
| `ghost-migrate` | Migrate from Substack, WordPress, Medium, Mailchimp, and others |

---

## Installation

### Install from GitHub

```bash
# Add this marketplace
/plugin marketplace add thinkmorestupidless/claude-marketplace

# Install the ghost plugin
/plugin install ghost@thinkmorestupidless-marketplace
```

### Install Locally (Development)

```bash
# Add local marketplace for testing
/plugin marketplace add /Users/thinkmore/Documents/projects/thinkmorestupidless/claude-marketplace

# Install plugin
/plugin install ghost@thinkmorestupidless-marketplace
```

---

## Plugin Development

To add a new plugin to this marketplace:

1. Create plugin in `plugins/your-plugin/`
2. Add plugin manifest at `plugins/your-plugin/.claude-plugin/plugin.json`
3. Add agents in `plugins/your-plugin/agents/<agent-name>.md`
4. Add skills in `plugins/your-plugin/skills/<skill-name>/SKILL.md`
5. Register in `.claude-plugin/marketplace.json`
6. Update this README with plugin documentation

## License

Apache License 2.0 - See individual plugins for their specific licenses.

## Contact

Trevor Burton-McCreadie
Email: trevor@thinkmorestupidless.com
GitHub: [@thinkmorestupidless](https://github.com/thinkmorestupidless)
