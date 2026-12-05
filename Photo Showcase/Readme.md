# HTML Photo & Media Gallery

A simple, semantic HTML-only media gallery built to practice accessible image descriptions, captions, layout dimensions, and embedded video without using any CSS.

## What's Included

- **Semantic Page Regions:** Uses `<header>`, `<main>`, `<section>`, and `<footer>` for clean document structure.
- **Accessible Images & Dimensions:** All `<img>` tags include descriptive `alt` text along with explicit `width` and `height` attributes to prevent layout shifts while loading.
- **Captioned Figures:** Uses `<figure>` and `<figcaption>` to provide extra context for featured photos separate from their `alt` text.
- **Decorative Banner:** Includes a decorative header image with `alt=""` so screen readers skip it.
- **Embedded HTML5 Video:** Uses `<video>` with `controls`, a `poster` preview image, `<source>`, and fallback download text.

## Project Structure

```text
├── gallery.html
├── mountain-walk.mp4
└── README.md