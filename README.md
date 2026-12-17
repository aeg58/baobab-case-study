<div align="center">

# BAOBAB — Publishing Platform

**Public catalogue and editorial admin for Baobab Yayınları, a comics and illustrated-books publisher**

![Status](https://img.shields.io/badge/status-live%20since%20Oct%202026-2e7d32)
![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs)
![React](https://img.shields.io/badge/React-19-61dafb?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178c6?logo=typescript&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-7-2d3748?logo=prisma)
![SQLite](https://img.shields.io/badge/SQLite-003b57?logo=sqlite&logoColor=white)
![Auth.js](https://img.shields.io/badge/Auth.js-5-7c3aed)
![Docker](https://img.shields.io/badge/Docker-GHCR-2496ed?logo=docker&logoColor=white)

Black Wool Project · **Developer** · Live site: **[baobabyayinlari.com](https://baobabyayinlari.com)** · [Türkçe](README.tr.md)

<img src="docs/screenshots/02-book-page.jpg" alt="Book page on the live site" width="900">

</div>

> **About this repository.** BAOBAB is a commercial product built at Black Wool; its source code is
> private. This is a case study. The public screenshots were taken from the live site on
> 28 Oct 2026. Book covers and interior pages belong to Baobab Yayınları and appear only as they
> appear on its own website.

---

## At a glance

| | |
|---|---|
| **Client** | Baobab Yayınları — comics, graphic novels and illustrated books |
| **Live since** | October 2026 on the publisher's own domain; the publisher enters and updates its content itself |
| **Public site** | Book catalogue, book pages with in-browser page preview, authors & illustrators, events, articles, sales points, newsletter |
| **Admin** | Books, authors, collections, homepage showcase, events, articles, media library, SEO per page, legal texts with revision history, subscribers |
| **Codebase** | 39 relational models · 60 screens · ~67,900 lines of TypeScript (src and scripts, 16 Dec 2026) · 1,921 commits |
| **Search visibility** | Per-page metadata, sitemap, robots, structured data (JSON-LD), `llms.txt` |
| **Commerce** | Orders, payments, refunds, shipments and returns modelled; checkout is in preview and not yet open to customers |

<sub>Codebase figures measured from the main branch on 16 Dec 2026.</sub>

---

## The problem

The publisher's catalogue grows every season: new titles and volumes, authors who are also
illustrators, translators, events, reading lists. Before this project, every change to the website
needed someone technical. The publisher wanted a site that reads like one of its books — visual,
calm, focused on covers and pages — and an admin where its own staff can publish a new book, change
the homepage showcase or update a legal text **without touching code**, and without breaking links
that are already shared or indexed.

## What we built

| Area | What it does |
|---|---|
| **Catalogue** | Books with categories, tags, collections (e.g. best-sellers), related books, formats and page counts |
| **Book page** | Cover with its real aspect ratio, contributors with roles (author, illustrator, translator), description, and a **page-flip preview** of interior pages with thumbnails and full screen |
| **Authors & illustrators** | Profiles linked to every book they worked on |
| **Editorial** | Articles and events, each linked to books; rich-text editor with images from the site's own library |
| **Homepage showcase** | Hero slides and homepage sections ordered from the admin |
| **SEO** | Per-page titles and descriptions, sitemap, robots, JSON-LD (`Book`, `Person`, `Event`, `Article`, `Organization`, `BreadcrumbList`…), an `llms.txt` for AI crawlers |
| **Legal** | Privacy, terms and KVKK texts edited in the admin, every change kept as a revision |
| **Newsletter** | Subscription and one-click unsubscribe; subscriber export to CSV/Excel |
| **Commerce (preview)** | Price, discount and stock movements; order, payment, refund, shipment and return models; packing slip printout — not yet open to customers |

---

## Screens

<table>
<tr>
<td width="50%"><img src="docs/screenshots/01-catalogue.jpg" alt="Catalogue"><br><sub><b>Catalogue.</b> The illustrated hero and the book list below are managed from the admin.</sub></td>
<td width="50%"><img src="docs/screenshots/03-book-preview-flipbook.jpg" alt="Page preview"><br><sub><b>Page-flip preview.</b> Readers browse sample spreads in the browser, with thumbnails and full-screen mode.</sub></td>
</tr>
</table>

### Admin

The publisher's staff work in a task-first admin: the dashboard opens with what they usually want
to do, and every editor states when the change will be visible on the site.

<table>
<tr>
<td width="50%"><img src="docs/screenshots/04-admin-dashboard.jpg" alt="Admin dashboard"><br><sub><b>Dashboard.</b> Site status at a glance (announcement, showcase slides, homepage sections, menu, SEO fields, legal texts) and one card per common task.</sub></td>
<td width="50%"><img src="docs/screenshots/05-admin-book-editor.jpg" alt="Book editor"><br><sub><b>Book editor.</b> Title, subtitle and description; cover from upload or the media library, with the recommended 2:3 size explained so covers are not cropped.</sub></td>
</tr>
<tr>
<td><img src="docs/screenshots/06-admin-seo.jpg" alt="SEO fields"><br><sub><b>SEO fields.</b> Title and description per fixed page with length counters, a focus keyword note and a Google preview; book, author, article and event pages carry their own SEO in their records.</sub></td>
<td><img src="docs/screenshots/07-admin-legal-editor.jpg" alt="Legal text editor"><br><sub><b>Legal texts.</b> KVKK, privacy and terms edited as ordered blocks with a live preview; saving stamps the "last updated" date and moves the previous version into the revision history.</sub></td>
</tr>
</table>

<sub>Admin screenshots taken on 28 Oct 2026; the admin address is covered.</sub>

---

## Architecture

```mermaid
flowchart LR
    V[Visitor] -->|HTTPS| C[Caddy<br/>TLS]
    E[Publisher staff] -->|HTTPS /admin| C
    C --> A[Next.js 16 app<br/>container]
    A -->|Prisma 7 · better-sqlite3| DB[(SQLite<br/>mounted volume)]
    A --> M[(Media library<br/>mounted volume)]
    subgraph Server[Linux server]
      C
      A
      DB
      M
    end
    GH[GitHub Actions] -->|tests → image| R[GHCR]
    R -->|approved tag pulled| A
```

Public pages are rendered on the server and cached; admin writes are **server actions** that
validate input with Zod, write through Prisma and then revalidate exactly the pages they affect —
so a new book appears on the catalogue, its author's page and the sitemap without a redeploy,
while everything else stays cached.

---

## Engineering decisions

### 1. Renaming a book, author or article does not break a shared link

Books, authors and articles keep a **slug history**. When the publisher renames one and accepts the
new address, the old address is stored and answers with a permanent redirect to the new one; after
several renames, every old address still leads to the latest. The publisher stays in control: when a
title changes, the admin asks whether the address should change too (the box is ticked by default;
if it is unticked, the address stays as it was). If a book goes back to an earlier address, that
history entry is removed in the same write.

```mermaid
flowchart LR
    O["/kitaplar/old-title"] --> Q{slug exists?}
    Q -- yes --> P[render book]
    Q -- no --> H{in slug history?}
    H -- yes --> R308["permanent redirect → /kitaplar/new-title"]
    H -- no --> N[404]
```

### 2. Rich text is sanitized on the server, not trusted from the editor

HTML from the Tiptap editor is never stored as-is. It passes an allow-list of tags on the server;
images may only come from the site's own media library (no external URLs, so no tracking pixels or
mixed content), and external links open in a new tab without leaking the referrer.

### 3. Images serve the layout, not the other way round

On upload, `sharp` reads each cover's real aspect ratio and dominant colour. The book page frames
the cover in its own ratio instead of cropping it, lists tell the browser the right image size in
advance (no layout shift), and the dominant colour — softened into a usable range — becomes the
accent of that book's page.

### 4. Login attempts are limited

Passwords are stored with bcrypt. Failed logins are counted per e-mail **and** IP; after too many
attempts that pair is locked for a period, so unlimited attempts cannot be used for password
guessing or to exhaust the CPU through repeated bcrypt comparisons.

### 5. Tests run before an image exists

The CI pipeline runs the sales and cache test suites on an empty, migrated database before it
builds the Docker image; only a green run produces an image, tagged with its commit. The image is
built without a database, and the GitHub Actions it uses are pinned by commit hash rather than by
version tag. The server runs whichever image tag is set in its configuration, so promoting a
tested build — or rolling back — means changing one tag after an explicit approval, not rebuilding.

---

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 16 (App Router, Server Components), React 19, TypeScript, Tailwind CSS 4, Motion, react-pageflip |
| Backend | Server actions, Prisma ORM 7, SQLite (better-sqlite3), Auth.js 5, Zod 4, bcrypt |
| Content | Tiptap 3 editor, sanitize-html, sharp, write-excel-file |
| Delivery | Docker, GitHub Actions → GHCR, Caddy, mounted data volumes |

---

## My role

Developer on the Black Wool team. I built features across the public site and the admin,
designed and set up the delivery pipeline — Docker image built and published by GitHub Actions,
served behind Caddy with mounted data volumes — and took the site live on the publisher's domain
together with my colleague.

## What is not in this repository

Source code, credentials, admin URLs, subscriber and order data.
