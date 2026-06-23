# SoleMate AI Workshop — Agent Instructions

## Project Overview

This is a **single-file demo project** used in live AI-assisted development workshops.
The entire app lives in `index.html` — a fictional shoe-store landing page called **SoleMate**.

See [PROMPTS.md](PROMPTS.md) for the full workshop script and feature prompts.

## Key Constraint

> **All changes must stay inside `index.html`.**
> Do not create additional `.css`, `.js`, or HTML files. Do not add external libraries or CDN imports.
> All styles go in the single `<style>` tag. All scripts go in the single `<script>` tag.

## CSS Architecture

Styles use **CSS custom properties** defined in `:root`. Always use these variables — never hardcode colours, radii, or transitions:

| Variable                      | Purpose                        |
| ----------------------------- | ------------------------------ |
| `--color-bg`                  | Page background                |
| `--color-surface`             | Card/section background        |
| `--color-border`              | Borders                        |
| `--color-text`                | Primary text                   |
| `--color-muted`               | Secondary/muted text           |
| `--color-accent`              | Brand colour (orange-red)      |
| `--color-accent-dk`           | Darker accent for hover states |
| `--color-white`               | White                          |
| `--radius`                    | Border radius (12px)           |
| `--shadow-sm` / `--shadow-md` | Box shadows                    |
| `--transition`                | `0.2s ease`                    |

## Page Structure

```
<header>  .navbar            — logo, nav links, cart button
<section> .hero              — headline, CTA buttons, hero image
<section> .products          — .products-grid with 3 × .product-card
<section> .features          — 3 × .feature-card (icon, title, desc)
<section> .testimonials      — 3 × .testimonial-card
<section> .newsletter        — email signup form
<footer>                     — links and copyright
```

## Language

The page content is in **German** (`<html lang="de">`). Keep user-visible text in German unless the prompt explicitly requests otherwise.

## Workshop Phases (reference)

| Phase | Tool                 | Focus                                                      |
| ----- | -------------------- | ---------------------------------------------------------- |
| 1     | Copilot in VS Code   | In-editor changes: dark mode, scroll-to-top, hover effects |
| 2     | `gh copilot suggest` | Branch → feature → commit → PR workflow                    |
| 3     | Copilot Coding Agent | Issue-driven automation (no keyboard)                      |

## New features

New features should be implemented in their own git worktree.
