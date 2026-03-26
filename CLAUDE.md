# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**Stitch** is a collection of static HTML page prototypes for **ZALARIS**, a high-end luxury apparel e-commerce brand. Each page is a self-contained single-file HTML document with inline Tailwind CSS and JavaScript — there is no build system, bundler, or package manager.

## Running Pages

Open any `code.html` file directly in a browser. Each folder also contains a `screen.png` reference screenshot showing the intended design.

## Architecture

Each folder is an independent page prototype:

- `landing_page/` — Homepage with hero, featured collections, editorial sections
- `product_listing/` — Category browse page (e.g., "Hoodies & Jackets")
- `product_page/` — Single product detail view
- `checkout_flow/` — Checkout/payment page
- `zalaris_obsidian/` — Contains `DESIGN.md`, the design system specification (no code)

All HTML files share:
- **Tailwind CSS** via CDN (`cdn.tailwindcss.com` with forms and container-queries plugins)
- **Fonts**: Manrope (headlines/display) + Inter (body/labels) via Google Fonts
- **Icons**: Material Symbols Outlined via Google Fonts
- **Shared Tailwind config** embedded in a `<script id="tailwind-config">` block with an identical custom color palette based on Material Design 3 tonal surfaces

## Design System (from `zalaris_obsidian/DESIGN.md`)

Key constraints to follow when editing or creating pages:

- **No visible 1px borders** for sectioning — use background color shifts between surface tiers instead
- **No `<hr>` dividers** — use spacing or tonal shifts
- **No pure black text** — use `on-background` (#2b3437)
- **No heavy shadows on cards** — use tonal layering (`surface-container-lowest` on `surface-container-low`)
- **Shadows** must use `on-surface`-derived color, not pure black (e.g., `rgba(43, 52, 55, 0.06)`)
- **Glassmorphism** for floating elements: 80% opacity surface + 20px backdrop-blur
- **Button gradients**: primary CTAs use 135° gradient from `primary` to `primary-dim`
- **Transitions**: 200ms+ ease-out; luxury feel means smooth/weighty, never bouncy
- **Spacing philosophy**: generous whitespace; hero sections use 8.5rem padding
- **Typography**: Manrope for display/headlines (with -0.02em letter-spacing), Inter for body (line-height 1.6)

## Color Palette (primary tokens)

| Token | Hex |
|---|---|
| `primary` | #545e76 |
| `primary-dim` | #48526a |
| `on-primary` | #f5f4ff |
| `surface` | #f8f9fa |
| `surface-container` | #eaeff1 |
| `surface-container-low` | #f1f4f6 |
| `surface-container-lowest` | #ffffff |
| `on-background` / `on-surface` | #2b3437 |
| `on-surface-variant` | #586064 |
| `outline-variant` | #abb3b7 |
| `error` | #9f403d |
