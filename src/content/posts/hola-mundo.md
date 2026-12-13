---
title: Hola, mundo
description: Por qué abro este blog, qué vas a encontrar aquí y cómo está hecho por dentro.
date: 2026-12-13
---

Llevaba tiempo con la idea de tener un sitio propio donde escribir. No una red social ni un hilo que desaparece en dos días, sino un rincón tranquilo, rápido y sin distracciones. Esto es eso.

## Por qué un blog

Escribir obliga a pensar con claridad. Cuando intentas explicar algo, descubres enseguida qué partes entiendes de verdad y cuáles solo creías entender.

### Aprender en público

La mayoría de cosas que aprendo acaban olvidadas en una nota suelta. Publicarlas me obliga a terminarlas y, de paso, quizá le ahorren una tarde a alguien.

### Un sitio propio

Un blog es tuyo: el formato, el ritmo y las reglas. Sin algoritmos decidiendo qué se ve.

## Qué vas a encontrar

Sobre todo, cosas que me encuentro trabajando:

- **Software**: herramientas, arquitectura y decisiones de diseño.
- **Visualización**: cómo enseñar datos complejos de forma sencilla.
- **Notas de campo**: errores, aprendizajes y alguna opinión.

> Lo simple no es lo fácil. Lo simple es lo que queda cuando quitas todo lo que sobra.

## Cómo está hecho

El blog es un sitio estático generado con [Astro](https://astro.build) y alojado en GitHub Pages. Cada artículo es un fichero Markdown:

```md
---
title: Mi nuevo artículo
description: Una frase que lo resuma.
date: 2026-12-20
---

## Primera sección
```

Al hacer `git push` a `main`, una GitHub Action construye la web y la publica. El índice de la izquierda se genera solo a partir de los encabezados `##` y `###`.

### Diseño

Modo claro, una tipografía serif para los títulos, Inter para el texto y nada más. Lo justo para que se lea bien.

## Lo siguiente

Escribir con regularidad. Si te apetece seguirlo, hay un [feed RSS](/rss.xml). Nos leemos.
