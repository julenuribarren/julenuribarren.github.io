# julenuribarren.github.io

Personal blog built with [Astro](https://astro.build), published at https://julenuribarren.github.io.

## Writing a post

Create `src/content/posts/my-post.md`:

```md
---
title: Title
description: One sentence that sums it up (shown as the subtitle).
date: 2026-12-20
draft: false   # optional; true = only visible locally
---

## Section
### Subsection
```

`##` and `###` headings show up in the sidebar table of contents. Push to `main` and it publishes itself.

## Local

```sh
npm install
npm run dev      # http://localhost:4321
npm run build
```
