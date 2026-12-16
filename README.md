# Ministero Internazionale Kabod Ticino Landing Page

<p align="center">
  <a href="https://kabod-church.vercel.app"><img src="https://img.shields.io/badge/%E2%96%B6%20Live%20demo-7C3AED?style=for-the-badge" alt="Live demo"></a>
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=white" alt="React">
  <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite">
  <img src="https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white" alt="Bootstrap">
  <img src="https://img.shields.io/badge/i18n-IT%20%7C%20EN-A855F7?style=for-the-badge" alt="i18n">
  <img src="https://img.shields.io/badge/license-MIT-A855F7?style=for-the-badge" alt="license">
</p>

<p align="center"><img src="docs/screenshots/hero.png" alt="Kabod Ticino" width="820"></p>


A bilingual landing page for Ministero Internazionale Kabod Ticino, built with React, Vite and Bootstrap.

## Overview

Responsive single-page site that presents the ministry online: hero with a looping animated logo video (the brand logo over a moving sky), about and pastoral leadership sections, church location and welcome, schedule, embedded YouTube message, giving section, FAQ accordion, contact details with map, cookie consent and a terms & conditions modal. Full IT/EN switch with no page reload.

## Screenshots

> `hero.png` reflects the current animated-logo hero. `about.png` and `footer.png` were captured against an earlier visual; refresh them after the next deploy if you want them to match the current blue/gold palette and the updated footer (YouTube + Email).

### Hero

![Hero section](docs/screenshots/hero.png)

### About Section

![About section](docs/screenshots/about.png)

### Footer

![Footer section](docs/screenshots/footer.png)

## Features

- Bilingual content (IT / EN) with persistent `<html lang>` sync
- Responsive layout (desktop, tablet, mobile) with a dedicated mobile menu
- Hero with a looping logo video (~1 MB MP4, autoplay/muted/inline with a poster fallback for iOS) and SVG wave transition
- Sticky desktop nav (centered links) that appears on scroll; hamburger menu on tablet/mobile
- Reveal-on-scroll sections via `IntersectionObserver`
- Mission, pastoral leadership, church, welcome, schedule, video, giving, FAQ, contact and map sections
- Embedded YouTube message and Google Maps location
- Cookie consent banner with accept/reject persistence (`localStorage`)
- Terms & Conditions modal
- Footer with Instagram, Facebook, YouTube, WhatsApp and Email (opens Gmail compose directly)
- Back-to-top floating button

## Tech Stack

- React 18
- Vite 5
- Bootstrap 5 + Bootstrap Icons

## Project Structure

```text
kabod_church/
  docs/screenshots/     README screenshots
  img/                  Images imported by the React app (hashed on build)
  public/               Static files copied verbatim to the site root
    img/logo.jpg        Stable URL used by site.webmanifest
    robots.txt
    sitemap.xml
    site.webmanifest
  src/
    App.jsx             App, content, sections, modals
    main.jsx            React entry, Bootstrap CSS imports
    styles.css          Theme tokens and component styles
  index.html            HTML entry
  package.json
  vite.config.js
```

## Getting Started

### Prerequisites

- Node.js 18+
- npm 9+

### Install dependencies

```bash
npm install
```

### Development server

```bash
npm run dev
```

### Production build

```bash
npm run build
```

### Preview production build

```bash
npm run preview
```

## Deployment (Vercel)

The project is ready to deploy on Vercel with zero config — Vercel autodetects Vite (build command `npm run build`, output directory `dist`).

1. Push the repository to GitHub
2. On vercel.com → **Add New** → **Project** → import the repo
3. Keep all defaults and click **Deploy**

`public/robots.txt` and `public/sitemap.xml` point to the production URL `https://kabod-church.vercel.app/`. Update them if the domain changes.

## Content and Assets

- Images imported from JS live in `img/` and are bundled with content hashes by Vite
- Files in `public/` (including `public/img/logo.jpg` for the PWA manifest) are served as-is at the site root

## SEO

- `public/robots.txt` allows all crawlers and points to the sitemap
- `public/sitemap.xml` lists the home page
- `index.html` sets `title` and `meta description`; `public/site.webmanifest` provides PWA install metadata

## Security

See `SECURITY.md` for vulnerability reporting.

## 🌐 Live site

<p align="center"><img src="docs/live-preview.jpg" alt="Current capture of https://kabod-church.vercel.app" width="900"></p>

<p align="center"><sub>Current capture of https://kabod-church.vercel.app (12/2026)</sub></p>

## 🧩 Architecture & UML

> Diagrams written in [Mermaid](https://mermaid.js.org), derived from the code (schema and dependencies) and rendered natively by GitHub.

### Architecture

```mermaid
flowchart LR
    V([Visitor]) --> APP[React + Vite]
    APP --> I18N[IT / EN content<br/>html lang sync]
    APP --> SEC[Sections<br/>hero video · about · events · footer]
    SEC --> BS[Bootstrap + icons]
    APP -->|deploy| V[Vercel]
```


## License

MIT — see `LICENSE`.

---

<div align="center">

**Built by [Kallebe Gallo](https://github.com/kallebesiqueira-dev)** · Full-Stack AI Engineer · co-founder of [CTRL Agency](https://ctrlagency.dev)

If you find this project useful, please ⭐ **star the repo** and [**follow me on GitHub**](https://github.com/kallebesiqueira-dev) for more.

[Portfolio](https://kallebegallo.ctrlagency.dev) · [LinkedIn](https://www.linkedin.com/in/kallebe-gallo-a55b01211) · [Email](mailto:kallebesiqueira@gmail.com)

</div>
