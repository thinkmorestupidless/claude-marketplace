---
name: ghost-members
description: "Manage Ghost members via the Admin API: CRUD, tiers, offers/discounts, labels, Stripe subscriptions, and bulk CSV import/export."
allowed-tools: Read, Write, Bash, Glob, Grep
---

# Ghost Members & Subscriptions (Admin API)

## Overview

Ghost's membership system supports free and paid members with Stripe for payment processing. Ghost takes 0% revenue — only Stripe's processing fees apply. This skill covers member management, tiers, offers, and subscription data.

**Prerequisite:** Authentication configured — see `ghost-admin-api-auth`.

**Announce at start:** "I'm using the ghost-members skill."

---

## Members

### Browse Members

```bash
curl -H "Authorization: Ghost $TOKEN" \
  -H "Accept-Version: v5.0" \
  "$GHOST_ADMIN_URL/ghost/api/admin/members/?include=newsletters,labels&limit=20"
```

Common filter examples:
```bash
# Free members only
?filter=status:free

# Paid members
?filter=status:paid

# Members with a specific label
?filter=label:vip

# Members who signed up in the last 30 days
?filter=created_at:>now-30d

# Members who haven't opened an email recently
?filter=email_open_rate:<20
```

### Get a Single Member

```bash
curl -H "Authorization: Ghost $TOKEN" \
  -H "Accept-Version: v5.0" \
  "$GHOST_ADMIN_URL/ghost/api/admin/members/{MEMBER_ID}/?include=newsletters,labels"
```

### Create a Member

```bash
curl -X POST \
  -H "Authorization: Ghost $TOKEN" \
  -H "Accept-Version: v5.0" \
  -H "Content-Type: application/json" \
  -d '{
    "members": [{
      "email": "reader@example.com",
      "name": "Jane Smith",
      "note": "Referred by conference",
      "labels": [{"name": "VIP"}],
      "newsletters": [{"id": "{NEWSLETTER_ID}"}],
      "email_disabled": false
    }]
  }' \
  "$GHOST_ADMIN_URL/ghost/api/admin/members/"
```

`email_disabled: true` suppresses all email to this member without unsubscribing them.

### Update a Member

```bash
curl -X PUT \
  -H "Authorization: Ghost $TOKEN" \
  -H "Accept-Version: v5.0" \
  -H "Content-Type: application/json" \
  -d '{
    "members": [{
      "name": "Jane Smith-Jones",
      "labels": [{"name": "VIP"}, {"name": "Speaker"}]
    }]
  }' \
  "$GHOST_ADMIN_URL/ghost/api/admin/members/{MEMBER_ID}/"
```

**Note on labels:** The `labels` array is a full replacement, not a merge. Include all labels you want to retain.

### Delete a Member

```bash
curl -X DELETE \
  -H "Authorization: Ghost $TOKEN" \
  -H "Accept-Version: v5.0" \
  "$GHOST_ADMIN_URL/ghost/api/admin/members/{MEMBER_ID}/"
```

Returns `204 No Content`.

---

## Member Fields Reference

```json
{
  "email": "member@example.com",
  "name": "Full Name",
  "note": "Internal staff note",
  "geolocation": "Country",
  "status": "free",
  "email_disabled": false,
  "labels": [{"name": "LabelName"}],
  "newsletters": [{"id": "newsletter_id"}],
  "email_count": 12,
  "email_opened_count": 8,
  "email_open_rate": 66,
  "last_seen_at": "2024-08-01T12:00:00.000Z",
  "created_at": "2024-01-01T00:00:00.000Z",
  "subscriptions": []
}
```

`status` is read-only — it reflects whether the member has an active paid Stripe subscription (`free`, `paid`, or `comped`).

---

## Tiers

Tiers define membership levels and control content visibility. There is always one free tier and optionally multiple paid tiers.

### Browse Tiers

```bash
curl -H "Authorization: Ghost $TOKEN" \
  -H "Accept-Version: v5.0" \
  "$GHOST_ADMIN_URL/ghost/api/admin/tiers/?include=monthly_price,yearly_price,benefits"
```

### Create a Paid Tier

