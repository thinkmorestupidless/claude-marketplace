---
name: ghost-headless
description: "Use Ghost as a headless CMS with Next.js, Gatsby, Nuxt, Eleventy and others. Covers Content API integration, pagination, build-time queries, and the membership compatibility caveat."
allowed-tools: Read, Write, Bash, Glob, Grep
---

# Ghost Headless / JAMstack

## Overview

Ghost can act as a pure headless CMS — you query content via the Content API and render it with any front-end framework. The Handlebars theme layer is bypassed entirely.

**Critical limitation:** Ghost's membership features (Portal, content gating, Stripe subscriptions, email newsletters, analytics) **do not work in headless mode**. They are tied to the Handlebars frontend. If you need paid memberships, use the Handlebars theme system instead.

**Announce at start:** "I'm using the ghost-headless skill."

---

## Setup: Disable the Default Frontend

Enable Private Site Mode to prevent Ghost serving duplicate content via Handlebars while your headless front-end is live:

In Ghost Admin: Settings → General → Make this site private → Save.

This stops Ghost rendering the default Handlebars frontend but the Content API remains accessible.

---

## Content API Key

In Ghost Admin: Settings → Advanced → Integrations → Add custom integration → copy **Content API Key**.

```bash
GHOST_URL=https://example.com
GHOST_CONTENT_API_KEY=abc123
```

See `ghost-content-api` for the full API reference, NQL filtering, and pagination patterns.

---

## Next.js

### Install the SDK

```bash
npm install @tryghost/content-api
```

### Fetch posts at build time (App Router)

```ts
// lib/ghost.ts
import GhostContentAPI from '@tryghost/content-api';

export const ghost = new GhostContentAPI({
  url: process.env.GHOST_URL!,
  key: process.env.GHOST_CONTENT_API_KEY!,
  version: 'v5.0',
});
```

```ts
// app/blog/page.tsx
import { ghost } from '@/lib/ghost';

export default async function BlogPage() {
  const posts = await ghost.posts.browse({
    limit: 20,
    include: ['tags', 'authors'],
    fields: ['id', 'title', 'slug', 'excerpt', 'feature_image', 'published_at'],
  });

  return (
    <main>
      {posts.map(post => (
        <article key={post.id}>
          <a href={`/blog/${post.slug}`}>{post.title}</a>
          <p>{post.excerpt}</p>
        </article>
      ))}
    </main>
  );
}
```

### Dynamic post page

```ts
// app/blog/[slug]/page.tsx
import { ghost } from '@/lib/ghost';
import { notFound } from 'next/navigation';

export async function generateStaticParams() {
  const posts = await ghost.posts.browse({ limit: 100, fields: ['slug'] });
  return posts.map(p => ({ slug: p.slug }));
}

export default async function PostPage({ params }: { params: { slug: string } }) {
  try {
    const post = await ghost.posts.read(
      { slug: params.slug },
      { formats: ['html'], include: ['authors', 'tags'] }
    );
    return (
      <article>
        <h1>{post.title}</h1>
        <div dangerouslySetInnerHTML={{ __html: post.html ?? '' }} />
      </article>
    );
  } catch {
    notFound();
  }
}
```

### Pagination — looping all posts

Ghost 6 max is 100 per page; `?limit=all` is removed:

```ts
async function getAllPosts() {
  const allPosts = [];
  let page = 1;
  while (true) {
    const batch = await ghost.posts.browse({ limit: 100, page });
    allPosts.push(...batch);
    if (!batch.meta?.pagination?.next) break;
    page++;
  }
  return allPosts;
}
```

### Revalidation on publish (ISR + webhook)

```ts
// app/api/revalidate/route.ts
import { revalidatePath } from 'next/cache';
import { NextRequest, NextResponse } from 'next/server';

export async function POST(req: NextRequest) {
  const secret = req.headers.get('x-webhook-secret');
  if (secret !== process.env.GHOST_WEBHOOK_SECRET) {
    return NextResponse.json({ error: 'Unauthorized' }, { status: 401 });
  }
  revalidatePath('/blog');
  revalidatePath('/blog/[slug]', 'page');
  return NextResponse.json({ revalidated: true });
}
```

