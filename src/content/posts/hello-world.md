---
title: Hello, world
description: Why I'm starting this blog, what you'll find here and how it's built.
date: 2026-12-13
---

I've wanted a place of my own to write for a while. Not a social network or a thread that vanishes in two days, but a quiet corner that is fast and free of distractions. This is it.

## Why a blog

Writing forces you to think clearly. When you try to explain something, you quickly find out which parts you really understand and which you only thought you did.

### Learning in public

Most of what I learn ends up forgotten in some stray note. Publishing it makes me finish it, and maybe it saves someone else an afternoon.

### A place of my own

A blog is yours: the format, the pace and the rules. No algorithm deciding what gets seen.

## What you'll find here

Mostly things I run into at work:

- **Software**: tools, architecture and design decisions.
- **Visualization**: how to show complex data in a simple way.
- **Field notes**: mistakes, lessons and the odd opinion.

> Simple isn't easy. Simple is what's left when you take away everything that doesn't belong.

## How it's built

The blog is a static site generated with [Astro](https://astro.build) and hosted on GitHub Pages. Each post is a Markdown file:

```md
---
title: My new post
description: One sentence that sums it up.
date: 2026-12-20
---

## First section
```

On `git push` to `main`, a GitHub Action builds the site and publishes it. The table of contents on the left is generated from the `##` and `###` headings.

### Design

Light mode, a serif for headings, Inter for body text, and nothing else. Just enough to read well.

## What's next

Writing regularly. If you'd like to follow along, there's an [RSS feed](/rss.xml). Talk soon.