```bash
curl -X POST \
  -H "Authorization: Ghost $TOKEN" \
  -H "Accept-Version: v5.0" \
  -H "Content-Type: application/json" \
  -d '{
    "tiers": [{
      "name": "Supporter",
      "description": "Support our work and get full access",
      "type": "paid",
      "monthly_price": 500,
      "yearly_price": 5000,
      "currency": "usd",
      "visibility": "public",
      "welcome_page_url": "/welcome",
      "benefits": ["Full archive access", "Monthly Q&A", "Discord community"]
    }]
  }' \
  "$GHOST_ADMIN_URL/ghost/api/admin/tiers/"
```

Prices are in **cents** (500 = $5.00). Currency is lowercase ISO 4217.

### Update a Tier

```bash
curl -X PUT \
  -H "Authorization: Ghost $TOKEN" \
  -H "Accept-Version: v5.0" \
  -H "Content-Type: application/json" \
  -d '{"tiers": [{"monthly_price": 700, "yearly_price": 7000}]}' \
  "$GHOST_ADMIN_URL/ghost/api/admin/tiers/{TIER_ID}/"
```

**Existing subscribers are not affected** by price changes — only new subscriptions use the updated price.

### Archive a Tier

```bash
curl -X PUT \
  -H "Authorization: Ghost $TOKEN" \
  -H "Accept-Version: v5.0" \
  -H "Content-Type: application/json" \
  -d '{"tiers": [{"active": false}]}' \
  "$GHOST_ADMIN_URL/ghost/api/admin/tiers/{TIER_ID}/"
```

---

## Offers (Discounts)

Offers apply discounts to a specific tier + billing cadence combination.

### Create an Offer

```bash
curl -X POST \
  -H "Authorization: Ghost $TOKEN" \
  -H "Accept-Version: v5.0" \
  -H "Content-Type: application/json" \
  -d '{
    "offers": [{
      "name": "Launch Special",
      "code": "LAUNCH50",
      "type": "percent",
      "amount": 50,
      "duration": "once",
      "tier": {"id": "{TIER_ID}"},
      "cadence": "monthly"
    }]
  }' \
  "$GHOST_ADMIN_URL/ghost/api/admin/offers/"
```

| Field | Options |
|---|---|
| `type` | `percent`, `fixed` |
| `duration` | `once`, `forever`, `repeating` (monthly only) |
| `cadence` | `monthly`, `yearly` |
| `amount` | Percentage (0–100) or fixed amount in cents |

Share the offer link: `https://example.com/#/portal/signup?offer=LAUNCH50`

### Browse Offers

```bash
curl -H "Authorization: Ghost $TOKEN" \
  -H "Accept-Version: v5.0" \
  "$GHOST_ADMIN_URL/ghost/api/admin/offers/"
```

---

## Stripe Subscription Data

Member subscription objects contain full Stripe details:

```json
{
  "subscriptions": [{
    "id": "sub_xxx",
    "customer": {"id": "cus_xxx"},
    "plan": {
      "id": "price_xxx",
      "nickname": "Monthly",
      "amount": 500,
      "currency": "usd",
      "interval": "month"
    },
    "status": "active",
    "start_date": "2024-01-01T00:00:00.000Z",
    "current_period_end": "2024-09-01T00:00:00.000Z",
    "cancel_at_period_end": false,
    "tier": {"id": "tier_id", "name": "Supporter"},
    "offer": null
  }]
}
```

---

## CSV Import / Export

### Export all members

In Ghost Admin: Members → Export members (CSV). This is a UI-only operation.

### Import members from CSV

```bash
# CSV must have at minimum an "email" column
# Optional columns: name, note, subscribed_to_emails, labels, created_at

curl -X POST \
  -H "Authorization: Ghost $TOKEN" \
  -H "Accept-Version: v5.0" \
  -F "membersfile=@members.csv" \
  "$GHOST_ADMIN_URL/ghost/api/admin/members/upload/"
```

---

## Complimentary (Free Paid Access) Members

To grant a member paid-tier access without charging them:

In Ghost Admin: Members → select member → Subscription → Give complimentary subscription.

Via API, create a member with `status: "comped"` or update via the Ghost Admin UI — comped subscriptions cannot currently be set purely via the REST API.

---

## Checklist

- [ ] `ghost-admin-api-auth` completed
- [ ] Stripe connected in Ghost Admin (Settings → Membership) for paid tiers
- [ ] Tier IDs noted for offer creation
- [ ] Newsletter IDs noted for member subscription management
- [ ] Labels array is full-replacement — include all existing labels on update
- [ ] Prices specified in cents, currency in lowercase ISO 4217
