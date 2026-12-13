# julenuribarren.github.io

Blog personal hecho con [Astro](https://astro.build), publicado en https://julenuribarren.github.io.

## Escribir un artículo

Crea `src/content/posts/mi-articulo.md`:

```md
---
title: Título
description: Una frase que lo resuma.
date: 2026-12-20
draft: false   # opcional; true = solo visible en local
---

## Sección
### Subsección
```

Los `##` y `###` aparecen en el índice lateral. Haz `git push` a `main` y se publica solo.

## Local

```sh
npm install
npm run dev      # http://localhost:4321
npm run build
```
