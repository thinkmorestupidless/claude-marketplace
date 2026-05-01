---
name: ghost-themes-routing
description: "Configure Ghost routing via routes.yaml: custom routes, collections, channels, taxonomies, URL structures, and redirects."
allowed-tools: Read, Write, Bash, Glob, Grep
---

# Ghost Theme Routing (routes.yaml)

## Overview

Ghost's routing is configured in `content/settings/routes.yaml`. It controls how URLs map to templates and content. Three mechanisms: **routes** (custom URLs), **collections** (post groupings with their own URL structure), and **taxonomies** (tag/author archive URL prefixes). **Channels** are a bonus fourth mechanism for filtered content streams.

After editing `routes.yaml`, restart Ghost for changes to take effect.

**Announce at start:** "I'm using the ghost-themes-routing skill."

---

## File Location

```
content/settings/routes.yaml
```

Default (minimal) routes.yaml:
```yaml
routes:

collections:
  /:
    permalink: /{slug}/
    template: index

taxonomies:
  tag: /tag/{slug}/
  author: /author/{slug}/
```

---

## 1. Routes — Custom URLs

Routes map a specific URL pattern to a template. They do not automatically load any content — you control what data is available.

### Static route (template only)

```yaml
routes:
  /about/:
    template: about
  /contact/:
    template: contact
```

Maps `/about/` → renders `about.hbs` (or `page.hbs` if not found).

### Route with a data binding

Load a specific page or post into the route's context:

```yaml
routes:
  /about/:
    data: page.about-us
    template: about
  /welcome/:
    data: post.welcome-to-ghost
    template: custom-welcome
```

`data: page.{slug}` loads the page with that slug. `data: post.{slug}` loads a post. The full page/post object is available in the template.

### Route with controller

```yaml
routes:
  /featured/:
    controller: channel
    filter: featured:true
    template: featured
```

This makes `/featured/` a paginated channel of featured posts (see Channels below).

---

## 2. Collections — Post URL Structures

Collections control which posts appear at which URLs and how the permalink is structured. Every post belongs to exactly one collection.

### Default single collection

```yaml
collections:
  /:
    permalink: /{slug}/
    template: index
```

All posts are at `/{slug}/`, listed on the homepage.

### Split collection (blog + podcast)

```yaml
collections:
  /blog/:
    permalink: /blog/{slug}/
    template: blog-index
    filter: tag:-podcast

  /podcast/:
    permalink: /podcast/{slug}/
    template: podcast-index
    filter: tag:podcast
```

Posts tagged `podcast` go to `/podcast/{slug}/` and list at `/podcast/`. All other posts go to `/blog/{slug}/`.

**Important:** A post matching both filters goes to the first matching collection. Use mutually exclusive filters.

### Permalink variables

| Variable | Replaced with |
|---|---|
| `{slug}` | Post slug |
| `{id}` | Post ID |
| `{year}` | 4-digit year from `published_at` |
| `{month}` | 2-digit month |
| `{day}` | 2-digit day |
| `{primary_tag}` | Primary tag slug |
| `{primary_author}` | Primary author slug |

Examples:
```yaml
permalink: /{year}/{month}/{slug}/        # /2024/08/my-post/
permalink: /{primary_tag}/{slug}/         # /tech/my-post/
permalink: /blog/{slug}/                  # /blog/my-post/
```

### Collection template and data

```yaml
collections:
  /:
    permalink: /{slug}/
    template:
      - home        # Used for page 1 (homepage)
      - index       # Used for page 2+
    filter: featured:true
    order: published_at desc
    limit: 12
    data: page.home   # Bind homepage page data to context
```

---

## 3. Taxonomies — Tag and Author URL Prefixes

Control the URL prefix for tag and author archives:

```yaml
taxonomies:
  tag: /tag/{slug}/           # Default
  author: /author/{slug}/     # Default
```

Change to custom prefixes:

```yaml
taxonomies:
  tag: /topic/{slug}/
  author: /writer/{slug}/
```

This changes `example.com/tag/tech/` to `example.com/topic/tech/`.

---

## 4. Channels — Filtered Content Streams

Channels create paginated, filtered post streams at any URL without affecting post permalinks. Unlike collections, channels do not "own" posts — a post can appear in multiple channels.

```yaml
routes:
  /featured/:
    controller: channel
    filter: featured:true
    template: channel-featured
    limit: 10
    order: published_at desc

  /longform/:
    controller: channel
    filter: reading_time:>10
    template: channel-longform
```

Channels support full NQL filters (same syntax as the Content API `?filter=` param).

---

## 5. Redirects

Redirects are in a separate file: `content/data/redirects.yaml`

```yaml
301:
  /old-url/: /new-url/
  /old-category/{slug}/: /{slug}/

302:
  /temp-page/: /new-temp/
```

Supports regex patterns:

```yaml
301:
  ^/blog/(\d{4})/(\d{2})/(.*)$: /\3
```

After editing, restart Ghost or go to Settings → Labs → Redirects to upload.

---

## Complete routes.yaml Example

A publication with a main blog, a newsletter archive, featured posts channel, and custom topic URLs:

```yaml
routes:
  /featured/:
    controller: channel
    filter: featured:true
    template: featured
    limit: 12

  /about/:
    data: page.about
    template: about

collections:
  /:
    permalink: /{slug}/
    template:
      - home
      - index
    filter: tag:-newsletter

  /newsletter/:
    permalink: /newsletter/{slug}/
    template: newsletter-index
    filter: tag:newsletter

taxonomies:
  tag: /topic/{slug}/
  author: /writer/{slug}/
```

---

## Template Resolution for Routes and Collections

When Ghost renders a route or collection page, it searches for templates in this order:

For a collection at `/blog/` with `template: blog-index`:
1. `blog-index.hbs`
2. `index.hbs`

For a collection at `/blog/my-post/` (permalink):
1. `post-my-post.hbs` (slug-specific)
2. `post.hbs`
3. `page.hbs` (if it's a page)

For a tag at `/topic/tech/`:
1. `tag-tech.hbs` (slug-specific)
2. `tag.hbs`
3. `index.hbs`

---

## Applying routes.yaml Changes

```bash
# Local development
ghost restart

# Production (Ubuntu/CLI)
cd /var/www/ghost && ghost restart

# Production (Docker)
docker compose restart ghost
```

Alternatively, in Ghost Admin: Settings → Labs → Routes → Upload routes.yaml.

---

## Checklist

- [ ] `routes.yaml` in `content/settings/`
- [ ] Collection filters are mutually exclusive (each post in exactly one collection)
- [ ] Ghost restarted after every change to `routes.yaml`
- [ ] Custom permalink variables validated — `{year}`, `{month}` require `published_at` to be set on posts
- [ ] Channels use `controller: channel` (not a collection entry)
- [ ] Redirects in `content/data/redirects.yaml` (separate from routes)
- [ ] Taxonomy URL changes updated in any hardcoded theme navigation links
