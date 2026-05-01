---
name: ghost-newsletters
description: "Create and manage Ghost newsletters, configure email delivery via Mailgun, manage sender settings, and handle multiple newsletters for audience segmentation."
allowed-tools: Read, Write, Bash, Glob, Grep
---

# Ghost Newsletters (Admin API)

## Overview

Ghost supports multiple newsletters per publication. Members can subscribe to specific newsletters independently, enabling audience segmentation. Sending a newsletter is done via the post publish operation — not a separate API call.

**Prerequisite:** Authentication configured — see `ghost-admin-api-auth`.

**Email delivery:** Self-hosted Ghost requires Mailgun (the only supported bulk email provider). Ghost(Pro) includes built-in delivery.

**Announce at start:** "I'm using the ghost-newsletters skill."

---

## Mailgun Setup (Self-hosted)

### Step 1 — Create a Mailgun account

Sign up at mailgun.com. Free tier: 600 emails/month.

### Step 2 — Verify your sending domain

In Mailgun: Sending → Domains → Add new domain → Follow DNS verification steps (add MX, SPF, DKIM records to your DNS).

### Step 3 — Configure Ghost

In Ghost Admin: Settings → Email newsletter → scroll to "Mailgun region and API key".

Or set in `config.production.json`:
```json
{
  "mail": {
    "transport": "SMTP",
    "options": {
      "host": "smtp.mailgun.org",
      "port": 587,
      "secure": false,
      "auth": {
        "user": "postmaster@mg.example.com",
        "pass": "your_mailgun_smtp_password"
      }
    }
  }
}
```

---

## Browse Newsletters

```bash
curl -H "Authorization: Ghost $TOKEN" \
  -H "Accept-Version: v5.0" \
  "$GHOST_ADMIN_URL/ghost/api/admin/newsletters/"
```

Note the `slug` field of each newsletter — you need it when sending posts.

---

## Create a Newsletter

```bash
curl -X POST \
  -H "Authorization: Ghost $TOKEN" \
  -H "Accept-Version: v5.0" \
  -H "Content-Type: application/json" \
  -d '{
    "newsletters": [{
      "name": "Weekly Digest",
      "description": "A roundup of the week'\''s best posts",
      "sender_name": "The Team",
      "sender_email": "hello@example.com",
      "sender_reply_to": "hello@example.com",
      "status": "active",
      "subscribe_on_signup": true,
      "visibility": "members"
    }]
  }' \
  "$GHOST_ADMIN_URL/ghost/api/admin/newsletters/"
```

The `slug` is auto-generated from `name`. Note it for use in post sending.

---

## Newsletter Fields Reference

```json
{
  "name": "Newsletter Name",
  "description": "What subscribers can expect",
  "slug": "newsletter-name",
  "status": "active",
  "visibility": "members",
  "subscribe_on_signup": true,
  "sender_name": "Publication Name",
  "sender_email": "hello@example.com",
  "sender_reply_to": "hello@example.com",
  "header_image": "https://example.com/header.jpg",
  "title_font_category": "serif",
  "body_font_category": "sans_serif",
  "show_feature_image": true,
  "footer_content": "<p>Unsubscribe | Manage preferences</p>",
  "show_badge": true,
  "title_alignment": "left"
}
```

| Field | Options |
|---|---|
| `status` | `active`, `archived` |
| `visibility` | `members`, `paid` |
| `title_font_category` | `serif`, `sans_serif` |
| `body_font_category` | `serif`, `sans_serif` |
| `title_alignment` | `left`, `center` |
| `header_image` | URL, recommended 1200×600px |

---

## Update a Newsletter

```bash
curl -X PUT \
  -H "Authorization: Ghost $TOKEN" \
  -H "Accept-Version: v5.0" \
  -H "Content-Type: application/json" \
  -d '{
    "newsletters": [{
      "sender_name": "Updated Name",
      "body_font_category": "serif"
    }]
  }' \
  "$GHOST_ADMIN_URL/ghost/api/admin/newsletters/{NEWSLETTER_ID}/"
```

---

## Sending Posts to a Newsletter

Sending is controlled via parameters on the **post publish** request (see `ghost-content`). The newsletter `slug` is the key.

### Send to all subscribers of a newsletter

```bash
curl -X PUT \
  -H "Authorization: Ghost $TOKEN" \
  -H "Accept-Version: v5.0" \
  -H "Content-Type: application/json" \
  "$GHOST_ADMIN_URL/ghost/api/admin/posts/{POST_ID}/?newsletter=weekly-digest" \
  -d '{
    "posts": [{
      "status": "published",
      "email_segment": "all",
      "updated_at": "'"$UPDATED_AT"'"
    }]
  }'
```

### Send to free members only

```json
{
  "email_segment": "free"
}
```

### Send to paid members only

```json
{
  "email_segment": "paid"
}
```

### Email-only (no website publication)

```json
{
  "status": "published",
  "email_only": true,
  "email_segment": "all"
}
```

Status becomes `sent` when delivery completes — this is a terminal state.

### Scheduled newsletter send

```json
{
  "status": "scheduled",
  "published_at": "2024-09-01T09:00:00.000Z",
  "email_segment": "all"
}
```

---

## Archive a Newsletter

Archived newsletters stop accepting new subscribers but existing subscriptions are preserved.

```bash
curl -X PUT \
  -H "Authorization: Ghost $TOKEN" \
  -H "Accept-Version: v5.0" \
  -H "Content-Type: application/json" \
  -d '{"newsletters": [{"status": "archived"}]}' \
  "$GHOST_ADMIN_URL/ghost/api/admin/newsletters/{NEWSLETTER_ID}/"
```

---

## Member Newsletter Subscriptions

To see which newsletters a member is subscribed to:

```bash
curl -H "Authorization: Ghost $TOKEN" \
  -H "Accept-Version: v5.0" \
  "$GHOST_ADMIN_URL/ghost/api/admin/members/{MEMBER_ID}/?include=newsletters"
```

To update a member's subscriptions, see `ghost-members`.

---

## Portal Subscribe Links (for themes)

Members can subscribe/manage from the front-end via Portal hash links:

```html
<!-- Subscribe to a specific newsletter -->
<a href="#/portal/signup?newsletters=weekly-digest">Subscribe to Weekly Digest</a>

<!-- Manage all subscriptions -->
<a href="#/portal/account">Manage subscriptions</a>
```

---

## Checklist

- [ ] Mailgun domain verified with DNS records (SPF, DKIM, MX)
- [ ] Ghost mail config pointing to Mailgun SMTP
- [ ] Newsletter created and `slug` noted
- [ ] Test email sent before first real send
- [ ] `subscribe_on_signup: true` set if new members should auto-subscribe
- [ ] `email_segment` set correctly on post publish (all / free / paid)
- [ ] Scheduled sends use UTC ISO 8601 `published_at`
