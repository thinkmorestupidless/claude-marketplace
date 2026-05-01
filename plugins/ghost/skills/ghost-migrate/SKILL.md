---
name: ghost-migrate
description: "Migrate content and members to Ghost from Substack, WordPress, Medium, Mailchimp, and other platforms. Covers Ghost-to-Ghost migration and member/Stripe portability."
allowed-tools: Read, Write, Bash, Glob, Grep
---

# Ghost Migration

## Overview

Ghost supports importing content and members from 15+ platforms. Migration is a two-part process: importing **content** (posts, pages, tags) and importing **members** (subscriber lists). These are handled separately.

**Ghost(Pro)** offers a concierge migration service — if you are moving a large publication, contact Ghost support before attempting a DIY migration.

**Announce at start:** "I'm using the ghost-migrate skill."

---

## General Import Process

### Content import (all platforms)

1. Export your content from the source platform (format varies — see per-platform below)
2. If needed, convert to Ghost JSON using `@tryghost/migrate` CLI tool
3. Import via Ghost Admin: Settings → Labs → Import content → Upload JSON

### Member import

1. Export members as CSV from the source platform
2. In Ghost Admin: Members → Import members → Upload CSV

CSV minimum columns: `email`. Optional: `name`, `note`, `subscribed_to_emails`, `labels`, `created_at`.

---

## Ghost Migration CLI

The official migration tool handles format conversion for most platforms:

```bash
npm install -g @tryghost/migrate
```

### Available migrate commands

```bash
migrate --help

# Platform-specific subcommands:
migrate substack
migrate wordpress
migrate medium
migrate mailchimp
migrate ghost          # Ghost-to-Ghost
migrate beehiiv
migrate squarespace
migrate convertkit
migrate patreon
migrate memberful
migrate gumroad
migrate buttondown
migrate jekyll
migrate csv            # Generic CSV for member imports
```

---

## Platform-Specific Guides

### Substack

```bash
# Export from Substack: Settings → Exports → request export
# You'll receive a zip with posts CSV, subscribers CSV, and attachments

migrate substack \
  --pathToZip /path/to/substack-export.zip \
  --url https://yournewsite.com
```

The tool converts posts to Ghost JSON and generates an importable zip. Attachments (images) are downloaded and embedded.

For subscribers: use the `subscribers.csv` from the Substack export directly in Ghost's member import.

### WordPress

```bash
# Export from WordPress: Tools → Export → All content (XML)

migrate wordpress \
  --pathToFile /path/to/wordpress.xml \
  --url https://yournewsite.com
```

Options:
```bash
--addTag wordpress          # Tag all imported posts
--filterTags news,tech      # Import only posts with these tags
--excerpt false             # Don't generate excerpts
```

For WordPress.com hosted sites, use the WXR export format.

### Medium

```bash
# Export from Medium: Settings → Security and apps → Download your information
# Extract the zip — posts are in the 'posts' directory as HTML files

migrate medium \
  --pathToZip /path/to/medium-export.zip \
  --url https://yournewsite.com
```

Note: Medium exports do not include subscribers. You cannot migrate Medium followers to Ghost — you'll need to rebuild your list.

### Mailchimp

```bash
# Export from Mailchimp: Audience → Manage Audience → Export Audience (CSV)

migrate mailchimp \
  --pathToFile /path/to/mailchimp-export.csv
```

This generates a Ghost-compatible members CSV. Import it via Ghost Admin → Members → Import.

Mailchimp does not export post/campaign content in a format suitable for Ghost — those must be migrated manually or skipped.

### Beehiiv

```bash
# Export from Beehiiv: Settings → Exports

migrate beehiiv \
  --pathToZip /path/to/beehiiv-export.zip \
  --url https://yournewsite.com
```

### Generic CSV (member list)

For any platform that provides a CSV of subscribers:

```bash
migrate csv \
  --pathToFile /path/to/subscribers.csv \
  --email email_address_column_name \
  --name full_name_column_name
```

---

## Ghost-to-Ghost Migration

Moving between two Ghost installations (e.g., self-hosted to Ghost(Pro), or between VPS providers):

### Step 1 — Export from source

```bash
# On the source server
ghost backup
```

This creates a zip containing:
- Content JSON export
- Members CSV
- All themes
- All media

Or export content only via Admin: Settings → Labs → Export your content.

### Step 2 — Import content to destination

```bash
# In Ghost Admin on the destination:
# Settings → Labs → Import content → upload the JSON
```

### Step 3 — Import members

```bash
# In Ghost Admin: Members → Import members → upload the CSV
```

### Step 4 — Copy media

Media files are not included in the content JSON import — they are in the backup zip under `content/images/`. Copy them to the destination server:

```bash
# Copy media directory to new server
rsync -avz /var/www/ghost/content/images/ user@newserver:/var/www/ghost/content/images/
```

### Step 5 — Copy themes

```bash
rsync -avz /var/www/ghost/content/themes/ user@newserver:/var/www/ghost/content/themes/
```

Then reactivate your theme in Ghost Admin: Settings → Design.

### Step 6 — DNS cutover

Once the destination is confirmed working:
1. Update DNS A record to new server IP
2. Update Ghost config `url` if the domain changed: `ghost config url https://newdomain.com && ghost restart`
3. Re-run SSL setup if needed: `ghost setup ssl`

---

## Stripe Subscription Portability

Paid member subscriptions are tied to your Stripe account. If you are migrating Ghost installations but keeping the same Stripe account:

- Stripe subscriptions continue uninterrupted
- Connect the same Stripe account on the new Ghost installation
- Members will be re-linked to their subscriptions automatically

If you are switching Stripe accounts (e.g., from a test account to a live one), subscriptions cannot be transferred — members will need to re-subscribe.

---

## Post-Migration Checks

```bash
# Verify content count in Ghost Admin
# Posts → All posts — check total matches source

# Check images are loading (scan for broken img src)
# Verify member count matches imported CSV row count

# Send a test newsletter to yourself to verify email delivery

# Check redirects — old URLs should 301 to new slugs
# content/data/redirects.yaml
```

---

## Common Issues

**Images not importing:** The Ghost JSON import does not download external images. Images from the source platform remain at their original URLs. Use a tool like `ghost-storage-adapter-s3` or manually download and re-upload images via Ghost Admin.

**Duplicate posts on re-import:** Ghost deduplicates on `slug`. If a post with the same slug already exists, the import skips it. Delete existing posts before re-importing if you need a clean reimport.

**Members marked as unsubscribed:** If the CSV `subscribed_to_emails` column is `false` or missing, Ghost imports the member but marks them as unsubscribed. Verify the CSV column mapping in the migrate tool output.

**Scheduled posts import as drafts:** Scheduling state is not preserved during import. Re-schedule manually after import.

---

## Checklist

- [ ] Source platform export downloaded and verified (not corrupted)
- [ ] `@tryghost/migrate` installed if format conversion needed
- [ ] Content imported via Settings → Labs → Import content
- [ ] Members imported via Members → Import members
- [ ] Media files copied to destination server (not included in JSON import)
- [ ] Themes copied and reactivated
- [ ] DNS updated and SSL re-provisioned on new server
- [ ] Test post and test newsletter send confirmed working
- [ ] Redirects configured for old URL patterns
- [ ] Stripe account connected on new installation