Configure the Ghost webhook (`post.published`) to POST to `https://yoursite.com/api/revalidate` with the secret in a header.

---

## Gatsby

```bash
npm install gatsby-source-ghost
```

```js
// gatsby-config.js
module.exports = {
  plugins: [
    {
      resolve: 'gatsby-source-ghost',
      options: {
        apiUrl: process.env.GHOST_URL,
        contentApiKey: process.env.GHOST_CONTENT_API_KEY,
        version: 'v5.0',
      },
    },
  ],
};
```

```js
// gatsby-node.js
exports.createPages = async ({ graphql, actions }) => {
  const { createPage } = actions;
  const result = await graphql(`
    { allGhostPost { edges { node { slug } } } }
  `);
  result.data.allGhostPost.edges.forEach(({ node }) => {
    createPage({
      path: `/blog/${node.slug}/`,
      component: require.resolve('./src/templates/post.js'),
      context: { slug: node.slug },
    });
  });
};
```

---

## Nuxt 3

```bash
npm install @nuxtjs/ghost
```

```ts
// nuxt.config.ts
export default defineNuxtConfig({
  modules: ['@nuxtjs/ghost'],
  ghost: {
    apiUrl: process.env.GHOST_URL,
    contentApiKey: process.env.GHOST_CONTENT_API_KEY,
  },
});
```

```vue
<!-- pages/blog/index.vue -->
<script setup>
const { $ghost } = useNuxtApp();
const posts = await $ghost.posts.browse({ limit: 20, include: ['tags'] });
</script>
```

---

## Eleventy

```bash
npm install @tryghost/content-api
```

```js
// .eleventy.js
const GhostContentAPI = require('@tryghost/content-api');

const ghost = new GhostContentAPI({
  url: process.env.GHOST_URL,
  key: process.env.GHOST_CONTENT_API_KEY,
  version: 'v5.0',
});

module.exports = function (eleventyConfig) {
  eleventyConfig.addGlobalData('posts', async () => {
    return ghost.posts.browse({ include: ['tags', 'authors'], limit: 100 });
  });
};
```

---

## Re-implementing Ghost Features in Headless

When going headless, you must rebuild what Ghost's frontend provided:

| Feature | Headless approach |
|---|---|
| SEO meta / OG tags | Implement in your framework's `<Head>` using post fields |
| Sitemap | Generate from Content API at build time or via a dynamic endpoint |
| RSS feed | Generate from Content API |
| Tag archives | Create dynamic routes for each tag |
| Author archives | Create dynamic routes for each author |
| Pagination UI | Implement prev/next using `meta.pagination` |
| Search | Algolia, Pagefind, or fetch all post titles/slugs client-side |
| Reading time | Calculate client-side from word count |
| Syntax highlighting | PrismJS or Shiki on HTML content |

---

## What Does NOT Work Headless

| Feature | Why |
|---|---|
| Ghost Portal | JavaScript widget requires Handlebars frontend |
| Content gating (members-only posts) | `access` field is not enforced client-side |
| Stripe subscriptions | Payment flow tied to Portal |
| Email newsletters | Sending works but subscribe/unsubscribe flows need Portal |
| Member analytics | Tracked by Ghost's frontend only |
| Comments | Ghost commenting requires the Handlebars frontend |

If you need these features, use the Handlebars theme system — see `ghost-themes-templates`.

---

## Environment Variables

```bash
GHOST_URL=https://example.com
GHOST_CONTENT_API_KEY=abc123contentkey
GHOST_WEBHOOK_SECRET=your_revalidation_secret
```

---

## Checklist

- [ ] Private Site Mode enabled in Ghost Admin (prevents duplicate content)
- [ ] Content API Key in environment variables
- [ ] Ghost SDK installed in the front-end project
- [ ] Pagination loop implemented (max 100 per page, `?limit=all` removed in Ghost 6)
- [ ] `generateStaticParams` / `createPages` covers all post slugs
- [ ] Webhook configured to trigger revalidation/rebuild on `post.published`
- [ ] SEO meta, sitemap, and RSS rebuilt in the front-end
- [ ] Team aware: Portal, content gating, and Stripe are not available headless
